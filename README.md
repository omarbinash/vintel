# VINtel — Real-Time Vehicle Intelligence Platform

> Portfolio-grade data engineering platform that ingests vehicle auction feeds, marketplace listings, recall notices, and simulated registration/insurance events, joins them on VIN, and powers fraud-detection ML models and a real-time market-pricing dashboard.

## What this is

VINtel is an end-to-end demonstration of modern data engineering across:

- **Ingestion**: Azure Data Factory (batch), Event Hubs with Kafka API (streaming), one SSIS package (legacy)
- **Lakehouse**: Azure Data Lake Storage Gen2 + Databricks + Delta Lake (PySpark + one Scala notebook)
- **Warehouse**: Snowflake with dbt
- **MLOps**: MLflow, model serving on Azure Kubernetes Service (AKS) via Docker, GitHub Actions CI/CD
- **Governance**: Unity Catalog with PII tagging, column masking, retention automation, PIPEDA/GDPR/CCPA-aligned right-to-erasure workflow
- **Serving**: FastAPI service on AKS, Power BI dashboard

It is **not** a production product. It is a deliberate cross-section of skills targeting a senior data engineering role.

## Why this domain

Vehicle data is naturally:

- **VIN-keyed** — clear primary key for joins across heterogeneous sources
- **Mixed structured/unstructured** — auction feeds, recall PDFs, listing photos, OCR-able documents
- **Privacy-regulated** — owner PII triggers PIPEDA (Canada), GDPR (EU), CCPA (California) considerations
- **Time-series rich** — every VIN has an event history (sales, registrations, claims, recalls)
- **Adversarial** — odometer rollback, title washing, and salvage-rebrand fraud create real ML use cases

This shape mirrors what companies like CARFAX Canada, Carfax US, AutoCheck, and provincial registries actually deal with.

## Architecture at a glance

```
┌──────────────────────────────────────────────────────────────────┐
│  SOURCES                                                         │
│  • NHTSA Recall API (real)        • Synthetic auction feed       │
│  • NHTSA VIN decoder (real)       • Synthetic registration evts  │
│  • Sample listing snapshots       • Synthetic insurance claims   │
│  • Bill-of-sale PDFs (synthetic)  • Damage report images         │
└────────────────┬─────────────────────────────────────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
┌───────▼──────┐  ┌───────▼────────────┐  ┌──────────────┐
│ Event Hubs   │  │ Azure Data Factory │  │ SSIS Package │
│ (Kafka API)  │  │  (batch ingest)    │  │ (legacy CSV) │
└───────┬──────┘  └───────┬────────────┘  └──────┬───────┘
        │                 │                       │
        └─────────────────┼───────────────────────┘
                          ▼
        ┌─────────────────────────────────────┐
        │  ADLS Gen2 — Bronze (raw)           │
        └─────────────────┬───────────────────┘
                          ▼
        ┌─────────────────────────────────────┐
        │  Databricks — Silver (cleaned)      │
        │  PySpark + Scala (streaming join)   │
        │  Unity Catalog (PII tags + masking) │
        └─────────────────┬───────────────────┘
                          ▼
        ┌─────────────────────────────────────┐
        │  Databricks — Gold (dim model)      │
        │  Delta Lake (ACID + time travel)    │
        └─────────────────┬───────────────────┘
                          ▼
        ┌─────────────────────────────────────┐
        │  Snowflake (warehouse) + dbt        │
        │  Star schema, SCD Type 2 on vehicle │
        └────────┬────────────────────┬───────┘
                 │                    │
        ┌────────▼─────────┐  ┌───────▼─────────┐
        │  Power BI        │  │  FastAPI on AKS │
        │  (dashboards)    │  │  /vin/{vin}/... │
        └──────────────────┘  └───────┬─────────┘
                                      │
                              ┌───────▼─────────┐
                              │ ML Model on AKS │
                              │ Odometer fraud  │
                              │ MLflow tracked  │
                              └─────────────────┘
```

See `ARCHITECTURE.md` for the full technical breakdown.

## Repository structure

```
vintel/
├── README.md
├── ARCHITECTURE.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── DATA_MODEL.md
│   ├── DATA_SOURCES.md
│   ├── PIPELINES.md
│   ├── MLOPS.md
│   ├── GOVERNANCE.md
│   ├── INFRASTRUCTURE.md
│   └── DEVELOPMENT.md
├── infrastructure/
│   ├── terraform/                # Azure resources (IaC)
│   └── kubernetes/               # AKS manifests
├── ingestion/
│   ├── adf/                      # ADF pipeline JSON exports
│   ├── ssis/                     # SSIS package
│   ├── synthetic_data/           # Data generators
│   └── streaming/                # Kafka producer (Python + Scala)
├── databricks/
│   ├── notebooks/
│   │   ├── bronze/
│   │   ├── silver/
│   │   ├── gold/
│   │   └── streaming/            # Includes one Scala notebook
│   └── jobs/                     # Job definitions (JSON)
├── dbt/
│   ├── models/
│   ├── tests/
│   └── dbt_project.yml
├── ml/
│   ├── training/
│   ├── serving/                  # FastAPI + Dockerfile
│   └── mlflow/
├── api/
│   ├── app/                      # FastAPI vehicle history service
│   └── Dockerfile
├── dashboards/
│   └── powerbi/                  # .pbix files + screenshots
├── governance/
│   ├── erasure_workflow/
│   ├── pii_classification.yaml
│   └── retention_policies.yaml
├── tests/
└── .github/
    └── workflows/                # CI/CD
```

## Quick start

> Full setup instructions in `docs/DEVELOPMENT.md`. Below is the 60-second version.

**Prerequisites**:
- Azure subscription (free tier works for most components)
- Snowflake free trial account (30 days)
- Databricks Community Edition or paid workspace
- Python 3.11+, Node 20+, Docker, Terraform 1.6+
- `az` CLI, `databricks` CLI, `snowsql`, `kubectl`, `dbt-core`

**Bootstrap** (after cloning):

```bash
# 1. Provision Azure resources
cd infrastructure/terraform
terraform init && terraform apply

# 2. Generate synthetic source data
cd ../../ingestion/synthetic_data
python generate_all.py --vins 50000 --events 2000000

# 3. Deploy Databricks notebooks
cd ../../databricks
databricks workspace import-dir ./notebooks /Workspace/vintel

# 4. Initialize Snowflake + dbt
cd ../dbt
dbt deps && dbt seed && dbt run

# 5. Build and deploy services
cd ../api && docker build -t vintel-api . && kubectl apply -f ../infrastructure/kubernetes/
```

## Build phases

This project is built in 4 phases. Each is independently demonstrable.

| Phase | Scope | Effort |
|-------|-------|--------|
| **1. Batch foundation** | ADF → ADLS → Databricks (PySpark) → Snowflake → Power BI | ~25 hrs |
| **2. Streaming + Scala** | Event Hubs/Kafka, Structured Streaming, Scala notebook, SSIS | ~25 hrs |
| **3. MLOps** | MLflow, odometer-fraud model, Docker, AKS, FastAPI, GitHub Actions | ~30 hrs |
| **4. Governance** | Unity Catalog, PII masking, retention, erasure workflow, docs | ~20 hrs |

See `ROADMAP.md` for task-level breakdowns.

## Cost expectations

Designed to stay under **CAD $50/month** if you shut down resources between work sessions. Major cost drivers:

- Databricks compute (the big one) — use single-node clusters, terminate aggressively
- AKS — 1 small node pool, scale to zero when not demoing
- Event Hubs — Basic tier
- Snowflake — XS warehouse, auto-suspend at 60s
- ADLS Gen2 — pennies at this data volume

See `docs/INFRASTRUCTURE.md` for cost-control specifics.

## Honest disclaimers

- This is a **portfolio project**, not production. It's intentionally over-engineered to demonstrate skill breadth.
- Synthetic data is used wherever real data is gated, costly, or PII-heavy. It is clearly labeled as such.
- Some "compliance" features (e.g., right-to-erasure) are educational implementations, not legally vetted.
- Performance numbers in the README and dashboard reflect synthetic workloads.

## License

MIT (see `LICENSE`).

## Author

Built by Omar Abdalla as a demonstration of end-to-end data engineering for senior DE roles.
