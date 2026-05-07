# Development

This document covers local development setup, the toolchain, CI/CD, testing, and contribution workflow.

## Toolchain

| Tool | Version | Purpose |
|------|---------|---------|
| Python | 3.11 | Primary language |
| Node | 20 LTS | Tooling (Power BI tests, doc tools) |
| Java | 17 | Required for PySpark / Scala |
| Scala | 2.12 (matches DBR 14.3) | One streaming notebook |
| sbt | 1.9 | Scala build |
| Docker | latest stable | Containerization |
| `az` CLI | latest | Azure auth + management |
| `databricks` CLI | latest | Workspace + jobs |
| `kubectl` | matches AKS (1.28) | K8s management |
| `helm` | 3.x | K8s package mgmt |
| Terraform | 1.6 | IaC |
| `dbt-core` + `dbt-snowflake` | 1.7 | Warehouse modeling |
| `snowsql` | latest | Snowflake CLI |
| `uv` (or poetry) | latest | Python deps |
| `pre-commit` | latest | Git hooks |
| `ruff` | latest | Python lint/format |
| `black` | latest | Python format |
| `mypy` | latest | Python types |
| `pytest` | latest | Testing |

## Initial setup

```bash
# 1. Clone
git clone https://github.com/<you>/vintel.git
cd vintel

# 2. Python environment
uv venv  # or: python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
uv pip install -e ".[dev]"  # or: pip install -e ".[dev]"

# 3. Pre-commit
pre-commit install

# 4. Azure auth
az login
az account set --subscription <SUB_ID>

# 5. Databricks auth (after workspace exists)
databricks configure --token

# 6. Snowflake credentials
mkdir -p ~/.dbt
cp dbt/profiles.yml.template ~/.dbt/profiles.yml
# Edit with your Snowflake details

# 7. Verify
make verify
```

## Project root files

```
pyproject.toml          # Python project + deps + tool config
.pre-commit-config.yaml # Git hooks
.python-version         # 3.11
.tool-versions          # asdf-style version manager
Makefile                # Common dev commands
.gitignore
.editorconfig
LICENSE
README.md
ARCHITECTURE.md
ROADMAP.md
CONTRIBUTING.md
```

### `pyproject.toml` skeleton

```toml
[project]
name = "vintel"
version = "0.1.0"
description = "Real-Time Vehicle Intelligence Platform"
requires-python = ">=3.11"
dependencies = [
  "azure-identity>=1.15",
  "azure-storage-blob>=12.19",
  "azure-keyvault-secrets>=4.7",
  "snowflake-connector-python>=3.6",
  "fastapi>=0.110",
  "uvicorn[standard]>=0.27",
  "pydantic>=2.6",
  "structlog>=24.1",
  "httpx>=0.27",
]

[project.optional-dependencies]
dev = [
  "pytest>=8.0",
  "pytest-cov>=4.1",
  "ruff>=0.3",
  "black>=24.2",
  "mypy>=1.8",
  "pre-commit>=3.6",
  "ipykernel>=6.29",
]
synthetic = [
  "faker>=24.0",
  "reportlab>=4.0",
  "Pillow>=10.2",
  "pyarrow>=15.0",
]
ml = [
  "xgboost>=2.0",
  "scikit-learn>=1.4",
  "mlflow>=2.10",
  "hyperopt>=0.2.7",
  "shap>=0.44",
]
streaming = [
  "confluent-kafka>=2.3",
  "avro>=1.11",
]

[tool.ruff]
target-version = "py311"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "B", "UP", "C4", "SIM"]

[tool.black]
line-length = 100
target-version = ["py311"]

[tool.mypy]
python_version = "3.11"
strict = true
ignore_missing_imports = true

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--strict-markers -v"
```

### `Makefile`

```makefile
.PHONY: install verify lint format test integration-test docs clean

install:
	uv pip install -e ".[dev,synthetic,ml,streaming]"
	pre-commit install

verify:
	@echo "Python: $$(python --version)"
	@echo "Node: $$(node --version 2>/dev/null || echo not installed)"
	@echo "Terraform: $$(terraform --version | head -1)"
	@echo "az: $$(az --version 2>/dev/null | head -1 || echo not authed)"
	@echo "Databricks: $$(databricks --version 2>/dev/null || echo not configured)"
	@echo "kubectl: $$(kubectl version --client --short 2>/dev/null || echo not installed)"
	@echo "Snowflake: $$(snowsql --version 2>/dev/null || echo not installed)"

lint:
	ruff check .
	black --check .
	mypy .

format:
	ruff check --fix .
	black .

test:
	pytest tests/unit -v

integration-test:
	pytest tests/integration -v --slow

generate-data:
	python ingestion/synthetic_data/generate_all.py --vins 5000 --events 200000

dbt-build:
	cd dbt && dbt build

docs:
	cd dbt && dbt docs generate && dbt docs serve --port 8081

clean:
	find . -type d -name __pycache__ -exec rm -rf {} +
	find . -type d -name .pytest_cache -exec rm -rf {} +
	find . -type d -name .ruff_cache -exec rm -rf {} +
	rm -rf .mypy_cache .coverage htmlcov
	rm -rf ingestion/synthetic_data/output
```

## Branching strategy

**Trunk-based development** with short-lived feature branches.

- `main` is always deployable
- Feature branches: `feat/<short-description>` or `fix/<short-description>`
- One PR per logical unit; squash-merge into `main`
- Branch protection on `main`: require PR, require passing CI, require linear history

### Commit conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `perf`, `build`.

Examples:
- `feat(silver): add OCR processing for bill-of-sale PDFs`
- `fix(streaming): handle backpressure in auction join`
- `docs(governance): document erasure tombstone strategy`

### PR template

`.github/pull_request_template.md`:

```markdown
## What changed
<short description>

## Why
<reason / link to issue>

## How to verify
- [ ] Tests added/updated
- [ ] Local run instructions:
  ```
  ...
  ```

## Risk
- Backward compatible? Yes/No
- Touches PII paths? Yes/No
- Touches infra? Yes/No

## Checklist
- [ ] Lint passes
- [ ] Tests pass
- [ ] Docs updated
- [ ] No secrets in commit
```

## Testing strategy

### Unit tests (`tests/unit/`)

Pure-Python tests with no external dependencies.

- VIN check-digit validation logic
- Quality score calculation
- Synthetic data generators (output schema, distributions, label correctness)
- FastAPI handlers (mocked Snowflake)
- ML feature engineering functions

Run: `make test`

### Integration tests (`tests/integration/`)

Tests against real services. Marked `@pytest.mark.slow`.

- ADLS read/write
- Databricks notebook execution via `databricks` CLI
- Snowflake query against test schema
- End-to-end: synthetic data → bronze → silver → gold → Snowflake assertion
- Erasure workflow against a sandboxed catalog
- AKS deployment health checks

Run: `make integration-test` (only in CI or after setup)

### dbt tests

Generic and singular tests are part of the dbt project:

```bash
cd dbt
dbt test                                # All tests
dbt test --select stg_listings          # Tests on a model
dbt test --select test_type:singular    # Singular tests only
```

### Notebook tests

Notebooks are tested by running them headlessly via `databricks` CLI in CI:

```bash
databricks runs submit --json @ci/notebook_test_job.json
```

The CI workflow polls the run and reports success/failure.

## CI/CD workflows

All in `.github/workflows/`.

### `ci.yml` — runs on every PR

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - run: pip install -e ".[dev]"
      - run: make lint

  test-unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - run: pip install -e ".[dev,synthetic,ml]"
      - run: make test

  terraform-validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: '1.6.6' }
      - run: |
          cd infrastructure/terraform
          terraform fmt -check -recursive
          terraform init -backend=false
          terraform validate

  dbt-compile:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - run: pip install dbt-core dbt-snowflake
      - run: |
          cd dbt
          dbt deps
          dbt compile --target ci
        env:
          DBT_SNOWFLAKE_ACCOUNT: ${{ secrets.DBT_SNOWFLAKE_ACCOUNT }}
          DBT_SNOWFLAKE_USER: ${{ secrets.DBT_SNOWFLAKE_USER }}
          DBT_SNOWFLAKE_PRIVATE_KEY: ${{ secrets.DBT_SNOWFLAKE_PRIVATE_KEY }}
```

### `terraform.yml` — runs on infra changes

- PR: `terraform plan`, post plan as PR comment
- Main: `terraform apply` with manual approval (GitHub Environments)

### `databricks-deploy.yml` — runs on notebook changes

- PR: validate notebook syntax (`databricks workspace import-dir --dry-run`)
- Main: deploy notebooks to workspace, update job definitions

### `dbt-deploy.yml` — runs on dbt model changes

- PR: `dbt build --target ci` against a dev schema
- Main: `dbt build --target prod`, then `dbt docs generate`, push to GitHub Pages

### `api-deploy.yml` — runs on API changes

- PR: lint, test, build container (no push)
- Main: build, push to ACR with git SHA tag, kubectl rollout

### `ml-train.yml` — scheduled + manual

- Schedule: weekly, Monday 04:00 UTC
- Trigger Databricks job for training
- Poll until complete
- Promote model if eval gates pass

### Secrets needed in GitHub

```
AZURE_CREDENTIALS               # JSON service principal
DBT_SNOWFLAKE_ACCOUNT
DBT_SNOWFLAKE_USER
DBT_SNOWFLAKE_PRIVATE_KEY
DATABRICKS_HOST
DATABRICKS_TOKEN
ACR_LOGIN_SERVER
ACR_USERNAME
ACR_PASSWORD
SLACK_ALERTS_WEBHOOK
```

## Local development workflow

### Working on synthetic data generators

```bash
cd ingestion/synthetic_data
python generate_all.py --vins 1000 --events 50000  # small for fast iteration
ls output/
```

### Working on Databricks notebooks

Two options:

**A. Edit in Databricks UI** (best for first drafts):
- Edit notebook in workspace UI
- Use Databricks Repos to sync to a Git branch
- PR from the workspace branch

**B. Edit locally with VS Code + Databricks extension** (preferred ongoing):
- VS Code Databricks extension allows running cells against a remote cluster
- File lives in repo; edits stay local; runs happen remotely
- Safer for source control

### Working on dbt

```bash
cd dbt
dbt deps
dbt run --select +my_model  # Builds model and upstream deps
dbt test --select my_model
dbt docs generate
dbt docs serve  # Opens local docs site
```

### Working on the FastAPI service

```bash
cd api
uvicorn app.main:app --reload --port 8000
# Open http://localhost:8000/docs
```

Mock Snowflake during development by setting `VINTEL_USE_MOCK_DB=true`.

### Working on infra

```bash
cd infrastructure/terraform
terraform plan -out=tfplan
terraform apply tfplan
```

For a single module:

```bash
terraform apply -target=module.aks
```

### Running the end-to-end pipeline locally

```bash
# 1. Generate synthetic data
make generate-data

# 2. Upload to ADLS
python ingestion/synthetic_data/upload_to_adls.py \
  --account vinteldevsa --container bronze

# 3. Trigger ADF master pipeline
az datafactory pipeline create-run \
  --factory-name vintel-dev-adf \
  --pipeline-name pl_master_orchestrator

# 4. Wait, then trigger Databricks workflows
databricks jobs run-now --job-id <wf_bronze_to_silver_id>
databricks jobs run-now --job-id <wf_silver_to_gold_id>

# 5. Build dbt
make dbt-build

# 6. Spot-check Snowflake
snowsql -q "SELECT COUNT(*) FROM marts.core.fact_vehicle_event;"

# 7. Hit the API
curl https://<aks-ingress>/vin/1HGCM82633A123456/history
```

## Logging conventions

Use `structlog` for structured JSON logs:

```python
import structlog
log = structlog.get_logger()

log.info("event_processed",
         source="auction_stream",
         vehicle_id=vin,
         duration_ms=elapsed,
         success=True)
```

Output to stdout. AKS log aggregation and Databricks job logs both pick this up.

## Secrets handling

**Never commit secrets.** `.gitignore` excludes:

```
.env
.env.*
*.tfvars
!*.tfvars.example
~/.dbt/profiles.yml
**/credentials.json
```

For local development:
- `.env.local` for app-level config
- Read Azure secrets via `az login` + Azure SDK default credentials
- Snowflake credentials in `~/.dbt/profiles.yml`

For CI:
- GitHub Secrets, referenced in workflows
- Service principals scoped to least-privilege

For runtime in AKS:
- Azure Key Vault + Secrets Store CSI driver
- Mounted as files, read by the application at startup

## Documentation upkeep

- Every PR that changes architecture, schemas, or major workflows updates the relevant doc
- The `dbt docs` site is regenerated on every main merge
- Architecture diagrams use Mermaid (renderable inline in GitHub)
- Screenshots of the Power BI dashboard live in `dashboards/powerbi/screenshots/` and are referenced from README

## Onboarding a new contributor

If you eventually invite a contributor or hand this off to anyone:

```
1. Read README.md
2. Read ARCHITECTURE.md
3. Read ROADMAP.md to see where we are
4. Run `make install` and `make verify`
5. Pick up an unassigned task from ROADMAP
6. Open a feature branch, do the work, open a PR
```
