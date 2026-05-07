# Infrastructure

This document covers Azure resource provisioning, Terraform organization, AKS configuration, and cost-control practices.

## Resources provisioned

| Resource | Tier / SKU | Purpose | Approx monthly cost (CAD) |
|----------|------------|---------|---------------------------|
| Resource group | — | Container | $0 |
| Storage account (ADLS Gen2) | Standard LRS, Hot | Lakehouse storage | $1–5 |
| Databricks workspace | Premium | Compute + Unity Catalog | $0 platform; compute billed separately |
| Databricks compute | DBR 14.3, single-node | ETL jobs | $5–20 (with discipline) |
| Azure Data Factory | Pay-as-you-go | Orchestration | $5–15 |
| Event Hubs namespace | Basic | Streaming ingest | $11 fixed + usage |
| Azure Container Registry | Basic | Container images | $5 |
| AKS cluster | 1× Standard_B2s | Service hosting | $30–40 |
| Key Vault | Standard | Secrets | $1 |
| SQL Server (for SSIS) | Azure SQL Basic OR small VM during demo only | SSIS staging | $5 if Basic, or shutdown VM |
| Log Analytics workspace | Pay-as-you-go | Observability | $0–5 at this scale |
| **Total estimated** | | | **~$60–100/mo running, ~$10/mo idle** |

**Strategies to stay under $50/mo**:
1. Destroy and rebuild infra weekly — Terraform makes this fast
2. Use Databricks Community Edition for development if the workspace tier is too costly
3. Skip AKS until Phase 3, use Container Instances for one-off demos
4. Snowflake free trial covers Phase 1 entirely
5. Shut down SQL Server VM (or pause Azure SQL DB) outside SSIS demo runs
6. Use spot/low-priority VMs for AKS node pool during dev

See [§ Cost control](#cost-control) for details.

## Terraform organization

```
infrastructure/terraform/
├── main.tf                  # Root composition
├── variables.tf
├── outputs.tf
├── versions.tf              # Provider pinning
├── backend.tf               # State backend (local for portfolio)
├── terraform.tfvars.example
├── .gitignore               # Excludes terraform.tfvars and .tfstate
└── modules/
    ├── resource_group/
    ├── storage/             # ADLS Gen2 + containers + lifecycle
    ├── databricks/          # Workspace + access connector + Unity Catalog
    ├── data_factory/        # ADF + integration runtimes
    ├── event_hubs/          # Namespace + 2 hubs
    ├── key_vault/           # Vault + access policies
    ├── container_registry/  # ACR
    ├── aks/                 # Cluster + node pool + addons
    ├── sql_server/          # Azure SQL for SSIS staging
    └── monitoring/          # Log Analytics workspace
```

### Versions

`versions.tf`:

```hcl
terraform {
  required_version = "~> 1.6"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.85"
    }
    databricks = {
      source  = "databricks/databricks"
      version = "~> 1.35"
    }
    azuread = {
      source  = "hashicorp/azuread"
      version = "~> 2.47"
    }
  }
}

provider "azurerm" {
  features {
    resource_group {
      prevent_deletion_if_contains_resources = false
    }
  }
}
```

### State backend

For the portfolio, use local state. Document the upgrade path to remote state in a comment:

```hcl
# backend.tf
# For portfolio: local state.
# For team production, swap to:
#
# terraform {
#   backend "azurerm" {
#     resource_group_name  = "vintel-tfstate-rg"
#     storage_account_name = "vinteltfstate"
#     container_name       = "tfstate"
#     key                  = "prod.terraform.tfstate"
#   }
# }
```

### Naming convention

All resources prefixed `vintel-<env>-<resource>` where `env` is `dev`, `stg`, or `prod`. For storage accounts (which can't have dashes), use `vintel<env><resource>`.

Examples:
- `vintel-dev-rg`
- `vinteldevsa` (storage)
- `vintel-dev-adb` (Databricks)
- `vintel-dev-adf`
- `vintel-dev-eh-ns` (Event Hubs namespace)
- `vintel-dev-acr`
- `vintel-dev-aks`
- `vintel-dev-kv`

## Storage layout (ADLS Gen2)

Storage account `vinteldevsa` with hierarchical namespace enabled. Containers:

| Container | Purpose | Lifecycle |
|-----------|---------|-----------|
| `bronze` | Raw landing zone | Tier to cool at 7d, archive at 30d, delete at 90d |
| `silver` | Cleaned/standardized | Tier to cool at 30d (only) |
| `gold` | Marts | No tiering |
| `checkpoints` | Streaming state | Lifetime of the streaming job |
| `documents` | PDFs and images | Retain 90d |

Lifecycle policy specified in `modules/storage/lifecycle.tf`.

## AKS configuration

`modules/aks/main.tf`:

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  name                = "vintel-${var.env}-aks"
  location            = var.location
  resource_group_name = var.resource_group_name
  dns_prefix          = "vintel-${var.env}"
  kubernetes_version  = "1.28"

  default_node_pool {
    name                = "system"
    node_count          = 1
    vm_size             = "Standard_B2s"
    enable_auto_scaling = true
    min_count           = 1
    max_count           = 2
    os_disk_size_gb     = 30
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin = "kubenet"
    load_balancer_sku = "standard"
  }

  oms_agent {
    log_analytics_workspace_id = var.log_analytics_workspace_id
  }

  key_vault_secrets_provider {
    secret_rotation_enabled = true
    secret_rotation_interval = "5m"
  }

  tags = var.tags
}

resource "azurerm_role_assignment" "acrpull" {
  scope                = var.acr_id
  role_definition_name = "AcrPull"
  principal_id         = azurerm_kubernetes_cluster.main.kubelet_identity[0].object_id
}
```

### Cluster addons

- **OMS agent** for container insights
- **Key Vault Secrets Provider** for mounting Key Vault secrets as files/env vars
- **Ingress** via `helm install ingress-nginx ingress-nginx/ingress-nginx`
- **Cert-manager** for automatic TLS via Let's Encrypt (optional, set up in Phase 3)

### Namespaces

```
default              # System
vintel               # Application workloads
vintel-monitoring    # Prometheus, Grafana
ingress-nginx        # Ingress controller
cert-manager         # TLS automation
```

## Databricks workspace setup

Provisioned via the `azurerm_databricks_workspace` resource and configured via the `databricks` provider after creation.

Configuration in `modules/databricks/main.tf`:

```hcl
resource "azurerm_databricks_workspace" "main" {
  name                = "vintel-${var.env}-adb"
  resource_group_name = var.resource_group_name
  location            = var.location
  sku                 = "premium"  # Required for Unity Catalog
  managed_resource_group_name = "vintel-${var.env}-adb-managed-rg"

  tags = var.tags
}

# After workspace exists, the databricks provider can configure:
# - Unity Catalog metastore assignment
# - External locations (mapping ADLS containers)
# - Catalogs and schemas
# - Cluster policies
# - Service principals
```

Cluster policies (defined in `databricks/clusters/policies/`):

- `policy_dev_interactive` — single-node, autoterminate 30min, max DBU/hour limited
- `policy_batch_jobs` — single-node, autoterminate 10min
- `policy_streaming` — small autoscale 1–2 nodes, no autoterminate

These prevent runaway costs by capping cluster size and forcing autoterminate.

## Event Hubs (Kafka) configuration

`modules/event_hubs/main.tf`:

```hcl
resource "azurerm_eventhub_namespace" "main" {
  name                = "vintel-${var.env}-eh-ns"
  location            = var.location
  resource_group_name = var.resource_group_name
  sku                 = "Basic"
  capacity            = 1
}

resource "azurerm_eventhub" "auction_bids" {
  name                = "auction-bids"
  namespace_name      = azurerm_eventhub_namespace.main.name
  resource_group_name = var.resource_group_name
  partition_count     = 4
  message_retention   = 1
}

resource "azurerm_eventhub" "listings_price_changes" {
  name                = "listings-price-changes"
  namespace_name      = azurerm_eventhub_namespace.main.name
  resource_group_name = var.resource_group_name
  partition_count     = 2
  message_retention   = 1
}
```

Connection string stored in Key Vault as `eventhubs-connection-string`.

## Key Vault setup

All secrets:

| Secret name | Source / value |
|-------------|---------------|
| `snowflake-account-url` | Snowflake account URL |
| `snowflake-username` | Service user |
| `snowflake-password` | (or use key-pair auth, preferred) |
| `snowflake-private-key` | RSA private key (PEM) for key-pair auth |
| `databricks-pat` | Databricks personal access token |
| `eventhubs-connection-string` | Event Hubs SAS connection |
| `acr-admin-password` | ACR admin (or use managed identity) |
| `nhtsa-api-key` | NULL — NHTSA is keyless |
| `slack-alerts-webhook` | Slack webhook for alerts |

Access policies grant:
- ADF managed identity: get/list secrets
- Databricks service principal: get/list secrets
- AKS Key Vault CSI: get/list secrets
- Engineer's user: full

## Cost control

The single biggest cost lever is **Databricks compute**. Compute idle = cost wasted.

### Always-on rules

1. **Cluster autoterminate**: never longer than 10–30 minutes. Set via cluster policy.
2. **Single-node clusters for development**: don't pay for a multi-node cluster while writing notebooks.
3. **Use job clusters**, not all-purpose clusters, for scheduled work — they spin up, run, and terminate.
4. **Snowflake warehouse auto-suspend**: 60 seconds.
5. **AKS HPA min replicas = 1** for non-demo periods; scale to zero when not demoing (`kubectl scale deployment vintel-api --replicas=0`).
6. **Stop SSIS VM** outside scheduled runs.

### Weekly teardown

If you're not actively building this week, run:

```bash
cd infrastructure/terraform
terraform destroy -target=module.aks
terraform destroy -target=module.databricks_compute_resources
# Storage and ACR keep their state cheaply; full destroy if you'll be away >2 weeks
```

### Cost monitoring

- Azure Cost Management: budget alerts at $30, $50, $80 monthly
- Tagging: every resource tagged `project=vintel`, `env=<env>`, `owner=omar`
- Databricks: cost analysis page filtered by tag

### Free-tier substitutions if needed

| Original | Free / cheaper alternative |
|----------|--------------------------|
| Databricks Premium | Databricks Community Edition (no UC, but free) |
| AKS | Azure Container Instances or local Docker for demos |
| Azure SQL for SSIS | Local SQL Server Developer Edition + ngrok or VM only during demo |
| Snowflake | Continues on free trial; afterward, dbt against Databricks SQL Warehouse |
| Event Hubs Basic | Confluent Cloud free tier or local Kafka in Docker |

If forced to substitute, document the substitution in the README so an interviewer doesn't think you're claiming Premium experience without it.

## Disaster recovery (lite)

For a portfolio, RPO/RTO are not real concerns. But document what would be done in production:

- ADLS: GRS replication for gold; LRS sufficient for bronze (re-derivable)
- Snowflake: native time-travel covers 1–7 days; clone before destructive ops
- Terraform state: backup to a separate storage account
- Databricks notebooks: source-controlled in Git, redeployable in minutes
- Secrets: Key Vault soft delete + purge protection enabled

## Setup runbook

Documented in `docs/DEVELOPMENT.md` § "Initial setup". Summary:

```bash
# 1. Authenticate
az login
az account set --subscription <SUB_ID>

# 2. Initialize Terraform
cd infrastructure/terraform
cp terraform.tfvars.example terraform.tfvars
# Edit tfvars with your subscription_id and tenant_id
terraform init
terraform plan
terraform apply

# 3. Configure Databricks
# Get workspace URL from Terraform output
databricks configure --token  # paste the host and a PAT

# 4. Configure Snowflake (manual, done in Snowflake UI)
# Run dbt/snowflake_setup/01_create_objects.sql

# 5. Set up local dbt
cd ../../dbt
cp profiles.yml.template ~/.dbt/profiles.yml
# Fill in Snowflake credentials
dbt debug
dbt deps
```

## Teardown runbook

```bash
cd infrastructure/terraform
terraform destroy
# Confirm yes

# Snowflake: drop the database (or let the trial expire)
# Databricks: workspace deleted with terraform destroy
```
