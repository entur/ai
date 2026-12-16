# Go Standards

Go conventions for Entur applications. Read [CONVENTIONS.md](../../CONVENTIONS.md) first for cross-language standards.

- **Target audience**: developers and AI agents building Go services for Entur.
- **Intent**: Go services follow Entur runtime, HTTP, Docker, database, Redis, metrics, and logging conventions.
- **Scope**: Go project layout, application patterns, testing, Postgres, Redis, Prometheus metrics, and structured logging. Cross-language rules live in [CONVENTIONS.md](../../CONVENTIONS.md).

## Runtime and Build

- **Go version**: latest stable (currently 1.26+)
- **Modules**: Go modules (`go.mod`)
- **Linting**: `golangci-lint`
- **Framework**: standard library `net/http` (Go 1.26+ routing) or minimal frameworks only

## Project Structure

The layout below is for services. Create only the packages you need now; libraries do not get service layers to match it.

```text
my-service/
  cmd/
    my-service/
      main.go               # Entry point
  internal/
    handler/                # HTTP handlers
    service/                # Business logic
    repository/             # Data access
    model/                  # Domain types
    config/                 # Configuration loading
  pkg/                      # Public reusable packages (if any)
  Dockerfile
  go.mod
  go.sum
  .golangci.yml
```

- `internal/` for application-private code (enforced by Go compiler)
- `cmd/` for application entry points
- `pkg/` only for code intended to be imported by other projects (rare)

## Dockerfile

See [docker.md](docker.md) for Dockerfile conventions and base images. Go-specific example:

```dockerfile
FROM golang:1.26-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server ./cmd/my-service

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=builder /app/server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

## Application Patterns

### Main Entry Point

The main function should:

- Load configuration from environment variables
- Create `http.ServeMux` and register routes
- Configure `http.Server` with timeouts (ReadTimeout: 10s, WriteTimeout: 30s, IdleTimeout: 60s)
- Implement graceful shutdown using `signal.NotifyContext` for SIGINT/SIGTERM
- Use `server.Shutdown` with a timeout context for clean shutdown

### Health Checks

Services bind to **port 8080** (Entur convention; matches the common Helm chart default and the Dockerfile `EXPOSE 8080`). Register liveness (`GET /health/liveness`) and readiness (`GET /health/readiness`) endpoints on that port. Liveness returns `200 OK` unconditionally. Readiness checks private dependencies (e.g., DB ping) and returns `503` if unavailable.

Helm values for custom health paths:

```yaml
common:
  container:
    probes:
      liveness:
        path: /health/liveness
      readiness:
        path: /health/readiness
```

### HTTP Handlers

Use handler structs with service and logger dependencies, created via constructor functions (`NewXxxHandler`). Use `r.PathValue("id")` for path parameters (Go 1.22+). Return JSON with `json.NewEncoder(w).Encode()`. Handle errors by returning appropriate HTTP status codes -- ALWAYS return client-safe error responses.

### Error Handling

- Define sentinel errors for known conditions (`var ErrNotFound = errors.New(...)`)
- Wrap errors with `fmt.Errorf("context: %w", err)` to preserve the chain
- Use sentinel errors for expected conditions
- Use `errors.Is()` / `errors.As()` to check error types
- ALWAYS handle errors explicitly

### Configuration

Use environment variables for all configuration. Use `caarlos0/env` struct tags (e.g., `env:"PORT" envDefault:"8080"`) or `os.Getenv`. Create a `Config` struct and a `Load()` function that returns `(*Config, error)`.

## Lean Go

Make the smallest clear change that solves the task, and add a test only where it protects something. Clarity and useful coverage come first; fewer lines are the result, never the goal. The review gate, finding triage and size signals live in [the entur-pr-review checklist](../../skills/entur-pr-review/references/checklist.md#deletion-pass); measure a Go change with the [size line](#measure-the-size-of-a-change).

### Implementation

- **Implement what was asked.** Remove unused scaffolding before handing over. Do **not** add features, options, files or tests the task did not ask for.
- **No speculative API.** Add an exported identifier, option, interface, package or test seam only for a present caller or boundary. In a library, name the consuming module and draft its change (an untracked `go.work`) before releasing. An `Example` function alone is not demand. Do **not** define an interface on the implementing side "for mocking" (Go Code Review Comments).
- **Least mechanism.** Use a language construct first, then the standard library, then a dependency the module already has. A new module, test-only ones included, needs a stated reason in the PR. A repository rule that forbids dependencies wins. If a project rule forces hand-written code, change the rule.
- **Validate at trust boundaries:** input, configuration, and values returned by interfaces a caller can implement. Inside the package, rely on the invariants your constructors establish and state them in the doc comment. Do **not** add branches or tests for states the exported API cannot produce.

```go
// Correct: the standard library formats the escape.
fmt.Fprintf(&b, `\u{%04X}`, r)
```

```go
// Wrong: hand-written hex digits re-implement fmt.
const digits = "0123456789ABCDEF"
for j := n - 1; j >= 0; j-- {
 b.WriteByte(digits[r>>(4*j)&0xf])
}
```

### What to Test

- **Test what matters:** changed exported behaviour; security and trust boundaries (authorization, parsers and decoders, output escaping); a regression test for each real bug; failure modes callers branch on (sentinel errors, unknown outcomes, cancellation). Say in the PR what existing tests did not already protect.
- **Test each invariant once**, in the package that owns it, through the exported API where you can. Add an integration test only for a wiring risk unit tests cannot show. Test unexported code only when it is a self-contained algorithm.
- **Derive expected values independently** of the code under test: by hand, from a specification, or from another implementation. Check errors with `errors.Is` and `errors.As`, never by comparing strings. Assert exact text or bytes only for a wire or safety contract.
- **Do not test the text of documentation, workflow files, Terraform or Go source.** Use `gofmt`, `go vet`, `golangci-lint`, `actionlint` or a policy check instead. A semantic check of a security invariant, such as an IAM scope, is fine when no native tool covers it. Import-graph and shipped-artifact checks are also allowed. Retire an existing guard, together with its instruction, only once its safety property is covered elsewhere.
- **Coverage** (`go test -cover`) shows untested code. It is not a target.

### How to Test

- Use the standard `testing` package. Report `got` and `want` in the Test function.
- Use one table with `t.Run` for cases that share logic, and separate Test functions when the logic differs.
- Setup helpers call `t.Helper()`. Do **not** use assertion libraries such as testify (Go FAQ, Google Go Style Guide).
- Pick the form for the guarantee: `Example` functions for usage, fuzz tests for parsers and decoders, golden files for wire formats, `testing/synctest` for time and timeouts, `httptest` at HTTP boundaries, Testcontainers for a database whose behaviour matters ([Postgres](#postgres-cloud-sql), [Redis](#redis-memorystore)).

```go
func TestParseInterval(t *testing.T) {
 tests := []struct {
  in   string
  want time.Duration
 }{
  {"90s", 90 * time.Second},
  {"1h30m", 90 * time.Minute},
 }
 for _, tt := range tests {
  t.Run(tt.in, func(t *testing.T) {
   got, err := ParseInterval(tt.in)
   if err != nil {
    t.Fatalf("ParseInterval(%q): %v", tt.in, err)
   }
   if got != tt.want {
    t.Errorf("ParseInterval(%q) = %v, want %v", tt.in, got, tt.want)
   }
  })
 }
}
```

```go
// Wrong: an assertion library, and a test that pins documentation text.
require.Equal(t, want, got)
doc, _ := os.ReadFile("../../docs/tools.md")
require.Contains(t, string(doc), "## read_logs")
```

### Measure the Size of a Change

Run this from the repository root before handing over a local Go change. Replace `origin/main` with the default branch if needed. Compare the totals with the [deletion pass](../../skills/entur-pr-review/references/checklist.md#deletion-pass). Adjust `SUPPORT` to match test-support packages such as `httptest` and `mcpkittest`.

```bash
SUPPORT='(^|/)[a-z0-9]+test/'
exclude=':(exclude,glob)**/testdata/**'
{
  git diff --numstat --merge-base origin/main -- . "$exclude"
  git ls-files --others --exclude-standard -z -- '*.go' '*.md' '*.adoc' "$exclude" |
    while IFS= read -r -d '' file; do
      [[ -f "$file" && ! -L "$file" ]] || continue
      printf '%s\t0\t%s\n' "$(awk 'END {print NR}' < "$file")" "$file"
    done
} | awk -F '\t' -v s="$SUPPORT" '
  $3~/_test\.go$/{t+=$1;next} $3~/\.go$/&&$3~s{u+=$1;next} $3~/\.go$/{p+=$1;next} $3~/\.(md|adoc)$/{d+=$1}
  END{printf "prod +%d tests +%d support +%d docs +%d (tests+support):prod %.1f\n",p,t,u,d,(p?(t+u)/p:0)}'
```

## Postgres (Cloud SQL)

Entur uses **Google Cloud SQL for PostgreSQL**. Infrastructure via `terraform-google-sql-db` (see [terraform-modules.md](../platform/terraform-modules.md#cloud-sql-postgresql)). The app connects via the Cloud SQL Auth Proxy sidecar (configured in Helm, see [common-helm.md](../platform/common-helm.md#database-cloud-sql-proxy)) at `localhost:5432`. `PGUSER`/`PGPASSWORD` are written to Secret Manager by the module and injected by the common chart through its own ExternalSecrets. `DB_NAME` is **not** auto-injected -- set it explicitly as an application-owned ConfigMap value matching one of the module's `databases` entries.

For query design, indexing, transactions, migrations, and Cloud SQL operational patterns see [sql.md](sql.md). Go-specific notes below.

### Driver

Prefer [`jackc/pgx/v5`](https://github.com/jackc/pgx) (`pgxpool` for pooled access). `database/sql` + `lib/pq` is acceptable when an existing dependency requires the `sql.DB` interface.

### Connection Pool

Tune against worst-case HPA pod count -- total connections = `pods * MaxOpenConns` must stay below Cloud SQL `max_connections - 3`.

```go
pool.Config().MaxConns = 10
pool.Config().MinConns = 2
pool.Config().MaxConnLifetime = 30 * time.Minute
pool.Config().MaxConnIdleTime = 10 * time.Minute
```

For `database/sql`: `db.SetMaxOpenConns`, `SetMaxIdleConns`, `SetConnMaxLifetime` -- keep `ConnMaxLifetime` ≤ 30 minutes so the pool tolerates Cloud SQL proxy restarts.

### Migrations

Use [`golang-migrate`](https://github.com/golang-migrate/migrate) with migration files in `db/migration/`. Run on application startup or as a dedicated K8s Job. See migration safety patterns in [sql.md](sql.md#migrations-flyway).

### Testing

When a test depends on PostgreSQL semantics or validates migrations, use a real PostgreSQL instance, for example `testcontainers-go` with its `postgres` module. Run migrations during setup so a broken migration fails CI rather than a deploy. For other cases, follow [What to Test](#what-to-test).

## Redis (Memorystore)

Entur uses **Google Memorystore for Redis**. Infrastructure via `terraform-google-memorystore` (see [terraform-modules.md](../platform/terraform-modules.md#memorystore-redis)). Credentials (`REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`) injected via Kubernetes secrets.

For use cases, key naming conventions, and best practices, see [java.md](java.md#redis-memorystore). This section covers Go-specific implementation.

### Client Setup

Use `go-redis/redis` (v9+). Create a `NewClient(cfg *Config)` function that configures `redis.Options` with address, password, timeouts (DialTimeout: 1s, ReadTimeout: 2s, WriteTimeout: 2s), and pool settings (PoolSize: 10, MinIdleConns: 2). Verify connectivity with `client.Ping()`.

Configuration uses `REDIS_HOST` (required), `REDIS_PORT` (default 6379), and `REDIS_PASSWORD` (required) environment variables.

### Basic Operations

Key operations: `Set` (with TTL), `Get` (check `redis.Nil` for cache miss), `Del`, `SetNX` (distributed locks/idempotency), `Incr` with `Expire` (rate limiting). Always handle `redis.Nil` separately from other errors -- fall back to database on cache miss or Redis error.

### Cache-Aside Pattern

Implement cache-aside with a struct wrapping both `redis.Client` and a repository. Try cache first (`Get`), fall back to database on miss, then populate cache with TTL (best-effort `Set`). Include an invalidation method using `Del`. Use JSON marshal/unmarshal for serialization.

### Health Check with Redis

Include Redis in readiness only if it's a **private resource owned by this service** (see [observability.md](observability.md#readiness-probe)). Ping both database and Redis in the readiness handler; return `503` with a `reason` field if either is down.

### Testing

When a test depends on Redis semantics, use a real Redis instance, for example `testcontainers-go` with a `redis:7-alpine` container. Use `t.Cleanup` for container termination, and share a setup helper only when several tests need it. For other cases, follow [What to Test](#what-to-test).

## Prometheus Metrics

Register the Prometheus HTTP handler at `GET /metrics` using `promhttp.Handler()` from `github.com/prometheus/client_golang`.

Helm values:

```yaml
common:
  container:
    prometheus:
      enabled: true
      path: /metrics
```

## Logging

Use [entur/go-logging](https://github.com/entur/go-logging) for structured JSON logging on GCP. See [logging.md](logging.md) for general standards.

### Install

```bash
go get github.com/entur/go-logging
```

### Usage

Use global functions (`logging.Info()`, `logging.Error()`) or create instance loggers with `logging.New()` for dependency injection. Chain fields with `.Str()`, `.Err()`, `.Msgf()` etc. Options: `logging.WithLevel()`, `logging.WithNoCaller()`.

### Log Level

Default level from `LOG_LEVEL` env var (defaults to `warning`).

Valid values: `fatal`, `panic`, `error`, `warning`, `info`, `debug`, `trace` (or short: `ftl`, `pnc`, `err`, `wrn`, `inf`, `dbg`, `trc`).

```yaml
common:
  container:
    env:
      - name: LOG_LEVEL
        value: "info"    # info for dev/tst, warning for prd
```

### Errors with Stacktraces

Use `logging.NewStackTraceError()` to create errors with stacktraces, or wrap existing errors with `logging.NewStackTraceError("%w", existingErr)`. Stacktraces are included automatically when logged with `.Err()`.
