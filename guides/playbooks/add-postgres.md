# Add Managed PostgreSQL

Provision a Cloud SQL PostgreSQL database and wire it into a Spring Boot or Go service.

## Goal

A managed PostgreSQL instance, accessed via Cloud SQL proxy sidecar, with credentials injected as env vars. Flyway-managed schema. Backwards-compatible migrations.

## Prerequisites

- The application is already on the platform (otherwise start with [bootstrap-service.md](bootstrap-service.md)).
- The GCP project `ent-{appid}-{env}` exists for every environment you intend to deploy to.

## Steps

1. **Provision the instance via the Entur Terraform module.** Use `terraform-google-sql-db//modules/postgresql?ref=v2`. Set `database_version`, `enable_basic_auth` and `enable_iam_auth` — all three are required and have no defaults. The module creates the instance, the application user, and the `PGUSER`, `PGPASSWORD` and `PGINSTANCES` secrets in Secret Manager. It creates no Kubernetes resources. Both environments default to `db-custom-1-3840`, zonal in dev and tst, regional HA in prd. See [terraform-modules.md](../platform/terraform-modules.md#cloud-sql-postgresql).

2. **Enable the Cloud SQL proxy sidecar in Helm.** Set `common.postgres.enabled: true` in `values.yaml`, on common chart v2. The application connects to `localhost:5432`. The chart reads the credentials from Secret Manager through its own ExternalSecrets, so do **not** add `PGUSER`/`PGPASSWORD` to `common.secrets`. See [common-helm.md](../platform/common-helm.md#database-cloud-sql-proxy).

3. **Configure the application datasource.** Spring Boot: set `spring.datasource.url`, `username`, `password` from the injected env vars. See [java.md](../reference/java.md#cloud-sql-connectivity). Go: use `database/sql` with the `pgx` driver and read the same env vars.

4. **Add Flyway migrations.** Place SQL files under `src/main/resources/db/migration/` (Spring Boot) or your Go migration directory. Name as `V1__create_route_table.sql`. Migrations are immutable once applied. See [sql.md](../reference/sql.md) for table/column naming conventions and [architecture.md](../reference/architecture.md#database-design) for rolling-deploy rules.

5. **Size the connection pool.** Total connections = `pods × max_pool_size`. Verify against Cloud SQL `max_connections` (minus 3 reserved) at peak HPA pod count. See [java.md](../reference/java.md#connection-pool-sizing).

6. **(Optional) IAM authentication.** For password-less access, set `enable_iam_auth = true` and list people and groups in `iam_auth_users` and `iam_auth_groups`. The module sets the database flag and creates the users. See [terraform-modules.md](../platform/terraform-modules.md#postgresql-iam-authentication).

## Verify

- `terraform plan` shows the instance, database, user and Secret Manager secrets. No Kubernetes resources: the module stopped creating them in v2.
- After deploy, the pod logs show successful Flyway migration on startup.
- Readiness probe stays green after pod start (verify with `kubectl get pod` in the namespace).
- Connect locally for inspection: `gcloud sql connect <instance>` or via the Cloud SQL proxy on your dev machine.

## See also

- Secrets pattern: [security.md](../reference/security.md#secret-management)
- Helm chart reference: [common-helm.md](../platform/common-helm.md)
- IAM roles: Entur Kompass MCP resource `kompass://guide/iam-roles`
