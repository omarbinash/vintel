# Pipelines

This document specifies every data pipeline: ADF orchestration, Databricks transformations, streaming jobs, dbt models, and the SSIS legacy package.

## Overview

```
                    ┌────────────────────┐
                    │   ADF: master      │
                    │   orchestrator     │
                    └─────────┬──────────┘
                              │
       ┌──────────────────────┼──────────────────────┐
       │                      │                      │
       ▼                      ▼                      ▼
┌────────────┐         ┌────────────┐         ┌────────────┐
│ Batch APIs │         │ SFTP files │         │   SSIS     │
│   pulls    │         │            │         │ (Windows)  │
└──────┬─────┘         └──────┬─────┘         └──────┬─────┘
       │                      │                      │
       └──────────────────────┴──────────────────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  ADLS bronze       │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │ DBX wf_b2s         │
                    │ (PySpark silver)   │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │ DBX wf_s2g         │
                    │ (PySpark gold)     │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │ Snowflake ext.     │
                    │ tables on gold     │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │ dbt build (marts)  │
                    └─────────┬──────────┘
                              │
                              ▼
                    ┌────────────────────┐
                    │  Power BI / API    │
                    └────────────────────┘

  Streaming (parallel path):
   Producers → Event Hubs (Kafka) → DBX Structured Streaming → silver streaming tables
                                                              ↓
                                                          (joined into gold daily)
```

---

## ADF pipelines

All pipelines:
- Use Azure Key Vault for secrets via Linked Service
- Tagged with `project=vintel`, `phase=<n>`, `criticality=<low|med|high>`
- On failure: log to `_observability.adf_failures` and email/Slack
- Idempotent: re-running for the same date overwrites the same partition

### `pl_nhtsa_recalls_daily`

| Property | Value |
|----------|-------|
| Trigger | Schedule: 02:00 UTC daily |
| Source | NHTSA Recall API |
| Sink | `bronze/nhtsa_recalls/year=Y/month=M/day=D/recalls.parquet` |

**Activities**:
1. **Web activity** — paginated GET against NHTSA endpoint
2. **Copy activity** — JSON → Parquet sink in ADLS
3. **Set Variable** — record row count
4. **Custom activity** — write success log to `_observability.adf_runs`

### `pl_listings_sftp_daily`

| Property | Value |
|----------|-------|
| Trigger | Schedule: 03:00 UTC daily |
| Source | SFTP folder `incoming/listings/snapshot_YYYYMMDD.csv` |
| Sink | `bronze/listings/year=Y/month=M/day=D/listings.parquet` |

**Activities**:
1. **Get Metadata** — list incoming files
2. **ForEach** — for each file:
   a. **Copy** — CSV → Parquet, schema mapped
   b. **Delete** — remove file from SFTP after success (or move to archive)

### `pl_registrations_api_hourly`

Same shape as recalls, hourly cadence, paginated by `since_timestamp`.

### `pl_claims_api_hourly`

Same as registrations.

### `pl_service_records_sftp_daily`

Same shape as listings.

### `pl_master_orchestrator`

| Property | Value |
|----------|-------|
| Trigger | Schedule: 04:00 UTC daily |

**Activities** (in order with dependencies):
1. **Execute Pipeline** `pl_nhtsa_recalls_daily` (succeeded)
2. **Execute Pipeline** `pl_listings_sftp_daily` (succeeded)
3. **Execute Pipeline** `pl_service_records_sftp_daily` (succeeded)
4. **Execute SSIS Package** `DealerInventory.dtsx` (succeeded)
5. **Web activity** — POST to Databricks Jobs API to trigger `wf_bronze_to_silver` (succeeded)
6. **Web activity** — POST to trigger `wf_silver_to_gold` (succeeded)
7. **Web activity** — POST to trigger Snowflake `dbt build` (via dbt Cloud or GitHub Actions repository_dispatch)

### Export format

Pipeline JSON exports stored in `ingestion/adf/pipelines/*.json`. Linked services in `ingestion/adf/linked_services/`. Datasets in `ingestion/adf/datasets/`.

These exports allow re-importing the entire ADF setup into a fresh workspace via PowerShell or `az datafactory` CLI.

---

## Databricks workflows

### `wf_bronze_to_silver`

A Databricks Workflow with one task per silver notebook, run in parallel where possible.

| Task | Notebook | Cluster | Depends on |
|------|----------|---------|------------|
| `silver_recalls` | `silver/silver_recalls.py` | `cluster_batch_jobs` | — |
| `silver_listings` | `silver/silver_listings.py` | `cluster_batch_jobs` | — |
| `silver_registrations` | `silver/silver_registrations.py` | `cluster_batch_jobs` | — |
| `silver_claims` | `silver/silver_claims.py` | `cluster_batch_jobs` | — |
| `silver_service_events` | `silver/silver_service_events.py` | `cluster_batch_jobs` | — |
| `silver_documents` | `silver/silver_documents.py` (OCR) | `cluster_batch_jobs` | — |
| `silver_vehicles_master` | `silver/silver_vehicles_master.py` | `cluster_batch_jobs` | all above |

Each silver notebook does:
1. Read bronze for the target partition (`year`, `month`, `day` parameters)
2. Apply schema, validate VIN
3. Deduplicate on natural key + event timestamp
4. Quarantine rows that fail validation to `silver._rejected`
5. Apply Unity Catalog tags
6. Compute `_quality_score`
7. `MERGE INTO` silver Delta table

Notebooks are parameterized with widgets for `run_date` and `force_full_refresh`.

### `wf_silver_to_gold`

| Task | Notebook | Depends on |
|------|----------|------------|
| `gold_dim_date` | `gold/gold_dim_date.py` | — |
| `gold_dim_location` | `gold/gold_dim_location.py` | — |
| `gold_dim_source` | `gold/gold_dim_source.py` | — |
| `gold_dim_owner_masked` | `gold/gold_dim_owner_masked.py` | — |
| `gold_dim_vehicle` | `gold/gold_dim_vehicle.py` (SCD2) | dims above |
| `gold_fact_vehicle_event` | `gold/gold_fact_vehicle_event.py` | all dims |
| `gold_fact_market_price_daily` | `gold/gold_fact_market_price_daily.py` | dims |
| `gold_fact_recall_exposure` | `gold/gold_fact_recall_exposure.py` | dims |

Gold notebooks export to Parquet on ADLS in addition to Delta, so Snowflake external tables can read them.

### `wf_streaming_auction_pipeline` (Phase 2)

Continuous workflow with two tasks running on `cluster_streaming`:

| Task | Notebook | Type |
|------|----------|------|
| `auction_stream_pyspark` | `streaming/auction_stream_pyspark.py` | Continuous |
| `auction_join_scala` | `streaming/auction_join_scala.scala` | Continuous |

Both use Structured Streaming with checkpointing under `checkpoints/streaming/<job_name>/`.

### Common patterns

All notebooks share these utilities (in `databricks/notebooks/_lib/`):

- `vin_utils.py` — VIN validation with check-digit
- `quality_utils.py` — quality score computation
- `pii_utils.py` — PII tagging helpers
- `merge_utils.py` — idempotent merge into Delta
- `logging_utils.py` — structured logging to `_observability.run_log`

---

## Streaming pipelines

### `auction_stream_pyspark.py`

```python
# Pseudocode skeleton — agent should fill in idiomatic Structured Streaming
df = (spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", eh_endpoint)
        .option("subscribe", "auction-bids")
        .option("startingOffsets", "latest")
        .option("kafka.security.protocol", "SASL_SSL")
        .option("kafka.sasl.mechanism", "PLAIN")
        .option("kafka.sasl.jaas.config", sasl_jaas)
        .load())

events = (df
    .selectExpr("CAST(value AS STRING) as json_str", "timestamp as kafka_ts")
    .select(from_json("json_str", auction_schema).alias("e"), "kafka_ts")
    .select("e.*", "kafka_ts")
    .withWatermark("event_at", "10 minutes"))

agg = (events
    .groupBy(window("event_at", "5 minutes"), "vehicle_id")
    .agg(
        count("*").alias("bid_count"),
        max("bid_amount_cad").alias("max_bid"),
        avg("bid_amount_cad").alias("avg_bid")))

(agg.writeStream
    .format("delta")
    .outputMode("append")
    .option("checkpointLocation", "/mnt/checkpoints/auction_5min")
    .trigger(processingTime="30 seconds")
    .toTable("silver.auction_events_5min"))
```

### `auction_join_scala.scala`

This is the **one Scala notebook** that justifies "Spark on Scala" on the resume.

```scala
// Pseudocode skeleton
import org.apache.spark.sql.functions._

val auctions = spark.readStream.format("kafka")
  .option("subscribe", "auction-bids")
  /* same kafka config */
  .load()
  .selectExpr("CAST(value AS STRING) as json_str", "timestamp as kafka_ts")
  .select(from_json($"json_str", auctionSchema).as("e"), $"kafka_ts")
  .select("e.*", "kafka_ts")
  .withWatermark("event_at", "10 minutes")

val listings = spark.readStream.format("kafka")
  .option("subscribe", "listings-price-changes")
  .load()
  /* parse */
  .withWatermark("event_at", "30 minutes")

val joined = auctions.join(
  listings,
  expr("auctions.vehicle_id = listings.vehicle_id AND " +
       "auctions.event_at BETWEEN listings.event_at AND listings.event_at + interval 30 minutes"))
  .select(
    $"auctions.vehicle_id",
    $"auctions.bid_amount_cad",
    $"listings.list_price_cad",
    ($"auctions.bid_amount_cad" - $"listings.list_price_cad").as("spread_cad"),
    $"auctions.event_at")

joined.writeStream
  .format("delta")
  .outputMode("append")
  .option("checkpointLocation", "/mnt/checkpoints/auction_listing_join")
  .toTable("silver.auction_listing_join")
```

---

## SSIS package — `DealerInventory.dtsx`

Authored in SQL Server Data Tools (SSDT). Hosted via Azure-SSIS Integration Runtime.

**Control flow**:
1. **File System Task** — verify today's snapshot exists
2. **Execute SQL Task** — truncate staging table
3. **Data Flow Task** — see below
4. **Execute SQL Task** — log row count to audit table
5. **Send Mail Task** — alert on failure

**Data flow**:
1. **Flat File Source** — `dealer_inventory_YYYYMMDD.csv`
2. **Derived Column** — compute `vehicle_age_years`, normalize `make` and `model` to uppercase, parse `listed_at` from various date formats
3. **Conditional Split** — separate `active` vs `inactive` listings
4. **Lookup** (optional) — enrich with `dim_vehicle` from staging DB
5. **OLE DB Destination (active)** — `staging.dealer_inventory_active`
6. **OLE DB Destination (inactive)** — `staging.dealer_inventory_inactive`
7. **Error output** — bad rows redirected to `staging.dealer_inventory_errors` with error description

**Why we keep it intentionally small**: the goal is to honestly demonstrate familiarity with SSIS, not to make SSIS the centerpiece. Build it, ship it, move on.

---

## dbt models

### Staging (`models/staging/`)

One model per source. Light cleaning only — type casts, renaming, source freshness annotations.

```
stg_recalls.sql
stg_listings.sql
stg_registrations.sql
stg_claims.sql
stg_service_records.sql
stg_auction_events.sql
stg_dealer_inventory.sql
stg_documents.sql
```

### Intermediate (`models/intermediate/`)

Multi-source joins not yet at mart granularity.

```
int_vehicle_attributes_unioned.sql    -- merge make/model from registrations, listings, auctions
int_owners_deduplicated.sql
int_events_unioned.sql                -- the unified event stream pre-fact
int_recall_vehicle_join.sql
```

### Marts core (`models/marts/core/`)

```
dim_vehicle.sql            -- materialized as snapshot for SCD2
dim_location.sql
dim_source.sql
dim_date.sql               -- generated via dbt-utils.date_spine
dim_owner_masked.sql
fact_vehicle_event.sql
fact_market_price_daily.sql
fact_recall_exposure.sql
```

### Marts pricing (`models/marts/pricing/`)

```
agg_market_price_by_make_model_month.sql
agg_price_velocity_30d.sql
```

### Marts risk (`models/marts/risk/`)

```
agg_recall_exposure_by_region.sql
agg_fraud_signals_by_vehicle.sql
```

### Snapshots (`snapshots/`)

```
vehicle_snapshot.sql       -- SCD Type 2 strategy on dim_vehicle natural key
owner_snapshot.sql
```

### Tests

Generic tests in YAML alongside each model. Singular tests in `tests/`:

- `tests/vin_check_digit_valid.sql` — every VIN passes check-digit validation
- `tests/odometer_monotonic_per_vin.sql` — except for the labeled-fraud rows, odometer increases over time per VIN
- `tests/dim_vehicle_one_current_per_natural_key.sql`
- `tests/event_timestamp_within_range.sql`

### dbt source freshness

Configure `freshness:` blocks in `_sources.yml` to alert when:
- Recalls source older than 48 hours
- Listings source older than 36 hours
- Registrations older than 6 hours
- Claims older than 6 hours
- Auction stream silver table older than 30 minutes (this is the streaming SLA)

---

## Pipeline observability

A small `_observability` schema collects:

- `_observability.adf_runs` — every ADF pipeline execution
- `_observability.databricks_runs` — every Databricks job run
- `_observability.dbt_runs` — every dbt invocation (artifacts uploaded post-run)
- `_observability.streaming_health` — minute-by-minute lag, throughput
- `_observability.dq_violations` — every quality-check failure

A small Power BI report on this schema gives the operator dashboard.

---

## Backfill strategy

Every pipeline accepts `start_date` and `end_date` parameters. To backfill:

```bash
# ADF
az datafactory pipeline create-run --factory-name vintel-adf \
  --pipeline-name pl_master_orchestrator \
  --parameters '{"start_date":"2025-09-01","end_date":"2025-09-30"}'

# Databricks
databricks jobs run-now --job-id <id> \
  --notebook-params '{"run_date":"2025-09-15","force_full_refresh":"false"}'

# dbt
dbt run --select +fact_vehicle_event --vars '{"run_date":"2025-09-15"}'
```

Document a runbook for backfills at `docs/RUNBOOKS.md` (create as part of Phase 4 polish).
