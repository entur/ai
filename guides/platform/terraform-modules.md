# Entur Terraform Modules

> **GCP projects are ALWAYS provisioned through self-service manifests in `.entur/`.** Terraform manages resources _within_ an existing GCP project. See [self-service.md](self-service.md). For help, ask in `#talk-utviklerplattform`.

Always use Entur shared modules instead of raw `google_*` resources for managed services.

## Modules

| Module | Purpose | Source |
|--------|---------|--------|
| [terraform-google-init](https://github.com/entur/terraform-google-init) | Platform and app discovery (required by other modules) | `github.com/entur/terraform-google-init//modules/init?ref=v1` |
| [terraform-google-sql-db](https://github.com/entur/terraform-google-sql-db) | Cloud SQL (PostgreSQL) | `github.com/entur/terraform-google-sql-db//modules/postgresql?ref=v2` |
| [terraform-google-memorystore](https://github.com/entur/terraform-google-memorystore) | Memorystore (Redis) | `github.com/entur/terraform-google-memorystore//modules/redis?ref=v2` |
| [terraform-google-cloud-storage](https://github.com/entur/terraform-google-cloud-storage) | Cloud Storage buckets | `github.com/entur/terraform-google-cloud-storage//modules/bucket?ref=v0.2.4` |

## Directory Structure

```text
terraform/
  main.tf             # Module declarations
  variables.tf        # Input variables
  outputs.tf          # Output values
  providers.tf        # Provider configuration
  env/
    dev.tfvars         # Dev environment values
    tst.tfvars         # Test environment values
    prd.tfvars         # Production environment values
```

## Init Module (Required)

Data-only module that discovers GCP platform and application attributes. All other Entur modules depend on it.

The `app_id` variable **must match your self-service manifest `metadata.id`**. The init module uses it to discover the GCP project (`ent-{app_id}-{env}`) provisioned by the Platform Orchestrator. See [self-service.md](self-service.md#gcp-project-naming).

```hcl
module "init" {
  source      = "github.com/entur/terraform-google-init//modules/init?ref=v1"
  app_id      = var.app_id       # Must match metadata.id from .entur/<appid>.yaml
  environment = var.environment
}
```

Standard variables:

```hcl
variable "app_id" {
  description = "Application ID (must match self-service metadata.id)"
  type        = string
}

variable "environment" {
  description = "Environment: dev, tst, or prd"
  type        = string
}
```

```hcl
# env/dev.tfvars -- app_id must match metadata.id from self-service manifest
app_id      = "products"
environment = "dev"
```

### Init Outputs

| Output | Description |
|--------|-------------|
| `module.init.app.id` | Application ID |
| `module.init.app.name` | Application name |
| `module.init.app.project_id` | GCP project ID |
| `module.init.app.project_number` | GCP project number |
| `module.init.app.owner` | Application owner |
| `module.init.environment` | Environment descriptor |
| `module.init.is_production` | Boolean: is this production? |
| `module.init.kubernetes.project_id` | GKE project ID |
| `module.init.kubernetes.namespace` | Kubernetes namespace |
| `module.init.labels` | Standard labels for all resources |
| `module.init.networks.project_id` | Network project ID |
| `module.init.networks.vpc_name` | VPC name |
| `module.init.networks.vpc_id` | VPC ID |
| `module.init.service_accounts` | Application and project service accounts |

## Cloud SQL (PostgreSQL)

Provisions Cloud SQL PostgreSQL and writes credentials to Secret Manager. From v2 the module creates no Kubernetes resources.

```hcl
module "postgresql" {
  source           = "github.com/entur/terraform-google-sql-db//modules/postgresql?ref=v2"
  init             = module.init
  databases        = ["mydb"]
  database_version = "POSTGRES_16"

  # Required in v2, no defaults. Prefer IAM auth, and enable basic auth only
  # when something still needs a password.
  enable_basic_auth = false
  enable_iam_auth   = true
}
```

### Key Configuration

```hcl
module "postgresql" {
  source    = "github.com/entur/terraform-google-sql-db//modules/postgresql?ref=v2"
  init      = module.init
  databases = ["mydb"]

  # Authentication (required, no defaults)
  enable_basic_auth = false
  enable_iam_auth   = true

  # Machine sizing (optional, has sensible defaults per environment)
  machine_size = {
    cpu    = 1
    memory = 3840
  }

  database_version = "POSTGRES_16"    # Required, no default
  region           = "europe-west1"   # Default

  # Backup (defaults shown)
  enable_backup                    = true
  backup_start_time                = "00:00"
  point_in_time_recovery_enabled   = true

  # Storage
  disk_size             = 10          # Initial size in GB
  disk_autoresize       = true
  disk_autoresize_limit = null        # Auto: 500 (prd), 50 (non-prd)

  # Additional users (optional)
  additional_users = {
    readonly = {}
  }

  # Query performance (optional)
  query_insights_enabled = true
}
```

### Default Machine Sizing

**Last verified against `terraform-google-sql-db@v2.0.0`**: 2026-12-01. Module defaults can change on a new tag without notice here -- if a `terraform plan` shows different values than this table, trust the plan, and update this line with the date and the module tag you compared against.

| Environment | vCPU | Memory | High Availability |
|-------------|------|--------|-------------------|
| Non-production (dev, tst) | 1 dedicated | 3840 MB | No (ZONAL) |
| Production (prd) | 1 dedicated | 3840 MB | Yes (REGIONAL) |

Both environments default to `db-custom-1-3840`. v1 used `db-f1-micro` in non-production, so the first `terraform plan` after upgrading resizes dev and tst instances, which restarts them.

High availability does not exist on shared-core tiers (`db-f1-micro`, `db-g1-small`). Overriding `machine_size` to one of them in prd requires setting `availability_type = "ZONAL"` as well, since the module otherwise picks `REGIONAL` there.

### What Gets Created

- Cloud SQL PostgreSQL instance + database(s)
- Secret Manager secret `PGINSTANCES` with the instance connection name
- With `enable_basic_auth = true`: an application user with a password, and the secrets `PGUSER` and `PGPASSWORD`
- With `enable_iam_auth = true`: the application service account as an IAM database user, and the secret `PGIAMUSER`
- No Kubernetes resources. v1 created a ConfigMap and a Secret; v2 removed them, and the common Helm chart v2 reads credentials from Secret Manager through ExternalSecrets instead

### Application Configuration (Spring Boot)

This path requires `enable_basic_auth = true`. With IAM auth only, there is no password, and the application authenticates as its service account.

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/${DB_NAME}
    username: ${PGUSER}
    password: ${PGPASSWORD}
```

The Cloud SQL proxy sidecar (enabled via `postgres.enabled: true` in Helm) handles connectivity. The application connects to `localhost:5432`.

## Memorystore (Redis)

Provisions Redis with automatic secret and Kubernetes resource creation.

```hcl
module "redis" {
  source = "github.com/entur/terraform-google-memorystore//modules/redis?ref=v2"
  init   = module.init
}
```

### Redis Configuration

```hcl
module "redis" {
  source = "github.com/entur/terraform-google-memorystore//modules/redis?ref=v2"
  init   = module.init

  memory_size_gb    = 1             # Default: 1
  redis_version     = "REDIS_7_0"  # Default
  region            = "europe-west1"

  # High availability
  availability_type = "REGIONAL"    # Default (or ZONAL)
  enable_replicas   = false         # Default
  replica_count     = 1             # 1-5 if replicas enabled

  # Redis configuration
  redis_configs = {
    activedefrag     = "yes"
    maxmemory-policy = "allkeys-lfu"
  }

  maintenance_window = {
    day  = "TUESDAY"
    hour = 0
  }
}
```

### What Gets Created (Redis)

- Memorystore Redis instance
- Secret Manager secrets: `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`
- Kubernetes ConfigMap and Secret with connection info

### Redis Application Configuration (Spring Boot)

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT}
      password: ${REDIS_PASSWORD}
```

### Helm Configuration for Redis Secrets

```yaml
# helm/<app>/values.yaml
common:
  secrets:
    redis-credentials:
      - REDIS_HOST
      - REDIS_PORT
      - REDIS_PASSWORD
```

## Cloud Storage

Buckets are private by default. Avoid making them public unless absolutely necessary.

```hcl
module "cloud-storage" {
  source = "github.com/entur/terraform-google-cloud-storage//modules/bucket?ref=v0.2.4"
  init   = module.init
}

resource "google_storage_bucket_iam_member" "reader" {
  bucket = module.cloud-storage.cloud_storage_bucket.name
  role   = "roles/storage.objectViewer"
  member = "user:example-user@entur.org"
}
```

## PostgreSQL IAM Authentication

Enable IAM authentication to avoid password-based access. From v2 the module owns this: it sets the database flag and creates the users, so do not add `google_sql_user` resources or the `cloudsql.iam_authentication` flag yourself.

```hcl
module "postgresql" {
  source            = "github.com/entur/terraform-google-sql-db//modules/postgresql?ref=v2"
  init              = module.init
  databases         = ["my-database"]
  database_version  = "POSTGRES_16"
  enable_basic_auth = false
  enable_iam_auth   = true

  # The application service account is added automatically. People and groups
  # are added explicitly. Each entry defaults to the role cloudsqlsuperuser.
  iam_auth_users = {
    example = { email = "example-user@entur.org" }
  }
  iam_auth_groups = {
    team = { email = "your-iam-group@entur.org" }
  }
}
```

The instance connection name is published as the Secret Manager secret `PGINSTANCES`, and the IAM database user as `PGIAMUSER`.

## BigQuery

```hcl
resource "google_bigquery_dataset" "example" {
  dataset_id = "example_dataset"
  project    = module.init.app.project_id
  location   = "EU"
  labels     = module.init.labels
}

resource "google_bigquery_dataset_iam_member" "viewer" {
  dataset_id = google_bigquery_dataset.example.dataset_id
  role       = "roles/bigquery.dataViewer"
  member     = "user:example-user@entur.org"
}
```

Grant IAM at the group level when possible. Be cautious with project-level `roles/bigquery.user` -- it allows creating new datasets.

## Workspaces

Entur uses workspaces to manage environments with a single configuration. Each workspace has its own state file.

```bash
terraform init
terraform workspace new dev
terraform apply -var-file=env/dev.tfvars

# Switch environment:
terraform workspace select tst
terraform apply -var-file=env/tst.tfvars
```

Workspace-specific logic:

```hcl
module "postgresql" {
  source            = "github.com/entur/terraform-google-sql-db//modules/postgresql?ref=v2"
  init              = module.init
  databases         = ["my-database"]
  database_version  = "POSTGRES_16"
  enable_basic_auth = false
  enable_iam_auth   = true
  machine_size = {
    tier = terraform.workspace == "prd" ? "db-custom-1-3840" : "db-f1-micro"
  }
}
```

## Backend State

State stored in GCS bucket auto-created by the platform. The bucket name uses your self-service `metadata.id`:

```hcl
terraform {
  backend "gcs" {
    bucket = "ent-gcs-tfa-<metadata.id>"  # e.g. "ent-gcs-tfa-products"
  }
}
```

## Troubleshooting

- **State locked to newer version**: Contact `#talk-utviklerplattform`. GCS bucket has versioning; state can be restored.
- **State locked, no deployments running**: Caused by cancelled `terraform apply`. Use `terraform force-unlock`. Last resort: manually delete lock file from GCS bucket.
- **Resource not created or manually deleted**: `terraform state list` → `terraform state rm <id>` → re-run. For externally created resources, use `terraform import`.
- **Cannot find resource in cloud project**: Ensure tfvars are in `./terraform/env/`. Verify cluster and workspace:

```bash
gcloud container clusters get-credentials <cluster-name> --region europe-west1 --project <gcp-project-id>
terraform workspace select dev
```

## Best Practices

1. **ALWAYS pin module versions** with `?ref=TAG`
2. **Always use the init module** as base for all other modules and resources
3. **Use `module.init.labels`** on all resources for consistent labeling
4. **Use `module.init.app.project_id`** for the `project` field on all resources
5. **Use environment-specific tfvars** in `terraform/env/`
6. **Use GCS backend** for remote state (configured by platform)
7. **Grant on the single resource where the service allows it; grant the application service account's project-level roles in the `.entur/` manifest; other project-level grants may use only roles in `assignable_iam_roles`** in `entur/tf-gcp-apps` (Entur Kompass MCP resource `kompass://guide/iam-roles`)
8. **ALWAYS use Entur modules** for Cloud SQL and Memorystore
9. **Run `terraform plan` in CI** and `terraform apply` in CD via `gha-terraform` workflows
