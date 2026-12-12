# Bootstrap a New Service

End-to-end playbook for standing up a brand-new application on the Entur platform: GCP projects, container image, Helm release, CI/CD.

## Goal

Get a minimal "hello world" service running in `dev` with the standard golden-path layout, deployed via the common Helm chart and a reusable CI/CD pipeline.

## Prerequisites

- A GitHub repository exists in the `entur` org. Repository name = application name (lowercase kebab-case, max 30 chars).
- Your team has read the [DevOps Handbook](https://entur.atlassian.net/wiki/spaces/ESP/overview) Plan section.
- You know which environments (`dev`, `tst`, `prd`) the application should be deployed to. They drive the GCP projects, Helm env files, Terraform tfvars, and workflows.
- You can list the **App ID** you want (3--10 lowercase alphanumeric chars, unique across Entur). See [self-service.md](../platform/self-service.md#gcp-project-naming) for the identity chain.

## Steps

> **Hard gate:** step 1 is a separate PR that contains only `.entur/`. It must be applied (`entur apply`) and merged before you create any other file. Steps 2--8 are a second PR.

1. **Provision GCP projects via self-service (gate for everything else).** Create `.entur/github-<appid>.yaml` (`GitHubActions`) and `.entur/app-<appid>.yaml` (`GoogleCloudApplication`) on a new branch. Open a PR that contains **only** the `.entur/` files, review the orchestrator's plan, comment `entur apply`, and merge. Confirm `git fetch origin && git ls-tree -d --name-only origin/main .entur` prints `.entur`. Do not create any other file until this is done: Helm, Terraform, Dockerfile, and workflows all depend on resources these manifests provision. Steps 2--8 go on a new branch from the updated `main`, in a separate PR. See [self-service.md](../platform/self-service.md) for manifest fields and the apply flow.

2. **Lay out the repository per the golden path.** Repository name = application name = Docker image name = Kubernetes namespace = Helm release name. See [CONVENTIONS.md](../../CONVENTIONS.md#project-structure) for the full directory layout.

3. **Add a Dockerfile.** Multi-stage build, non-root user, pinned base image, port 8080, `/actuator/health/liveness` and `/actuator/health/readiness` (or equivalent) endpoints. See [docker.md](../reference/docker.md) for examples per language and [java.md](../reference/java.md) / [kotlin.md](../reference/kotlin.md) / [go.md](../reference/go.md) for language specifics.

4. **Add the Helm chart.** `helm/<repo-name>/` with `Chart.yaml` depending on the Entur `common` chart, `values.yaml`, and `env/values-kub-ent-{dev,tst,prd}.yaml`. Set `common.shortname` to your **App ID** (must match `metadata.id` from step 1). See [common-helm.md](../platform/common-helm.md) for required values.

5. **Add Terraform scaffolding.** `terraform/` with `main.tf`, `variables.tf`, `providers.tf`, and `env/{env}.tfvars`, using the Entur modules. The state bucket `ent-gcs-tfa-<appid>` is created by step 1. See [terraform-modules.md](../platform/terraform-modules.md).

6. **Add CI/CD workflows.** Generate the canonical workflow files by loading the [`setup-cicd-workflows`](../../skills/setup-cicd-workflows/SKILL.md) skill. Do not hand-write the workflow inventory in this playbook; the skill owns file names, workflow structure, and language variants. See [gha-workflows.md](../platform/gha-workflows.md) for reusable workflow inputs.

7. **Add `AGENTS.md` and a symlink for Claude.** Tell agents where the Entur standards live so they generate platform-compliant code. See [README.md](../../README.md#quick-start) for the recommended template, then `ln -s AGENTS.md CLAUDE.md`.

8. **Add `CODEOWNERS`, `.github/dependabot.yml`, and a PR template.** See [CONVENTIONS.md](../../CONVENTIONS.md) for the standard contents.

## Verify

- `helm lint helm/<repo-name>/ -f helm/<repo-name>/env/values-kub-ent-dev.yaml` passes locally.
- After merging to `main`, the `cd.yml` workflow deploys a pod to the `dev` namespace.
- `kubectl get pods -n <repo-name>` in `kub-ent-dev` shows the pod `Running` with both probes passing.
- The application appears in `grafana.entur.org` dashboards.

## See also

- Add a database: [add-postgres.md](add-postgres.md)
- Add authorization: [set-up-auth.md](set-up-auth.md)
- Promote to prd: [deploy-to-prd.md](deploy-to-prd.md)
- Local dev loop: [local-dev.md](local-dev.md)
- Pre-built bootstrap skill: [`entur-project-bootstrap`](../../skills/entur-project-bootstrap/SKILL.md)
