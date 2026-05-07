# Architecture

This document is the technical blueprint. It assumes you've read `README.md`.

## Design principles

1. **Cloud-native, Azure-first.** Every choice favors Azure-managed services unless a third party (Snowflake, Databricks) is materially better.
2. **Open formats over proprietary.** Delta Lake, Parquet, and standard SQL keep the platform portable.
3. **Streaming + batch where each fits.** Real-time for price/auction signals; batch for slow-changing reference data.
4. **Defense in depth on PII.** Tag at ingest, mask at access, expire on schedule, erase on request.
5. **Reproducible.** Everything provisionable via Terraform; every transformation tested.

## Logical layers

### 0. Sources

| Source | Type | Volume (synthetic) | Cadence | Format |
|--------|------|-------------------|---------|--------|
| NHTSA Recall API | REST | ~30K records | Daily pull | JSON |
| NHTSA VIN Decoder | REST | On-demand | Per-event | JSON |
| Synthetic auction feed | Kafka stream | ~5K events/min peak | Continuous | Avro |
| Synthetic listing snapshots | CSV via SFTP | ~50K listings/day | Daily | CSV |
| Synthetic registration events | JSON via API | ~10K/day | Hourly | JSON |
| Synthetic insurance claims | JSON via API | ~500/day | Hourly | JSON |
| Synthetic service records | CSV via SFTP | ~20K/day | Daily | CSV |
| Bill-of-sale PDFs | Object storage | ~100/day | Daily | PDF |
| Damage report images | Object storage | ~200/day | Daily | JPG |

See `docs/DATA_SOURCES.md` for full schemas and synthetic-generation specs.

### 1. Ingestion layer

**Azure Event Hubs (Kafka API)**
- Purpose: stream auction bids and price-change events
- Topics: `auction.bids`, `listings.price_changes`
- Partitions: 4 (auction), 2 (listings)
- Retention: 1 day (events also persisted to bronze)
- Producer: Python (default) + a Scala producer for one notebook to demonstrate Scala in the streaming path
- Consumer: Databricks Structured Streaming

**Azure Data Factory**
- Purpose: orchestrate batch ingestion + cross-pipeline scheduling
- Pipelines:
  1. `pl_nhtsa_recalls_daily` — REST → ADLS bronze
  2. `pl_listings_sftp_daily` — SFTP → ADLS bronze
  3. `pl_service_records_daily` — SFTP → ADLS bronze
  4. `pl_pdf_documents_daily` — Blob → ADLS bronze
  5. `pl_master_orchestrator` — chains the above + triggers Databricks jobs
- Triggers: schedule + tumbling window for backfills
- Integration runtime: Azure-hosted (default)
- Source control: Git-backed (Azure DevOps or GitHub)

**SSIS package** (one, intentional)
- Purpose: ingest a synthetic "legacy dealer inventory" CSV from a Windows file share into a SQL Server staging DB; SQL Server then exports to ADLS via ADF
- Lets you honestly say: "Built and maintained SSIS packages including data flow tasks, derived columns, conditional splits, and error logging."
- Hosted: SSIS via Azure-SSIS Integration Runtime in ADF (or on a small SQL Server VM during demo)

### 2. Lakehouse layer (ADLS Gen2 + Databricks)

**Storage account layout**:
```
vintelstorage/
├── bronze/
│   ├── nhtsa_recalls/year=2025/month=11/day=15/...parquet
│   ├── auction_bids/year=2025/month=11/day=15/hour=14/...avro
│   ├── listings/year=2025/month=11/day=15/...csv
│   ├── registrations/year=2025/month=11/day=15/...json
│   ├── claims/year=2025/month=11/day=15/...json
│   ├── service_records/year=2025/month=11/day=15/...csv
│   ├── documents_raw/.../pdf
│   └── images_raw/.../jpg
├── silver/                           (Delta tables, partitioned)
│   ├── recalls/
│   ├── auction_events/
│   ├── listings/
│   ├── registration_events/
│   ├── claim_events/
│   ├── service_events/
│   ├── document_extracts/            (OCR output)
│   └── vehicles_master/
├── gold/                             (Delta tables, dim model)
│   ├── dim_vehicle/
│   ├── dim_location/
│   ├── dim_source/
│   ├── dim_date/
│   ├── dim_owner_masked/
│   ├── fact_vehicle_event/
│   ├── fact_market_price_daily/
│   └── fact_recall_exposure/
└── checkpoints/                      (Streaming state)
```

**Medallion responsibilities**:
- **Bronze**: 1:1 with source. Raw, immutable, ingestion metadata stamped (`_ingested_at`, `_source_file`, `_source_system`).
- **Silver**: Cleaned, deduplicated, schema-enforced. PII columns tagged via Unity Catalog. VIN standardized (uppercase, validated with check-digit).
- **Gold**: Business-ready dimensional model. SCD Type 2 on `dim_vehicle` to track ownership/title history.

**Databricks compute**:
- Workspace: Premium tier (required for Unity Catalog + table access controls)
- Clusters:
  - `cluster_batch_jobs` — single-node, autoterminate 10min, runtime 14.x LTS
  - `cluster_streaming` — small autoscale 1–2 nodes, dedicated for streaming jobs
  - `cluster_dev` — interactive, single-node, autoterminate 30min
- Job orchestration: Databricks Jobs (Workflows), one workflow per layer transition
- Code: PySpark across the board, **one Scala notebook** at `databricks/notebooks/streaming/auction_join_scala.scala` doing a watermarked stream-stream join between auction bids and current listings

**Why one Scala notebook**: it is honest. You ran a Spark job in Scala. It is enough to say so in an interview without overclaiming. Don't force Scala everywhere — that would be lying to yourself and the interviewer.

### 3. Warehouse layer (Snowflake + dbt)

**Why Snowflake when we already have Delta**: this is exactly the question a CARFAX interviewer will ask. The answer:
- Lakehouse for engineering, warehouse for business consumers — separation of concerns
- Snowflake's role-based access, query history, and cost attribution are battle-tested for analytics workloads
- Demonstrates familiarity with the de facto modern warehouse
- Real-world architectures often have both

**Snowflake configuration**:
- Account: free trial (30 days, $400 credit)
- Warehouse: `WH_VINTEL_XS` (X-Small, auto-suspend 60s, auto-resume on)
- Databases: `RAW`, `STAGING`, `MARTS`
- Schemas: per source in `RAW`, per domain in `MARTS`
- Roles: `ROLE_ENGINEER`, `ROLE_ANALYST`, `ROLE_SERVICE_API` (least-privilege)

**Loading from Delta to Snowflake**:
- Option A (preferred): Snowflake external tables on ADLS Parquet exports of gold Delta tables
- Option B: Databricks → COPY INTO via Azure Blob staging
- Pick A; document the tradeoff in the README

**dbt project**:
```
dbt/
├── dbt_project.yml
├── profiles.yml.template
├── models/
│   ├── staging/                # 1:1 with Snowflake RAW, light cleaning
│   ├── intermediate/           # joins and enrichments
│   └── marts/
│       ├── core/              # dim/fact published from gold
│       ├── pricing/           # market price aggregations
│       └── risk/              # recall exposure, fraud signals
├── tests/
│   ├── generic/               # not_null, unique, relationships
│   └── singular/              # business rule tests
├── snapshots/                 # SCD Type 2 for dim_vehicle
└── macros/
```

### 4. ML layer

**Use case**: odometer rollback / mileage anomaly detection.

**Why this model**:
- It's a real CARFAX-style problem
- Anomaly detection on time-series per VIN is a clean, well-bounded ML problem
- Doesn't need a billion training examples
- Has a clear business metric (precision @ flagging)

**Feature inputs** (from gold layer):
- All odometer readings for a VIN, ordered by event date
- Time gaps between readings
- Source of each reading (registration, service, listing, auction)
- Vehicle age, make/model class average

**Model**: gradient-boosted classifier (XGBoost) trained on synthesized labels (we know which VINs we corrupted in the synthetic data generator). Compared against an Isolation Forest baseline.

**MLOps pipeline**:
1. **Training** in Databricks: notebook `ml/training/train_odometer_anomaly.ipynb`
2. **Tracking** in MLflow (Databricks-hosted): every run logs params, metrics, model artifact
3. **Registry**: model promoted through `dev` → `staging` → `production` aliases
4. **Serving**: production model exported, packaged in a Docker container running FastAPI, deployed to AKS
5. **CI/CD**: GitHub Actions pipeline retrains weekly, runs eval gates, promotes if precision improves

See `docs/MLOPS.md` for detail.

### 5. API & serving layer

**FastAPI service** at `api/app/main.py`:

Endpoints:
- `GET /vin/{vin}/history` — full event timeline for a VIN
- `GET /vin/{vin}/risk` — calls model, returns fraud risk score
- `GET /vin/{vin}/market-price` — current market price aggregate
- `GET /healthz` — k8s liveness
- `GET /readyz` — k8s readiness (checks Snowflake + model service)

**Container**: Python 3.11 slim base, multi-stage build, non-root user.

**AKS deployment**:
- 1 node pool, `Standard_B2s` (cheap, sufficient)
- Deployments: `vintel-api`, `vintel-model`
- Service type: ClusterIP behind an Ingress controller (ingress-nginx or AGIC)
- Secrets via Azure Key Vault CSI driver
- HorizontalPodAutoscaler on CPU

### 6. Dashboard layer

**Power BI** workspace with 3 reports:

1. **Market Pricing Dashboard** — live + historical price trends by make/model/region
2. **Recall Exposure** — vehicles in scope of active recalls, by region and severity
3. **Fraud Alerts** — flagged VINs with anomaly scores, drill-through to event timeline

Connects to Snowflake via DirectQuery for the live tab, Import for aggregated history.

### 7. Governance layer

See `docs/GOVERNANCE.md` for the full treatment. Summary:

- **Unity Catalog** is the metadata + access plane
- Every PII column is tagged at ingest (`pii_class:owner_name`, `pii_class:address`, etc.)
- Two views per silver/gold table: `*_unmasked` (engineering role) and `*_masked` (analyst role); masking via dynamic views
- **Retention**: lifecycle policies on bronze (90 days), silver (1 year), gold (indefinite); enforced by Delta `VACUUM` + ADLS lifecycle management
- **Right-to-erasure**: workflow notebook accepts an `owner_id`, performs cascading `DELETE` across silver/gold (Delta supports this), logs the action to an immutable audit table
- **Audit log**: every governance action written to a Delta table with `_actor`, `_action`, `_timestamp`, `_target`

## Cross-cutting concerns

### Observability

- **Pipeline health**: Databricks Job alerts → email + Slack webhook
- **Data freshness SLAs**: dbt source freshness checks; alert if stale
- **API metrics**: Prometheus + Grafana on AKS (or Azure Monitor for managed)
- **Model drift**: weekly job comparing current feature distributions to training baseline

### Security

- All secrets in Azure Key Vault, referenced by managed identity
- Storage accounts behind private endpoints in production version (out of scope for portfolio)
- TLS everywhere (AKS ingress with Let's Encrypt cert-manager)
- Network: AKS in a VNet, ADLS firewall allowing only the VNet (production-shape, not strictly needed for demo)

### CI/CD

- **Infrastructure**: `terraform plan` on PR, `terraform apply` on main merge
- **Databricks notebooks**: validated via Databricks CLI, deployed via Databricks Asset Bundles
- **dbt**: `dbt build` runs on PR, deploys to prod schema on main merge
- **API**: Docker build → push to Azure Container Registry → kubectl rollout on main merge
- **ML**: separate workflow for retrain → eval → promote

See `docs/DEVELOPMENT.md` for full CI/CD details.

## Tech-version pinning

| Component | Version |
|-----------|---------|
| Python | 3.11 |
| Node | 20 LTS |
| Databricks Runtime | 14.3 LTS (Spark 3.5, Scala 2.12) |
| Delta Lake | bundled with DBR 14.3 |
| dbt-core | 1.7.x |
| dbt-snowflake | 1.7.x |
| Snowflake driver | latest |
| Terraform | 1.6.x |
| AzureRM provider | 3.x |
| Kubernetes | AKS default stable |
| FastAPI | 0.110+ |
| MLflow | 2.10+ |
| XGBoost | 2.x |

## What is intentionally out of scope

- **Multi-region failover** — too costly, not in scope for a portfolio
- **Real PII** — synthetic only
- **Real auction-house data** — would require legal agreements
- **Production-grade SLAs** — uptime targets are aspirational
- **Cost optimization at scale** — designed for demo workloads, not millions of QPS
