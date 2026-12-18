# Entur Common Helm Chart

Reference: [entur/helm-charts](https://github.com/entur/helm-charts)

The Entur `common` Helm chart is the standard base chart for deploying applications to Kubernetes. **ALWAYS use the `common` chart for all Kubernetes deployments** -- do not create custom charts from scratch. It provides sensible defaults for Spring Boot and can be configured for Go, Python, or any containerized service.

> **Scope:** this page is a reference for chart values. For provisioning workflows see the playbooks: [add-postgres.md](../playbooks/add-postgres.md), [add-redis.md](../playbooks/add-redis.md), [add-kafka.md](../playbooks/add-kafka.md), [add-custom-domain.md](../playbooks/add-custom-domain.md).

## Naming Convention

Application name = Git repository name = backend URL (`yourapp.entur.io`). Must be unique across Entur, max 63 characters, only `[a-z0-9-]`.

## Setup

### Chart.yaml

```yaml
apiVersion: v2
name: my-application
version: 0.1.0
dependencies:
  - name: common
    version: "2.1.1"      # Example only, not verified against entur/helm-charts as current. Pin to whatever `helm search repo entur/common` reports as current -- do not copy this number without checking.
    repository: "https://entur.github.io/helm-charts"
    alias: common
```

Run `helm dependency update` after creating or modifying `Chart.yaml`. To migrate a chart from v1, follow [UPGRADE.md](https://github.com/entur/helm-charts/blob/main/UPGRADE.md).

### Directory Structure

```text
helm/
  my-application/
    Chart.yaml
    Chart.lock
    values.yaml           # Default values
    env/
      values-kub-ent-dev.yaml     # Dev overrides
      values-kub-ent-tst.yaml     # Test overrides
      values-kub-ent-prd.yaml     # Production overrides
    tests/                # Helm unit tests (optional)
      deployment_test.yaml
```

## Required Values

Every deployment must set these:

```yaml
# values.yaml
common:
  app: my-application
  appId: myapp              # Must match self-service metadata.id (max 10 chars)
  team: my-team             # Team name without "team-" prefix
  container:
    image: my-application   # Docker image name (without registry/tag)
```

> **`appId` must match your self-service `metadata.id`**. The platform creates GCP projects as `ent-{appId}-{env}`. This is used for Secret Manager project references and other GCP resource lookups. See [self-service.md](self-service.md#gcp-project-naming).

```yaml
# env/values-kub-ent-dev.yaml
common:
  env: dev
```

```yaml
# env/values-kub-ent-prd.yaml
common:
  env: prd
```

## Container Configuration

### Resources

```yaml
common:
  container:
    cpu: 0.2          # CPU request in cores (200m)
    memory: 256       # Memory request and limit in Mi
```

- **CPU limit**: ALWAYS leave unset. CPU is compressible -- pods are throttled, not killed. Allow bursting.
- **Memory limit**: The chart sets it equal to `memory`. Memory is incompressible -- exceeding limit causes OOM kills.
- Start small, let VPA recommend optimal settings.

### Replicas and Scaling

```yaml
common:
  deployment:
    minReplicas: 3           # HPA minimum (default: 2 -- omit unless changing)
    maxReplicas: 20          # HPA maximum (default: 10 -- omit unless changing)
```

`deployment.minAvailable` defaults to `50%` -- set it only to change the PDB threshold.

- HPA and PDB are enabled in all environments
- `deployment.forceReplicas` sets a fixed replica count and disables HPA and PDB. `forceReplicas: 1` uses Recreate strategy
- HPA scales on CPU utilization (70% by default, `deployment.cpuUtilization`)
- **PDB percentage gotcha**: Kubernetes rounds `minAvailable` up. With 3 replicas and 80%, ceil(2.4) = 3, preventing all disruption. Use `50%` or ensure enough replicas.

### Health Probes

Probes are enabled by default with the Spring Boot paths `/actuator/health/liveness` and `/actuator/health/readiness`. Spring Boot apps do not need a `probes` block.

**Probe rules:**

- **Liveness**: ALWAYS verify only the app process itself -- checking external deps causes unnecessary restarts.
- **Readiness**: ALWAYS check only **private resources** (own DB, internal cache) -- shared service failures would remove all pods simultaneously.

For non-Spring-Boot (Go, Python):

```yaml
common:
  container:
    probes:
      liveness:
        path: /health/liveness
      readiness:
        path: /health/readiness
```

Custom probe spec:

```yaml
common:
  container:
    probes:
      spec:
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Prometheus Metrics

```yaml
common:
  container:
    prometheus:
      enabled: true
      # path: /metrics    # Go / Python only -- Spring Boot uses the default /actuator/prometheus
```

### Ports

The container port defaults to `8080` (`service.internalPort`) and the service port to `80` (`service.externalPort`). Set them only when your app listens elsewhere:

```yaml
common:
  service:
    internalPort: 8086
```

## Networking

### Ingress

```yaml
common:
  ingress:
    trafficType: api                 # Required: "api", "public", or "http2"
    host: products-api.dev.entur.io  # Per-env override; see hostname pattern below
```

| Traffic Type | Description |
|-------------|-------------|
| `api` | Internal API traffic (default for backend services) |
| `public` | Public-facing traffic (internet-accessible) |
| `http2` | gRPC / HTTP/2 traffic |

When ingress is enabled (`ingress.enabled` is not `false`), ALWAYS ask the user for the `ingress.host` value of each environment before writing it -- NEVER invent a hostname or derive it from the app name. The pattern below is a suggestion to show the user, not a value to fill in yourself. When `ingress.enabled: false`, do not ask for or set `host`.

The platform serves hostnames only under `entur.no`, `entur.io`, and `entur.org`. The `host` value is environment-specific and typically lives in `env/values-kub-ent-<env>.yaml`:

| Environment | Hostname |
|-------------|----------|
| `dev`       | `<app>.dev.entur.{no,io,org}` |
| `tst`       | `<app>.staging.entur.{no,io,org}` -- note `staging`, not `tst` |
| `prd`       | `<app>.entur.{no,io,org}` -- no env token |

TLS is Google-managed and auto-renewed; no certificate work is required. For the full end-to-end flow (request, verify, off-golden-path Firebase / Cloud Run setups), see [playbooks/add-custom-domain.md](../playbooks/add-custom-domain.md).

### gRPC

```yaml
common:
  grpc: true
  ingress:
    trafficType: http2
```

When `grpc: true`, the chart automatically sets gRPC annotations and configures gRPC health checking probes.

## Database (Cloud SQL Proxy)

```yaml
common:
  postgres:
    enabled: true
```

Injects a Cloud SQL proxy sidecar. Application connects to `localhost:5432`.

The chart fetches `PGUSER`, `PGPASSWORD` and `PGINSTANCES` from Secret Manager through its own ExternalSecrets, and injects the credentials as env vars. Do NOT add them to `common.secrets` — the chart creates the `sql-credentials` and `sql-proxy` ExternalSecrets itself. The `terraform-google-sql-db` module writes those secrets.

`postgres.enabled: true` is shorthand for `postgres.instances: [{secretKeyPrefix: PG}]`. Give a different prefix, or several entries, when an application uses more than one instance:

```yaml
common:
  postgres:
    instances:
      - secretKeyPrefix: PG
      - secretKeyPrefix: REPORTING_PG
```

The prefix is the whole contract with Terraform: set `secret_key_prefix` to the same value in the module.

The database name is **not** injected automatically — the module creates the database(s) named in its own `databases` list (see [terraform-modules.md](terraform-modules.md)), and the application must be told which one to use explicitly:

```yaml
common:
  configmap:
    enabled: true
    data:
      DB_NAME: my-app   # must match one of the names in module.postgresql.databases
```

## Secrets (ExternalSecrets)

Sync secrets from Google Secret Manager to Kubernetes:

```yaml
common:
  secrets:
    my-app-secrets:           # K8s Secret name
      - MY_APP_API_KEY        # Secret Manager secret -> env var name
      - EXTERNAL_SERVICE_KEY
    some-service:             # Another K8s Secret
      - X_API_KEY
```

Each entry creates an ExternalSecret syncing named secrets from Secret Manager into a K8s Secret mounted as env vars.

## CronJobs

```yaml
common:
  cron:
    enabled: true
    schedule: "0 2 * * *"    # Daily at 02:00 UTC
```

## Environment Variables

```yaml
common:
  container:
    envFrom:
      - configMapRef:
          name: my-config
    env:
      - name: SPRING_PROFILES_ACTIVE
        value: "cloud"
      - name: JAVA_TOOL_OPTIONS
        value: "-Xmx512m"
```

## Custom HPA Spec

```yaml
common:
  hpa:
    spec:
      minReplicas: 2
      maxReplicas: 20
      metrics:
        - type: Resource
          resource:
            name: cpu
            target:
              type: Utilization
              averageUtilization: 70
```

## Resource Sizing Best Practices

| Resource | Recommendation |
|----------|---------------|
| CPU request | Set for normal load with overhead. Compressible -- pods throttled, not killed. |
| CPU limit | **Do not set.** Allow bursting. |
| Memory request | Set close to real usage including burst. |
| Memory limit | **Set equal to request.** Incompressible -- exceeding causes OOM kills. |

Use VPA recommendations (enabled on all clusters) to tune over time. See [observability](../reference/observability.md) for Grafana dashboards.

## Local Debugging

```bash
# Lint (check for errors):
helm lint helm/my-application/ -f helm/my-application/env/values-kub-ent-dev.yaml

# Template (render K8s YAML locally):
helm template my-application helm/my-application/ -f helm/my-application/env/values-kub-ent-dev.yaml
```

```yaml
# values.yaml
common:
  configmap:
    enabled: true

# env/values-kub-ent-dev.yaml -- "ent-myapp-dev" = ent-{metadata.id}-{env}
common:
  configmap:
    data:
      SPRING_PROFILES_ACTIVE: "dev"
      ENTUR_PERMISSION_PERMISSIONCACHE_URL: "http://permission-store.dev.entur.internal"
```

## Multi-Namespace Deployments

For deploying to multiple namespaces (e.g., different data partitions), use separate values files per namespace:

```text
helm/my-app/
  values.yaml                     # Shared defaults
  env/
    values-kub-ent-dev.yaml       # Primary dev namespace
    values-kub-ent-dev-ep.yaml    # Secondary dev namespace
    values-kub-ent-tst.yaml
    values-kub-ent-tst-ep.yaml
    values-kub-ent-prd.yaml
```

Override `app` and `appId` in secondary namespace values:

```yaml
# env/values-kub-ent-dev-ep.yaml
common:
  app: my-app-ep
  appId: myappep
  ingress:
    host: my-app-ep.dev.entur.io
  postgres:
    instances:
      - secretKeyPrefix: EP_PG
```

Deploy using matrix strategy in GitHub Actions (see [CI/CD workflows](gha-workflows.md)).

## Helm Values Naming Convention

Pattern: `values-kub-ent-{environment}.yaml` or `values-kub-ent-{environment}-{variant}.yaml`

Examples: `values-kub-ent-dev.yaml`, `values-kub-ent-tst-ep.yaml`, `values-kub-ent-prd.yaml`

## Complete Example (Spring Boot with Kotlin)

```yaml
# values.yaml
common:
  app: products-api
  appId: products
  team: produkt
  ingress:
    trafficType: api
  configmap:
    enabled: true
  container:
    image: products-api   # Docker image name only, no registry or tag -- CI/CD substitutes the built reference at deploy time
    cpu: 0.5
    memory: 1000
    prometheus:
      enabled: true
  secrets:
    products-api-secrets:
      - PRODUCTS_API_KEY
      - EXTERNAL_SERVICE_KEY
```

> Adding a database, cache, message broker, or custom domain? Those values are documented in their respective playbooks rather than here -- see the **Scope** note at the top of this page.

```yaml
# env/values-kub-ent-dev.yaml
common:
  ingress:
    host: products-api.dev.entur.io
  deployment:
    maxReplicas: 2
    minAvailable: 40%
  env: dev
  configmap:
    data:
      SPRING_PROFILES_ACTIVE: "dev"
```

```yaml
# env/values-kub-ent-prd.yaml
common:
  ingress:
    host: products-api.entur.io
  deployment:
    maxReplicas: 5
  env: prd
  configmap:
    data:
      SPRING_PROFILES_ACTIVE: "prd"
      LOG_LEVEL: "INFO"
```

## Complete Example (Go Service)

```yaml
# values.yaml
common:
  app: stop-lookup
  appId: stoplkup
  team: data-platform
  container:
    image: stop-lookup
    cpu: 0.1
    memory: 64
    probes:
      liveness:
        path: /health/liveness
      readiness:
        path: /health/readiness
    prometheus:
      enabled: true
      path: /metrics
  ingress:
    trafficType: api
```

## Helm Unit Testing

Use `helm-unittest`:

```yaml
# tests/deployment_test.yaml
suite: deployment tests
templates:
  - templates/deployment.yaml
tests:
  - it: should set the correct image
    set:
      common.container.image: my-app
    asserts:
      - contains:
          path: spec.template.spec.containers
          content:
            image: my-app
```

Run in CI:

```yaml
jobs:
  helm-unittest:
    uses: entur/gha-helm/.github/workflows/unittest.yml@v1
```
