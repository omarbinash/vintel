# Roadmap

This is the build plan in execution order. Each phase produces a demonstrable artifact. **Build phases sequentially** — later phases depend on earlier ones.

> **For the coding agent**: treat each numbered task as a unit of work. Do not skip ahead. After each task, verify the acceptance criteria before moving on.

## Phase 0: Bootstrap (~5 hrs)

Set up the empty project so everything else has a place to land.

### Tasks

1. [x] **Initialize repository structure** per the tree in `README.md`. Create empty placeholder `.gitkeep` files where needed.
2. **Create `.gitignore`** covering Python, Node, Terraform, Databricks, IDE, OS, and secrets patterns.
3. **Create `LICENSE`** (MIT).
4. **Create `CONTRIBUTING.md`** with branching strategy (trunk-based, short-lived feature branches), commit conventions (Conventional Commits), and PR template.
5. **Set up Python project**: `pyproject.toml` at root using `uv` or `poetry`. Pin Python 3.11. Add common dev deps: `pytest`, `ruff`, `black`, `mypy`, `pre-commit`.
6. **Configure `pre-commit`** with hooks for `ruff`, `black`, `terraform fmt`, `markdownlint`.
7. **Create `.github/workflows/ci.yml`** — minimal PR check running lint + unit tests.
8. **Create empty placeholder docs** for any cross-references that will be filled later.

### Acceptance criteria
- `git clone` → `pre-commit install` → opening a PR runs lint cleanly
- Repo tree matches `README.md`

---

## Phase 1: Batch foundation (~25 hrs)

End-to-end batch flow: synthetic data → ADF → ADLS → Databricks → Snowflake → Power BI. Streaming and ML come later.

### Phase 1.1: Synthetic data generators (~6 hrs)

1. Build `ingestion/synthetic_data/generators/` with one module per source:
   - `vehicles.py` — generates a population of N vehicles with valid VIN check digits
   - `recalls.py` — pulls real NHTSA data + augments with synthetic
   - `listings.py` — daily listing snapshots
   - `registrations.py` — provincial registration events with realistic owner cycles
   - `claims.py` — insurance claim events
   - `service_records.py` — maintenance/service events
   - `auction_bids.py` — auction event stream (used in Phase 2 for streaming, but generator built now)
   - `documents.py` — synthetic bill-of-sale PDFs (use `reportlab`)
   - `images.py` — synthetic damage report images (use `Pillow`)
2. Build `generate_all.py` orchestrator with CLI flags for volume.
3. **Embed labeled fraud cases** in the generator (e.g., 0.5% of VINs have odometer rollback patterns) so we have ground-truth labels for ML evaluation later.
4. Output to `ingestion/synthetic_data/output/` (gitignored).
5. Document the generator in `docs/DATA_SOURCES.md`.

**Acceptance**: `python generate_all.py --vins 50000 --events 2000000` produces a folder of files matching schemas in `docs/DATA_MODEL.md`.

### Phase 1.2: Azure infrastructure (~4 hrs)

1. **Terraform modules** in `infrastructure/terraform/`:
   - `modules/storage/` — ADLS Gen2 with hierarchical namespace, containers for bronze/silver/gold/checkpoints
   - `modules/databricks/` — workspace + access connector for Unity Catalog
   - `modules/datafactory/` — ADF instance with Git integration
   - `modules/keyvault/` — secrets store
2. **Root** `main.tf` composing the modules with sensible defaults.
3. **Variables** with required: subscription_id, tenant_id, location (default `canadacentral`), environment.
4. **Outputs**: storage account name, ADF name, Databricks workspace URL, Key Vault URI.
5. **State backend**: local for portfolio (with a comment showing how to switch to Azure Storage backend).
6. Document apply/destroy in `docs/INFRASTRUCTURE.md`.

**Acceptance**: `terraform apply` creates all resources idempotently; `terraform destroy` cleans them up.

### Phase 1.3: Bronze ingestion via ADF (~4 hrs)

1. Build ADF pipelines using the ADF UI, then export to JSON in `ingestion/adf/`:
   - `pl_nhtsa_recalls_daily`
   - `pl_listings_sftp_daily`
   - `pl_registrations_api_hourly`
   - `pl_claims_api_hourly`
   - `pl_service_records_sftp_daily`
   - `pl_master_orchestrator`
2. Use parameterized linked services (Key Vault for secrets).
3. Land all data in `bronze/` partitioned by `year/month/day`.
4. Add `_ingested_at`, `_source_file`, `_source_system` metadata columns.
5. Document each pipeline in `docs/PIPELINES.md`.

**Acceptance**: Triggering `pl_master_orchestrator` ingests all sources for a given day into bronze.

### Phase 1.4: Silver transformations (Databricks PySpark) (~5 hrs)

1. Create Databricks notebooks under `databricks/notebooks/silver/`:
   - `silver_vehicles.py` — dedupe, standardize VINs, split first/last name into separate fields
   - `silver_recalls.py`
   - `silver_listings.py`
   - `silver_registrations.py`
   - `silver_claims.py`
   - `silver_service_events.py`
   - `silver_documents.py` — OCR pipeline for PDFs (reuse OCR knowledge from your professional work)
2. Each notebook reads from bronze, writes Delta to silver, runs basic data quality checks (`pyspark.sql.functions` + `dbutils.data.summarize` or `great_expectations` lite).
3. Tag PII columns using Unity Catalog tag API.
4. Build `silver_vehicles_master.py` to merge vehicle attributes from all sources into a single unified entity.
5. Wire into a Databricks Workflow `wf_bronze_to_silver`.

**Acceptance**: Workflow runs end-to-end, all silver tables populated, PII tags visible in Unity Catalog.

### Phase 1.5: Gold dimensional model (~3 hrs)

1. Notebooks under `databricks/notebooks/gold/`:
   - `gold_dim_vehicle.py` — SCD Type 2 with `valid_from`, `valid_to`, `is_current`
   - `gold_dim_location.py`
   - `gold_dim_source.py`
   - `gold_dim_date.py` — generated calendar
   - `gold_dim_owner_masked.py` — owners with masked PII
   - `gold_fact_vehicle_event.py` — unified event stream (registrations, claims, services, recalls, sales)
   - `gold_fact_market_price_daily.py` — daily aggregations (filled when streaming arrives in Phase 2)
   - `gold_fact_recall_exposure.py`
2. Wire into workflow `wf_silver_to_gold`.
3. Document the dimensional model in `docs/DATA_MODEL.md` with an ERD (use Mermaid).

**Acceptance**: Gold tables populated; an analyst can answer "how many vehicles in Ontario have an open recall and were sold in the last 90 days?" with a single SQL join.

### Phase 1.6: Snowflake + dbt (~5 hrs)

1. Sign up for Snowflake free trial.
2. Create databases, schemas, warehouse, roles via SQL scripts in `dbt/snowflake_setup/`.
3. Configure external tables on ADLS gold Parquet via Snowflake `EXTERNAL TABLE`.
4. Initialize dbt project at `dbt/`:
   - `dbt_project.yml` configured for Snowflake
   - `profiles.yml.template` (real `profiles.yml` is gitignored)
   - Sources defined in `models/staging/_sources.yml`
5. Build dbt models:
   - `staging/stg_*.sql` — 1:1 with sources, light cleaning
   - `intermediate/int_*.sql` — joins
   - `marts/core/dim_*.sql`, `fact_*.sql` — published marts
6. Write tests:
   - Generic: `not_null`, `unique`, `relationships`, `accepted_values`
   - Singular: VIN check-digit validation, odometer-monotonicity-per-VIN
7. Configure dbt snapshots for `dim_vehicle` SCD Type 2.
8. Generate dbt docs and commit the `target/` artifacts to a `gh-pages`-style branch (or as a simple README link).

**Acceptance**: `dbt build` runs cleanly; dbt docs site is accessible; lineage graph shows source-to-mart traceability.

### Phase 1.7: Power BI dashboards (~2 hrs)

1. Connect Power BI Desktop to Snowflake via the native connector.
2. Build the three reports listed in `ARCHITECTURE.md` § 6.
3. Save `.pbix` files to `dashboards/powerbi/`.
4. Export screenshots to `dashboards/powerbi/screenshots/` for the README.

**Acceptance**: Three working reports with screenshots committed.

### Phase 1 demo
By end of Phase 1, you can demo: synthetic vehicles → ADF ingest → Databricks transform → Snowflake serve → Power BI visualize. **You can credibly apply to the role with just this much built.**

---

## Phase 2: Streaming + Scala + SSIS (~25 hrs)

Add the streaming dimension and the legacy/Scala touches.

### Phase 2.1: Event Hubs with Kafka API (~3 hrs)

1. Add Event Hubs namespace + 2 hubs (`auction-bids`, `listings-price-changes`) to Terraform.
2. Configure Kafka-compatible endpoint.
3. Document connection strings in Key Vault.

**Acceptance**: Kafka client (e.g., `kcat`) can produce/consume to/from the hubs.

### Phase 2.2: Producers (~4 hrs)

1. **Python producer** at `ingestion/streaming/producer_python.py`:
   - Reads from synthetic auction generator
   - Publishes to `auction-bids` topic at configurable rate
   - Avro-serialized with schema registry (or JSON if simplifying)
2. **Scala producer** at `ingestion/streaming/producer_scala/`:
   - Same purpose for `listings-price-changes`
   - Built with sbt
   - Use this to honestly say you've written a Kafka producer in Scala
3. Both runnable as `docker-compose` services for local dev.

**Acceptance**: Both producers run continuously without errors; events visible via Event Hubs metrics.

### Phase 2.3: Structured Streaming consumer (~6 hrs)

1. Notebook `databricks/notebooks/streaming/auction_stream_pyspark.py`:
   - Reads `auction-bids` from Kafka
   - Watermarks at 10 minutes
   - Aggregates: 5-minute tumbling windows of bid count, max bid, avg bid per vehicle class
   - Writes to silver Delta `silver.auction_events_5min`
2. **Scala notebook** `databricks/notebooks/streaming/auction_join_scala.scala`:
   - Reads `auction-bids` and `listings-price-changes` streams
   - Stream-stream join on `vehicle_id` with watermark
   - Computes price-vs-bid spread
   - Writes to silver Delta `silver.auction_listing_join`
3. Configure both as continuous Databricks jobs on the streaming cluster.

**Acceptance**: Streaming jobs run for 30+ minutes without OOM or backpressure; output tables update in near-real-time.

### Phase 2.4: Streaming-to-gold integration (~3 hrs)

1. Update `gold_fact_market_price_daily.py` to consume from streaming silver tables.
2. Add a daily rollup job triggered after end-of-day cutover.
3. Update Power BI dashboard with real-time tab using DirectQuery.

**Acceptance**: Power BI shows price changes within ~1 minute of producer events.

### Phase 2.5: SSIS package (~4 hrs)

1. Spin up a small Windows VM in Azure (or use an existing Windows machine) with SQL Server Developer + SSDT.
2. Build `ingestion/ssis/DealerInventory.dtsx`:
   - Source: flat file (CSV) on file share
   - Data flow: derived columns (compute age, normalize make/model), conditional split (separate active/inactive listings), error logging to a SQL table
   - Destination: SQL Server staging table
3. Configure Azure-SSIS Integration Runtime in ADF.
4. Trigger the SSIS package from `pl_master_orchestrator`.
5. Add a parallel ADF Copy activity to land the staging table into ADLS bronze as Parquet.

**Acceptance**: Daily SSIS run completes; data flows from CSV → SQL Server → ADLS via ADF + SSIS chain.

### Phase 2.6: Streaming observability (~5 hrs)

1. Add structured logging to producers (JSON to stdout, picked up by AKS log aggregation when containerized).
2. Add Databricks job alerts for streaming lag.
3. Build a tiny `streaming_health.py` notebook publishing metrics to a `_observability.streaming_health` Delta table.
4. Add a Power BI page showing producer rate, consumer lag, and end-to-end latency.

**Acceptance**: Operator can see at a glance whether the streaming pipeline is healthy.

### Phase 2 demo
By end of Phase 2, you can demo live event flow + Scala in production code path + a legacy SSIS integration.

---

## Phase 3: MLOps (~30 hrs)

Train, register, deploy, monitor an odometer-fraud detection model.

### Phase 3.1: Feature engineering (~4 hrs)

1. Notebook `ml/training/01_features.ipynb`:
   - Per-VIN time series of odometer readings from `fact_vehicle_event`
   - Engineered features: gaps, deltas, monotonicity violations, source diversity, age-normalized rate
2. Output: feature table `ml.features_odometer` in gold.
3. Document features in `docs/MLOPS.md`.

**Acceptance**: Feature table populated; `df.describe()` shows non-null, sensible distributions.

### Phase 3.2: Training (~5 hrs)

1. Notebook `ml/training/02_train_xgboost.ipynb`:
   - Train/test/holdout split (60/20/20, with stratification on label)
   - XGBoost classifier
   - Hyperparameter tuning via `hyperopt` + MLflow
   - Log every run to MLflow with params, metrics (precision, recall, AUC, precision@k)
2. Notebook `ml/training/03_baseline_isolation_forest.ipynb`:
   - Isolation Forest baseline for comparison
3. Pick the better model based on precision@1% (we want few false positives in fraud flagging).

**Acceptance**: Best model registered in MLflow Model Registry under name `vintel.odometer_anomaly`.

### Phase 3.3: Model packaging (~5 hrs)

1. `ml/serving/Dockerfile`:
   - Multi-stage build
   - Base: `python:3.11-slim`
   - Loads model from MLflow Registry at startup
   - Runs FastAPI app exposing `/predict`
2. `ml/serving/app/main.py` — FastAPI with `/predict` and `/healthz`.
3. Build script `ml/serving/build.sh` that builds, tags with model version, pushes to Azure Container Registry (ACR).

**Acceptance**: Container runs locally and returns predictions for sample requests.

### Phase 3.4: AKS deployment (~6 hrs)

1. Add AKS module to Terraform (`infrastructure/terraform/modules/aks/`):
   - 1 system node pool, `Standard_B2s`, 1–2 nodes
   - Managed identity with ACR pull access
   - Azure Key Vault CSI driver enabled
2. K8s manifests in `infrastructure/kubernetes/`:
   - `namespace.yaml`
   - `model-deployment.yaml` + `model-service.yaml`
   - `api-deployment.yaml` + `api-service.yaml` (the vehicle history API from Phase 3.5)
   - `ingress.yaml` (ingress-nginx)
   - `hpa.yaml` for both deployments
3. Deploy via `kubectl apply -k`.

**Acceptance**: `curl https://<ingress>/predict` returns a model prediction.

### Phase 3.5: Vehicle history FastAPI service (~5 hrs)

1. `api/app/main.py` with the endpoints listed in `ARCHITECTURE.md` § 5.
2. Snowflake connection via `snowflake-connector-python`, credentials from Key Vault via CSI driver.
3. Calls model service for `/risk` endpoint (internal cluster DNS).
4. Caching layer with Redis (add to AKS) for hot VINs.
5. OpenAPI docs auto-generated and served at `/docs`.

**Acceptance**: All endpoints work end-to-end against Snowflake-backed data.

### Phase 3.6: CI/CD (~5 hrs)

1. `.github/workflows/ml-train.yml`:
   - Manual + weekly cron trigger
   - Runs training notebook via `databricks` CLI
   - Compares new model to current production via eval gate
   - Promotes to production if precision improves by ≥0.5%
2. `.github/workflows/api-deploy.yml`:
   - PR: lint, test, build container
   - Main: push to ACR, kubectl rollout
3. `.github/workflows/dbt-deploy.yml`:
   - PR: `dbt build` against dev schema
   - Main: `dbt build` against prod schema, generate docs, deploy to GitHub Pages
4. `.github/workflows/terraform.yml`:
   - PR: `terraform plan` posted as comment
   - Main: `terraform apply` (with manual approval gate)

**Acceptance**: All workflows run green on a sample PR.

### Phase 3 demo
By end of Phase 3, you can demo end-to-end ML lifecycle from feature engineering through retraining to deployed model serving real predictions via a containerized API.

---

## Phase 4: Governance (~20 hrs)

The differentiator. Most portfolio projects skip this; yours won't.

### Phase 4.1: Unity Catalog setup (~3 hrs)

1. Enable Unity Catalog on the Databricks workspace (already provisioned by Terraform).
2. Create catalogs: `vintel_dev`, `vintel_prod`.
3. Map ADLS containers as external locations.
4. Create three groups: `engineers`, `analysts`, `service_apps`.
5. Document the access model in `docs/GOVERNANCE.md`.

### Phase 4.2: PII classification (~3 hrs)

1. Author `governance/pii_classification.yaml` mapping every column in silver/gold to a PII class:
   - `none`, `quasi_identifier`, `direct_identifier`, `sensitive`
2. Notebook `governance/apply_tags.py` that reads the YAML and applies Unity Catalog tags.
3. Run as a job that re-applies tags after any DDL change.

**Acceptance**: Every column has a PII tag visible in Unity Catalog UI.

### Phase 4.3: Column masking (~4 hrs)

1. SQL function `mask_string(input STRING, role STRING)` registered in Unity Catalog.
2. Dynamic views created for every table containing PII:
   - `silver.vehicles_master` → also expose `silver.vehicles_master_masked`
   - Masked view applies `mask_string(col, current_user_role())` to each PII column
3. Grants:
   - `engineers` → unmasked
   - `analysts`, `service_apps` → masked only

**Acceptance**: A user in the `analysts` group querying `vehicles_master_masked` sees masked values; same query as `engineers` returns unmasked.

### Phase 4.4: Retention automation (~3 hrs)

1. ADLS lifecycle policies on bronze: tier to cool at 30 days, delete at 90.
2. Delta `VACUUM` jobs scheduled weekly with retention 7 days.
3. Silver retention: 365 days, deletes via timestamped predicate.
4. Gold: indefinite, but PII fields in `dim_owner_masked` rotate every 90 days.
5. Document in `governance/retention_policies.yaml`.

**Acceptance**: Synthetic test data older than retention is automatically removed.

### Phase 4.5: Right-to-erasure workflow (~4 hrs)

1. Notebook `governance/erasure_workflow/erase_owner.py`:
   - Input: `owner_id`
   - Cascading deletes across all silver and gold Delta tables touching that owner
   - Updates `dim_owner_masked` to a tombstone record
   - Writes audit row to `governance.erasure_audit`
2. Wrap as a Databricks job invokable via REST API with auth.
3. Build a tiny CLI in `governance/erasure_workflow/cli.py` for operators.
4. Write integration test that proves owner data is unreachable post-erasure.

**Acceptance**: Calling the workflow with a valid `owner_id` removes all traces and creates an audit record.

### Phase 4.6: Audit log + observability (~3 hrs)

1. Delta table `governance.audit_log` with: `_actor`, `_action`, `_target`, `_timestamp`, `_metadata`.
2. Hook into:
   - Erasure workflow
   - Tag changes
   - Mask policy changes
   - Privileged data access (sample-based, not exhaustive)
3. Power BI page on this table for governance officer dashboard.

**Acceptance**: Every privileged action produces an audit row.

### Phase 4 demo
By end of Phase 4, you can demonstrate to an interviewer:
- "Here's a column being masked based on my role"
- "Here's a synthetic owner being erased across the entire platform in under a minute, with audit trail"
- "Here's the retention policy enforcing automatic data minimization"

---

## Final polish (~10 hrs)

1. README updates: insert real screenshots, real architecture diagram (export from a tool like Excalidraw), demo GIFs.
2. Record a 5-minute Loom walkthrough; embed in README.
3. Write a blog post (or LinkedIn article) with the why-and-how. Link from README.
4. Resume bullet polish (see `README.md` § "Resume bullets" once these are validated against what you actually built).
5. Practice the 60-second elevator pitch.

## Total effort

~115 hours of focused work. At 10 hrs/week of side-project time, that's ~12 weeks. At 20 hrs/week, ~6 weeks. Build phases 1 and 2 first; you can credibly interview with just those two phases done while phases 3 and 4 are in progress.
