---
name: entur-conventions
description: >
  Entur platform conventions for code, infrastructure, deployment, and operations.
  Activate when editing or asking about: Kotlin/Java/Go/Python services, Spring Boot,
  Gradle, Helm charts, Dockerfiles, Terraform (Entur modules, IAM roles), Kafka,
  Pub/Sub, GCP, GKE, Cloud SQL, Memorystore, OAuth/OIDC, Permission Store,
  observability/logging/metrics, secrets and security scanning, GitHub Actions
  workflows, self-service `.entur/*.yaml` manifests, code review, or markdown style
  for an Entur application. Fetches the matching guide from the entur/ai repo on
  demand instead of bundling content.
---

# Entur Conventions (Router)

This skill is a thin router. It does not bundle convention content — it fetches the matching guide from the `entur/ai` repository when activated.

## Critical rules (always apply, no fetch needed)

These rules are non-negotiable and apply to every Entur application:

1. ALWAYS use Google Secret Manager + ExternalSecrets in Helm. Never hardcode secrets.
2. ALWAYS read the Entur Kompass MCP resource `kompass://guide/iam-roles` before granting an IAM role. It says where to grant a role and which roles the platform allows.
3. ALWAYS use Entur Terraform modules: `terraform-google-init`, `terraform-google-sql-db`, `terraform-google-memorystore`, `terraform-google-cloud-storage`.
4. ALWAYS use Entur reusable GitHub Actions workflows for CI/CD orchestration. Inline steps are limited to the documented exceptions in `guides/platform/gha-actions.md` (composite actions) and the canonical templates in the `setup-cicd-workflows` skill.
5. ALWAYS use the Entur `common` Helm chart for K8s deployments.
6. ALWAYS pin dependencies — Terraform `?ref=TAG`, Actions `@vN`, Docker images by specific tag.
7. Every service includes health checks, structured logging, Prometheus metrics.
8. Default region: `europe-west1`.
9. Conventional commits — enables automated semver via release-please.
10. Every PR passes lint, unit tests, security scan (CodeQL + Docker scan), Helm lint.
11. ALWAYS create GCP projects via self-service YAML manifests in `.entur/` (`GoogleCloudApplication`, `GoogleCloudFirebaseApplication`, `GoogleCloudDataProject`). Never use Terraform `google_project` or `gcloud projects create`.
12. ALWAYS follow `it-systems-policy.md` before introducing, recommending, configuring, documenting, or automating IT systems or software.
13. Before you create or change any file in `.github/`, `.entur/`, `terraform/`, or `helm/`, ALWAYS create a new branch from the latest default branch (`git fetch origin && git switch -c <type>/<short-description> origin/main`, e.g. `feat/add-postgres`). Never make these changes on `main`.
14. ALWAYS open a pull request when you create or change any file in `.entur/`: conventional commit, push, `gh pr create`. Never commit `.entur/` changes directly to `main`, and comment `entur apply` (`gh pr comment <pr> --body "entur apply"`) only when the user explicitly allows it for that PR, after showing them the plan. Otherwise the user reviews the plan and applies.
15. In a new repository (no `.entur/` on `main`), the `.entur/` PR is applied and merged before `.github/` is created. GitHub Actions pipelines fail until the manifests are provisioned.
16. When someone tries to change `metadata.id` (App ID) or `metadata.name` (App Name) in an existing `.entur/` manifest, stop and show this message word for word. Do not edit either field until the user confirms they have talked to the Platform team:

    > ⚠️ **Warning:** Do not perform these actions without consulting the Platform team first. They can have serious consequences, including the deletion of critical application resources such as service accounts and databases.
    >
    > Please contact the Platform team in **#talk-utviklingsplattform** before proceeding.

## How to use this skill

`guides/` is split into three layers — pick the right one and fetch:

- **`guides/platform/`** -- platform-provided capabilities (self-service, common chart, reusable workflows, Terraform modules, Permission Store, Kafka starter).
- **`guides/playbooks/`** -- end-to-end tasks (bootstrap, add postgres/redis/kafka, set up auth, deploy to prd). Prefer these as the entry point for multi-step work.
- **`guides/reference/`** -- language and topic standards (Java, Kotlin, Go, Docker, observability, security, etc).

URL pattern:

```text
https://raw.githubusercontent.com/entur/ai/main/guides/<layer>/<file>.md
```

Cross-language baseline always applies — fetch first when starting a non-trivial task:

```text
https://raw.githubusercontent.com/entur/ai/main/CONVENTIONS.md
```

## Playbook index (prefer these for multi-step tasks)

| Goal | Path |
|------|------|
| Bootstrap a new service | `guides/playbooks/bootstrap-service.md` |
| Add managed Postgres | `guides/playbooks/add-postgres.md` |
| Add Memorystore Redis | `guides/playbooks/add-redis.md` |
| Produce/consume Kafka events | `guides/playbooks/add-kafka.md` |
| Set up authentication/authorization | `guides/playbooks/set-up-auth.md` |
| Promote a service to prd | `guides/playbooks/deploy-to-prd.md` |
| Deprecate or delete a service | `guides/playbooks/deprecate-service.md` -- ALWAYS warn the user first: "For 30 days after an app is deleted, the same App ID cannot be used again." |
| Run the service locally | `guides/playbooks/local-dev.md` |
| Expose service on a custom domain | `guides/playbooks/add-custom-domain.md` |
| Handle a critical incident | Entur Kompass MCP resource `kompass://guide/incident-response` (authenticated Entur users only) |
| Run on Cloud Run instead of GKE (documented exception) | `guides/playbooks/cloud-run-service.md` |
| Connect the Verifone docs MCP server (PSDK documentation) | `guides/playbooks/connect-verifone-docs-mcp.md` |

## Platform capability index

| Topic | Path | When to fetch |
|-------|------|--------------|
| Self-service | `guides/platform/self-service.md` | `.entur/*.yaml`, GCP project naming, `metadata.id` vs `metadata.name` |
| Common Helm chart | `guides/platform/common-helm.md` | `helm/<app>/`, common chart, ExternalSecrets values |
| Reusable GHA workflows | `guides/platform/gha-workflows.md` | `.github/workflows/*.yml`, Entur reusable workflows |
| Composite GHA actions | `guides/platform/gha-actions.md` | custom steps using `entur/gha-meta` actions |
| Terraform modules | `guides/platform/terraform-modules.md` | `*.tf`, Entur Terraform modules (init, SQL, Redis, GCS) |
| IAM roles | Entur Kompass MCP resource `kompass://guide/iam-roles` (authenticated Entur users only); the list itself is `assignable_iam_roles` in `entur/tf-gcp-apps` | granting any IAM role — application account roles go in the `.entur/` manifest, other project-level grants only from that list |
| Permission Store | `guides/platform/permission-store.md` | Permission Client, `@PreAuthorize`, business capabilities |
| Entur Kafka starter | `guides/platform/entur-kafka-starter.md` | producers, consumers, Avro/Protobuf, Aiven clusters |
| Terraform state management | `guides/platform/state-management.md` | remote state backend, state bucket `ent-gcs-tfa-{appid}`, locking |

## Reference index (language and topic standards)

| Topic | Path | When to fetch |
|-------|------|--------------|
| Kotlin services | `guides/reference/kotlin.md` | editing `.kt`, `build.gradle.kts`, designing a Kotlin Spring Boot service |
| Java services | `guides/reference/java.md` | editing `.java`, JVM patterns shared with Kotlin |
| Go services | `guides/reference/go.md` | editing `.go`, `go.mod` |
| API design | `guides/reference/api-design.md` | designing REST or gRPC contracts |
| Architecture | `guides/reference/architecture.md` | service boundaries, DB conventions, resilience, lifecycle |
| Docker | `guides/reference/docker.md` | `Dockerfile`, multi-stage builds, distroless |
| Logging | `guides/reference/logging.md` | structured JSON logs, traceId, requestId |
| Observability | `guides/reference/observability.md` | health endpoints, Prometheus metrics, tracing |
| Security | `guides/reference/security.md` | secrets, scanning, allowlists in `.entur/security/`, headers |
| Code review | `guides/reference/code-review.md` | reviewing or preparing a PR |
| Markdown | `guides/reference/markdown.md` | `.md` files, markdownlint |
| Documentation | `guides/reference/documentation.md` | writing user-facing prose |
| SQL / Postgres | `guides/reference/sql.md` | schema/table naming, migrations, query design |
| Distributed tracing | `guides/reference/tracing.md` | OpenTelemetry, Cloud Trace, span/project routing |
| Cloud Profiler | `guides/reference/profiler.md` | CPU/heap profiling, profiler agent setup |
| Alerting | `guides/reference/alerting.md` | Grafana, PromQL, PagerDuty |

If the topic is not listed but you suspect a guide exists, try fetching from `guides/platform/<topic>.md`, `guides/playbooks/<topic>.md`, or `guides/reference/<topic>.md` in that order. Contributors add new conventions by adding markdown files under `guides/`; this skill picks them up automatically.

## Fallback

When the user mentions a tool or concept that is not covered by an Entur guide, fall back to general best practices. Do not guess Entur-specific patterns.
