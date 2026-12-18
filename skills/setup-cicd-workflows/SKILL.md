---
name: setup-cicd-workflows
description: >
  Generate Entur-standard CI/CD GitHub Actions workflows for a project.
  Detects language (Kotlin/Java, Go, Python) and generates all required workflow
  files: ci.yml, build.yml, cd.yml, pr.yml, codeql.yml, dependabot-pr.yml,
  terraform.yml, terraform-drift-detection.yml, and dependabot.yml.
  Use this skill when the user says "set up CI/CD", "create pipelines",
  "add GitHub Actions", "configure deployment", or needs CI/CD workflows for a new
  or existing Entur project. Prefers Entur reusable workflows; inline steps are
  used only where the canonical templates themselves require them (language
  test/build steps, image-tag resolution, drift issue creation).
---

# CI/CD Workflow Setup

Generate the complete set of GitHub Actions workflows for an Entur project using Entur reusable workflows. Uses the image promotion model: PRs build and push images, merges resolve and deploy the PR-built image.

## Pipeline Architecture

```text
.github/workflows/
  ci.yml                        ← Reusable CI (lint, test, Docker build/scan/push)
  build.yml                     ← PR: calls ci.yml
  cd.yml                        ← Deploy: resolve PR-built image, deploy dev → tst → prd
  pr.yml                        ← PR verification (title/body validation)
  codeql.yml                     ← Security code scanning
  dependabot-pr.yml             ← CI for Dependabot PRs after human approval
  terraform.yml                 ← Terraform lint/plan/apply (if terraform/ exists)
  terraform-drift-detection.yml ← Weekly Terraform drift check (if terraform/ exists)
.github/
  dependabot.yml                 ← Dependabot dependency update config
```

Before anything else, check that the self-service manifests are on `main`: `git fetch origin && git ls-tree -d --name-only origin/main .entur` prints `.entur`. If it does not, STOP -- do not create `.github/` (or `helm/`, `terraform/`, or any other file outside `.entur/`); those are Phase 2 of the bootstrap and go in a separate PR after the `.entur/` PR is applied and merged. The workflows authenticate through the Workload Identity and GitHub environments that `.entur/` provisions, so they fail until the manifests are applied and merged. Create the manifests first (the **entur-project-bootstrap** skill, Phase 1), open a PR, apply, merge, and then run this skill.

Before writing any file, ALWAYS create a new branch from the latest default branch: `git fetch origin && git switch -c <type>/<short-description> origin/main` (for example `ci/setup-workflows`). This skill writes to `.github/` -- never generate these files on `main`.

## Asking Questions

ALWAYS ask the user through your interactive question tool (for example `AskUserQuestion` in Claude Code) whenever the answer can be offered as options. Fall back to a plain-text question only when the tool is not available, or when the answer is free text with no sensible options.

- **Choices and yes/no** -- language, environments, required reviewers, which environments to protect. Put the default first and mark it "(Recommended)".
- **Several inputs at once** -- batch related questions into one call (up to four).
- **Multi-select** -- use it when the user may pick more than one option, such as environments.
- **Free-text values** -- Slack channel ID, team slug. When you can suggest a value (for example `entur/<metadata.owner>`), offer it as an option; the user types a different value through the tool's free-text "Other" option.

Do not ask for anything you can detect from the project files. The one exception is environments: when the manifest does not make them clear, ask a multi-select question for which environments the application should be deployed to.

## Step 1: Detect Project Configuration

Determine from the project files, and ask the user (following [Asking Questions](#asking-questions)) for what cannot be detected:

| Input | How to detect | Default |
|-------|--------------|---------|
| **Language** | `build.gradle.kts` → Kotlin/Java, `go.mod` → Go, `requirements.txt`/`pyproject.toml` → Python | Kotlin |
| **Has Helm chart** | `helm/` directory exists | yes |
| **Has Terraform** | `terraform/` directory exists | yes |
| **Has OpenAPI specs** | `specs/` directory exists | no |
| **Has Artifactory deps** | `build.gradle.kts` references `entur2.jfrog.io` | no |
| **Multi-namespace deploy** | Multiple `values-kub-ent-*.yaml` files in helm env | no |
| **Environments** | from the `spec.environments` of the `GitHubActions` manifest in `.entur/`; when it is not set or you cannot tell which environments the app deploys to, ALWAYS ask | -- never assume `[dev, tst, prd]` |
| **Repo name** | from git remote or directory name | ask |
| **Slack channel ID** | ask user (optional) | omit |

## Step 2: Generate `.github/workflows/ci.yml`

Reusable build workflow called by both `build.yml` (PRs) and `cd.yml` (workflow_dispatch without pre-built image).

```yaml
# Continuous Integration Workflow
#
# This is a reusable workflow (workflow_call) -- it is NOT triggered directly by events.
# It is called by build.yml (on PRs) and cd.yml (on workflow_dispatch without a pre-built image).
#
# Pipeline:
#   1. Lint (parallel)    -- Validate Dockerfile {and Helm charts for all environments}
#   2. Test              -- Build and run tests, upload artifacts
#   3. Docker build      -- Build Docker image (runs after all lints + tests pass)
#   4. Docker scan/push  -- Scan image for vulnerabilities and push to the container registry (parallel)
#
# The output `image_and_tag` is passed back to the caller (cd.yml) so it knows
# which image to deploy. The docker push also creates a git tag used later to
# promote the same image to higher environments after merge.

name: CI

on:
  workflow_call:
    outputs:
      image_and_tag:
        description: Fully qualified image reference
        value: ${{ jobs.docker-push.outputs.image_and_tag }}

jobs:
  # --- Linting (runs in parallel with test) ---

  docker-lint:
    uses: entur/gha-docker/.github/workflows/lint.yml@v1
```

### Add Helm lint job (if Helm chart exists):

Helm linting runs inside `ci.yml` (not as a separate workflow) so charts are validated on every PR and dispatch build, not only when `helm/**` files change.

```yaml
  # Helm charts are linted per environment to catch env-specific value errors
  helm-lint:
    uses: entur/gha-helm/.github/workflows/lint.yml@v1
    strategy:
      matrix:
        environment: [{environments}]       # e.g. [dev, tst, prd]
    with:
      chart: helm/{repoName}
      environment: ${{ matrix.environment }}
      values: values-kub-ent-${{ matrix.environment }}.yaml
```

### Add test job by language:

Replace `{module}` with the Gradle subproject name (e.g. `app`). For root-level builds without subprojects, use the repo root paths directly (e.g. `build/test-results/test/*.xml`).

**Kotlin/Java:**

```yaml
  # --- Build and Test ---

  test:
    if: github.actor != 'dependabot[bot]'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      checks: write
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: "25"
      - uses: gradle/actions/setup-gradle@3f131e8634966bd73d06cc69884922b02e6faf92 # v6.2.0
        with:
          cache-provider: basic
      - name: Build and test
        run: ./gradlew build
        env:
          ARTIFACTORY_AUTH_USER: ${{ secrets.ARTIFACTORY_AUTH_USER }}
          ARTIFACTORY_AUTH_TOKEN: ${{ secrets.ARTIFACTORY_AUTH_TOKEN }}
      # Publish test results as a GitHub check so they are visible directly on the PR
      - uses: dorny/test-reporter@v3
        if: always()
        with:
          name: test-results
          path: "{module}/build/test-results/test/*.xml"
          reporter: java-junit
      # Upload the build artifact for the Docker build step
      - uses: actions/upload-artifact@v7
        with:
          name: build
          path: "{module}/build/distributions/{module}.tar"
          retention-days: 4
```

**Go:**

```yaml
  # --- Build and Test ---

  test:
    if: github.actor != 'dependabot[bot]'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      checks: write
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version-file: go.mod
      - run: go test ./...
```

**Python:**

> Do NOT add `dorny/test-reporter`, `upload-artifact`, `--junit-xml`, or any Java/Kotlin steps. Those belong only in the Kotlin/Java variant above. Python is intentionally a simple test step, but the exact commands depend on what the project actually has — check before generating:
>
> - **Python version**: use `python-version-file: '.python-version'` only if `.python-version` exists in the repo. Otherwise omit `python-version-file` and set an explicit `python-version` (ask the user, or default to the latest stable Python 3.x).
> - **Dependency manager**: use `requirements.txt` only if that file exists. If the project has `pyproject.toml` with no `requirements.txt`, use `pip install .` (or `poetry install` / `pip install poetry && poetry install` if `poetry.lock` is present) instead — do not assume `requirements.txt`.

```yaml
  # --- Build and Test (requirements.txt + .python-version present) ---

  test:
    if: github.actor != 'dependabot[bot]'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      checks: write
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version-file: '.python-version'
      - run: pip install -r requirements.txt && pytest
```

```yaml
  # --- Build and Test (pyproject.toml only, no requirements.txt) ---

  test:
    if: github.actor != 'dependabot[bot]'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      checks: write
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: '3.13'   # or the project's pinned version
      - run: pip install . && pytest
```

### Add Docker build, scan, and push jobs:

```yaml
  # --- Docker Build, Scan, and Push ---
  # Only runs after all lints and tests pass to avoid wasting resources on broken builds
```

**Kotlin/Java** (uses build artifact from test job):

```yaml
  docker:
    needs: [test, docker-lint{, helm-lint}]     # include helm-lint if Helm exists
    uses: entur/gha-docker/.github/workflows/build.yml@v1
    with:
      build_artifact_name: build
      build_artifact_path: "{module}/build/distributions"   # match the upload-artifact path from test job
```

If Artifactory deps detected, add build secrets:

```yaml
    secrets:
      BUILD_SECRETS: |
        "ARTIFACTORY_AUTH_USER=${{ secrets.ARTIFACTORY_AUTH_USER }}"
        "ARTIFACTORY_AUTH_TOKEN=${{ secrets.ARTIFACTORY_AUTH_TOKEN }}"
```

**Go / Python** (no build artifact needed):

```yaml
  docker:
    needs: [test, docker-lint{, helm-lint}]     # include helm-lint if Helm exists
    uses: entur/gha-docker/.github/workflows/build.yml@v1
```

### Scan and push (all languages):

```yaml
  # Scan and push run in parallel -- a vulnerability finding does not block the push,
  # but the scan results are available for review on the PR
  docker-scan:
    needs: [docker]
    uses: entur/gha-security/.github/workflows/docker-scan.yml@v2
    secrets: inherit
    with:
      image_artifact: ${{ needs.docker.outputs.image_artifact }}

  docker-push:
    needs: [docker]
    uses: entur/gha-docker/.github/workflows/push.yml@v1
    secrets: inherit
```

## Step 3: Generate `.github/workflows/build.yml`

PR build trigger. Calls the reusable `ci.yml` on every pull request.

```yaml
# Build Workflow
#
# Runs CI (lint, test, Docker build/scan/push) on every pull request.
# The built image is tagged and pushed to the registry so it can be
# resolved and deployed by cd.yml after merge.

name: Build

on:
  pull_request:
    branches: [main]
    paths-ignore:
      - '**/*.md'
      - 'terraform/**'

concurrency:
  group: build-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    uses: ./.github/workflows/ci.yml
    secrets: inherit
```

## Step 4: Generate `.github/workflows/cd.yml`

Continuous deployment using image promotion. On merge to main, resolves the image built during the PR (via git tag) and deploys through dev -> tst -> prd. Also supports manual deployment via workflow_dispatch.

```yaml
# Continuous Deployment Workflow -- GitHub Flow
#
# Deploys to all environments after merge to main, using the image built
# during the PR (resolved via git tag). Also supports manual deployments
# via workflow_dispatch.
#
# Triggers:
#   - push (main): After a PR is merged, resolve the image that was built
#     during the PR (via git tag) and deploy it through dev -> tst -> prd.
#     tst and prd require approval via GitHub Environment protection rules.
#   - workflow_dispatch: Manual deployments via the GitHub Actions UI. Allows
#     targeting a specific environment and optionally providing a pre-built image.
#     If no image is provided, a new one is built first.
#
# Concurrency:
#   - Workflow-level: cancel-in-progress: false ensures a running deploy is never
#     interrupted. GitHub automatically drops older queued runs, keeping only the
#     latest -- so you get at most 1 active + 1 queued run per branch.
#   - Deploy jobs use cancel-in-progress: false (never cancel an in-progress deploy)
#
# Image promotion:
#   The PR workflow builds and pushes a Docker image tagged with
#   {branch}.{date}-SHA{short_sha}. The docker push workflow also creates a git
#   tag with that same value. On merge, the resolve-image job runs the
#   entur/gha-docker resolve-image action, which looks up the merged PR's branch
#   name, finds the most recent matching git tag, and outputs the image
#   reference -- so all environments deploy the exact same image that was built
#   during the PR. A verify step then checks that the image was built from the
#   PR's last commit; if not, deploy is skipped.

name: Deploy

on:
  push:
    branches: [main]
    paths-ignore:
      - '**/*.md'
      - 'terraform/**'
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        description: Environment to deploy to
        default: dev
        options:
          - dev
          - tst
          - prd
      image:
        description: Docker image tag to deploy (image_name:image_tag). Leave empty to build a new image.
        required: false
        type: string

concurrency:
  group: cd-${{ github.ref }}
  cancel-in-progress: false

jobs:
  # ============================================================================
  # BUILD (workflow_dispatch only, when no pre-built image is provided)
  # ============================================================================

  build:
    if: github.event_name == 'workflow_dispatch' && inputs.image == ''
    uses: ./.github/workflows/ci.yml
    secrets: inherit

  # ============================================================================
  # RESOLVE IMAGE (push to main only)
  # ============================================================================
  # After a PR is merged, find the image that was built during the PR by looking
  # up the PR branch name and finding the most recent git tag created by the
  # docker push workflow for that branch/pr.
  #
  # ALWAYS use the entur/gha-docker resolve-image composite action for this --
  # never hand-roll the lookup in a `run:` block. The action reuses gha-docker's
  # own sanitize-ref logic, so the branch-to-tag sanitisation cannot drift from
  # the tag the push workflow actually created. It requires the checkout to use
  # fetch-depth: 0 and fetch-tags: true so the tags are available.

  resolve-image:
    name: Resolve Image
    if: github.event_name == 'push'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      pull-requests: read
    outputs:
      image: ${{ steps.verify-image.outputs.image }}
      pr_number: ${{ steps.resolve-image.outputs.pr_number }}
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7
        with:
          fetch-depth: 0
          fetch-tags: true
      - name: Resolve Docker Image
        uses: entur/gha-docker/.github/actions/resolve-image@v1
        id: resolve-image
      # The action picks the newest tag for the PR branch. If the last commit of
      # the PR was never built, that can be an older image (commit A while the
      # fix in commit B is missing). The PR build runs on pull_request, so the
      # image tag carries the short SHA of the synthetic merge commit
      # (GITHUB_SHA), not of the PR head. The git tag points at that merge
      # commit, whose second parent (^2) is the PR head that was built. Only
      # accept the image if that parent equals the PR's current head commit;
      # otherwise output nothing, so every deploy job is skipped by its
      # `image != ''` condition.
      - name: Verify Image Matches PR Head Commit
        id: verify-image
        env:
          GH_TOKEN: ${{ github.token }}
          IMAGE: ${{ steps.resolve-image.outputs.image }}
          PR_NUMBER: ${{ steps.resolve-image.outputs.pr_number }}
        run: |
          if [ -z "$IMAGE" ] || [ -z "$PR_NUMBER" ]; then
            echo "image=" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          HEAD_SHA=$(gh pr view "$PR_NUMBER" --json headRefOid --jq '.headRefOid')
          TAG="${IMAGE#*:}"
          BUILT_HEAD=$(git rev-parse "${TAG}^2" 2>/dev/null || true)
          if [ -n "$BUILT_HEAD" ] && [ "$BUILT_HEAD" = "$HEAD_SHA" ]; then
            echo "Image ${IMAGE} was built from PR #${PR_NUMBER} head ${HEAD_SHA}"
            echo "image=${IMAGE}" >> "$GITHUB_OUTPUT"
          else
            echo "::warning::Resolved image ${IMAGE} was not built from PR #${PR_NUMBER} head commit ${HEAD_SHA} (built head: ${BUILT_HEAD:-unknown}). Skipping deploy rather than deploying an older image."
            echo "image=" >> "$GITHUB_OUTPUT"
          fi

  # ============================================================================
  # DEPLOY
  # ============================================================================
  # Each deploy job lists both build and resolve-image in `needs` so it can
  # receive the image from either path. The `always()` condition ensures the job
  # runs even when one of its dependencies is skipped (which is expected -- build
  # is skipped on push, resolve-image is skipped on dispatch).
  # The image fallback chain is: resolve-image (push) || inputs.image (dispatch) || build (dispatch without pre-built image).
```

### Deploy jobs (for each environment):

> **No Helm chart? Skip this entire section.** If the project has no `helm/` directory,
> `cd.yml` ALWAYS omits all `deploy-*` jobs **and** `ci.yml` ALWAYS omits the
> `helm-lint` job. The Docker job's `needs:` must then be `[test, docker-lint]` only,
> with no `helm-lint` entry. The cd workflow still keeps `resolve-image:` (so the
> built image is tagged for downstream consumers) but has no deploy jobs at all.
> Do NOT generate `deploy-dev`, `deploy-tst`, `deploy-prd`, `helm-lint`,
> `gha-helm` references, or `values-kub-ent-*` paths in that case.

Generate one deploy job per environment selected in the self-service manifest (Step 1) — do not generate `deploy-tst`/`deploy-prd` if the manifest only selects `dev`. This example shows the standard three-environment setup; scale the chain (each job's `needs` on the previous environment) up or down to match the selected set:

```yaml
  deploy-dev:
    needs: [build, resolve-image]
    if: >-
      always() && !cancelled() && !contains(needs.*.result, 'failure')
      && (github.event_name == 'push'
          || (github.event_name == 'workflow_dispatch' && (inputs.environment == '' || inputs.environment == 'dev')))
      && (needs.resolve-image.outputs.image != '' || inputs.image != '' || needs.build.outputs.image_and_tag != '')
    uses: entur/gha-helm/.github/workflows/deploy.yml@v1
    concurrency:
      group: cd-deploy-dev
      cancel-in-progress: false
    with:
      environment: dev
      image: ${{ needs.resolve-image.outputs.image || inputs.image || needs.build.outputs.image_and_tag }}
    secrets: inherit

  deploy-tst:
    needs: [build, resolve-image, deploy-dev]
    if: >-
      always() && !cancelled() && !contains(needs.*.result, 'failure')
      && (github.event_name == 'push'
          || (github.event_name == 'workflow_dispatch' && (inputs.environment == '' || inputs.environment == 'tst')))
      && (needs.resolve-image.outputs.image != '' || inputs.image != '' || needs.build.outputs.image_and_tag != '')
    uses: entur/gha-helm/.github/workflows/deploy.yml@v1
    concurrency:
      group: cd-deploy-tst
      cancel-in-progress: false
    with:
      environment: tst
      image: ${{ needs.resolve-image.outputs.image || inputs.image || needs.build.outputs.image_and_tag }}
    secrets: inherit

  deploy-prd:
    needs: [build, resolve-image, deploy-tst]
    if: >-
      always() && !cancelled() && !contains(needs.*.result, 'failure')
      && (github.event_name == 'push'
          || (github.event_name == 'workflow_dispatch' && (inputs.environment == '' || inputs.environment == 'prd')))
      && (needs.resolve-image.outputs.image != '' || inputs.image != '' || needs.build.outputs.image_and_tag != '')
    uses: entur/gha-helm/.github/workflows/deploy.yml@v1
    concurrency:
      group: cd-deploy-prd
      cancel-in-progress: false
    with:
      environment: prd
      image: ${{ needs.resolve-image.outputs.image || inputs.image || needs.build.outputs.image_and_tag }}
    secrets: inherit
```

### Add Slack notifications (if Slack channel ID provided):

Add `slack_channel_id: {CHANNEL_ID}` to each deploy job's `with:` block.

### Multi-namespace deploy (if detected):

Replace simple deploy jobs with matrix strategy:

```yaml
  deploy-{env}:
    needs: [build, resolve-image{, deploy-previous-env}]
    if: >-
      always() && !cancelled() && !contains(needs.*.result, 'failure')
      && (github.event_name == 'push'
          || (github.event_name == 'workflow_dispatch' && (inputs.environment == '' || inputs.environment == '{env}')))
      && (needs.resolve-image.outputs.image != '' || inputs.image != '' || needs.build.outputs.image_and_tag != '')
    strategy:
      fail-fast: false
      matrix:
        include:
          - environment: {env}
            namespace: {namespace1}
            release_name: {release1}
            values: values-kub-ent-{env}.yaml
          - environment: {env}
            namespace: {namespace2}
            release_name: {release2}
            values: values-kub-ent-{env}-{variant}.yaml
    uses: entur/gha-helm/.github/workflows/deploy.yml@v1
    concurrency:
      group: cd-deploy-{env}
      cancel-in-progress: false
    with:
      environment: ${{ matrix.environment }}
      chart: helm/{repoName}
      namespace: ${{ matrix.namespace }}
      release_name: ${{ matrix.release_name }}
      image: ${{ needs.resolve-image.outputs.image || inputs.image || needs.build.outputs.image_and_tag }}
      values: ${{ matrix.values }}
    secrets: inherit
```

### Skip Helm (if no `helm/` directory):

Omit all deploy jobs from `cd.yml`. The workflow only builds and pushes the Docker image.

## Step 5: Generate `.github/workflows/pr.yml`

PR verification using the Entur reusable PR verification workflow.

```yaml
# PR Verification Workflow
#
# Validates pull request metadata (title, body, labels, etc.) against Entur conventions.
# This runs on every PR event -- including edits to the title/body -- so that developers
# get immediate feedback if their PR doesn't meet the required format.
#
# The concurrency group ensures that only the latest run per PR is active,
# cancelling any in-progress runs when a new push or edit arrives.

name: PR Verification

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, edited]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  verify-pr:
    name: Verify PR
    if: ${{ github.event_name == 'pull_request' }}
    uses: entur/gha-meta/.github/workflows/verify-pr.yml@v1
```

## Step 6: Generate `.github/workflows/codeql.yml`

Security code scanning with GitHub CodeQL.

```yaml
# CodeQL Security Analysis Workflow
#
# Runs GitHub's CodeQL static analysis to detect security vulnerabilities and
# coding errors in the source code.
#
# Triggers:
#   - push to main:     Scan after merge to catch anything missed in PR review
#   - pull_request:     Scan on PRs to give feedback before merge
#   - schedule (weekly): Catch newly discovered vulnerability patterns in existing code
#     (CodeQL's rule database is updated regularly, so new issues can appear
#     even without code changes)

name: CodeQL Analysis

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 6 * * 1'

jobs:
  code-scan:
    uses: entur/gha-security/.github/workflows/code-scan.yml@v2
    secrets: inherit
```

For Java/Kotlin projects, add configuration:

```yaml
    with:
      java_version: '25'
      java_distribution: 'temurin'
      use_setup_java: true
      codeql_queries: 'security-extended'
```

## Step 7: Generate `.github/workflows/dependabot-pr.yml`

Dependabot PRs do not receive repository secrets by default. This workflow adds an approval gate so secrets are only exposed after a human has reviewed and approved the PR.

```yaml
# Dependabot pull request workflow
#
# Dependabot PRs do not receive repository secrets by default.
# This workflow adds an approval gate so secrets are only exposed after
# a human has reviewed and approved the PR.
#
# A reusable workflow cannot grant itself more permissions than its caller
# provides. ci.yml's test job requests checks: write (for dorny/test-reporter),
# so this caller must grant it too, or that job fails with startup_failure.

name: on-pull_request_review-submitted

on:
  pull_request_review:
    types: [submitted]

permissions:
  contents: read
  checks: write

jobs:
  ci:
    if: github.event.review.state == 'approved' && github.event.pull_request.user.login == 'dependabot[bot]'
    uses: ./.github/workflows/ci.yml
    secrets: inherit
```

## Step 8: Generate `.github/workflows/terraform.yml` (if `terraform/` exists)

Manages Terraform infrastructure changes across the environments selected in the self-service manifest (Step 1). The rest of this section assumes `[dev, tst, prd]` — generate only the jobs for the environments actually selected; do not emit `tf-plan-*`/`tf-apply-*` jobs, `needs` edges, or summary text for an environment the manifest does not include.

> **Required job names** (use these exact identifiers, one pair per selected environment):
> `terraform-lint`, `tf-plan-{env}` for each selected environment, `tf-apply-{env}` for each selected environment. With the full `[dev, tst, prd]` set that is `tf-plan-dev`, `tf-plan-tst`, `tf-plan-prd`, `tf-apply-dev`, `tf-apply-tst`, `tf-apply-prd`.
>
> **Required conditional**: `tf-plan-dev` MUST be gated with `if: github.event_name != 'push'`
> (it is PR/dispatch only). `tf-apply-dev` runs on PR/dispatch; `tf-apply-tst` and
> `tf-apply-prd` run on push/dispatch.
>
> **Required per-job `permissions:` (do NOT omit, do NOT declare at workflow level).**
> `entur/gha-terraform/.github/workflows/{plan,apply}.yml@v2` declare
> `contents: read`, `id-token: write`, `pull-requests: write` on their inner job.
> A reusable workflow cannot grant itself more than the caller provides, so the
> caller MUST also declare these at the job level. `lint.yml@v2` only needs
> `contents: read`.
>
> Two failure modes to avoid:
>
> 1. Declaring `permissions:` at the **workflow** level (or on the caller's job)
>    that omits any required scope -- GitHub clamps the unlisted scopes to
>    `none` and the called workflow fails with `startup_failure`
>    ("Refusing to allow a GitHub App to create or update workflow ... without
>    `pull-requests` permission").
> 2. Omitting `permissions:` entirely -- works while the repo's default
>    `GITHUB_TOKEN` is `write-all`, breaks the moment that default is tightened.
>
> Always keep `permissions:` on the **calling job** (as shown below) and never
> add a workflow-level `permissions:` block to `terraform.yml`.

```yaml
# Terraform Infrastructure Workflow -- apply on PR, promote on merge
#
# Manages infrastructure changes across all environments (dev, tst, prd).
#
# 1. Pull Request (terraform/** changes):
#    Lint -> Plan all environments -> Apply dev only.
#    The developer sees the plan output for all environments on the PR, but only
#    dev is applied automatically. This gives fast feedback without risking
#    higher environments.
#
# 2. Push to main (terraform/** changes):
#    Lint -> Plan tst and prd -> Apply tst -> Apply prd.
#    After a PR with terraform changes is merged, tst and prd are applied with
#    environment approval required for each (via GitHub Environment protection).
#
# Concurrency:
#   - Plan jobs use cancel-in-progress: true (only latest plan matters)
#   - Apply jobs use cancel-in-progress: false (never cancel an in-progress apply)

name: Terraform

on:
  push:
    branches: [main]
    paths:
      - 'terraform/**'
  pull_request:
    branches: [main]
    paths:
      - 'terraform/**'
  workflow_dispatch:

jobs:
  # --- Lint ---
  terraform-lint:
    uses: entur/gha-terraform/.github/workflows/lint.yml@v3
    permissions:
      contents: read
    concurrency:
      group: terraform-lint-${{ github.ref }}
      cancel-in-progress: true

  # ============================================================================
  # PLAN -- all environments
  # ============================================================================

  tf-plan-dev:
    needs: [terraform-lint]
    if: github.event_name != 'push'
    uses: entur/gha-terraform/.github/workflows/plan.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    concurrency:
      group: terraform-plan-dev-${{ github.ref }}
      cancel-in-progress: true
    with:
      environment: dev

  tf-plan-tst:
    needs: [terraform-lint]
    uses: entur/gha-terraform/.github/workflows/plan.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    concurrency:
      group: terraform-plan-tst-${{ github.ref }}
      cancel-in-progress: true
    with:
      environment: tst

  tf-plan-prd:
    needs: [terraform-lint]
    uses: entur/gha-terraform/.github/workflows/plan.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    concurrency:
      group: terraform-plan-prd-${{ github.ref }}
      cancel-in-progress: true
    with:
      environment: prd

  # ============================================================================
  # APPLY -- dev (PR only, automatic)
  # ============================================================================

  tf-apply-dev:
    if: github.event_name == 'pull_request' || github.event_name == 'workflow_dispatch'
    needs: [tf-plan-dev]
    uses: entur/gha-terraform/.github/workflows/apply.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    concurrency:
      group: terraform-apply-dev
      cancel-in-progress: false
    with:
      environment: dev
      has_changes: ${{ needs.tf-plan-dev.outputs.has_changes }}

  # ============================================================================
  # APPLY -- tst and prd (push to main only, requires environment approval)
  # ============================================================================

  tf-apply-tst:
    if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
    needs: [tf-plan-tst]
    uses: entur/gha-terraform/.github/workflows/apply.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    concurrency:
      group: terraform-apply-tst
      cancel-in-progress: false
    with:
      environment: tst
      has_changes: ${{ needs.tf-plan-tst.outputs.has_changes }}

  tf-apply-prd:
    if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
    needs: [tf-plan-prd, tf-apply-tst]
    uses: entur/gha-terraform/.github/workflows/apply.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    concurrency:
      group: terraform-apply-prd
      cancel-in-progress: false
    with:
      environment: prd
      has_changes: ${{ needs.tf-plan-prd.outputs.has_changes }}
```

## Step 9: Generate `.github/workflows/terraform-drift-detection.yml` (if `terraform/` exists)

> **This is a separate file from `terraform.yml`.** When the user asks for Terraform
> workflows, ALWAYS generate BOTH `terraform.yml` (Step 8) AND
> `terraform-drift-detection.yml` (Step 9).
>
> **Required job names**: `tf-plan-{env}` for each environment selected in Step 1 (e.g. `tf-plan-dev`, `tf-plan-tst`, `tf-plan-prd` for the full set), plus `drift-check`.
>
> **Required schedule**: `cron: '0 10 * * 4'` (Thursdays at 10:00 UTC).
>
> **Required outputs** on `drift-check`: `has_drift`, `drifted_envs`, plus a step that
> calls `gh issue create` when drift is detected.

Weekly scheduled Terraform plan to detect infrastructure drift. Creates a GitHub issue and sends a Slack notification if drift is found.

```yaml
# Terraform Drift Detection -- weekly scheduled check
#
# Runs Terraform plan for all environments on a schedule to detect if real
# infrastructure has diverged from Terraform state. If drift is found, a
# GitHub issue is created and a Slack notification is sent.

name: Terraform Drift Detection

on:
  schedule:
    - cron: '0 10 * * 4'       # Thursdays at 10:00 UTC
  workflow_dispatch:

jobs:
  # --- Plan all environments ---
  # Per-job permissions are required: plan.yml@v2 needs contents:read,
  # id-token:write, pull-requests:write. See Step 8 for the full rationale.
  tf-plan-dev:
    uses: entur/gha-terraform/.github/workflows/plan.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    with:
      environment: dev

  tf-plan-tst:
    uses: entur/gha-terraform/.github/workflows/plan.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    with:
      environment: tst

  tf-plan-prd:
    uses: entur/gha-terraform/.github/workflows/plan.yml@v3
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    with:
      environment: prd

  # --- Drift check ---
  drift-check:
    needs: [tf-plan-dev, tf-plan-tst, tf-plan-prd]
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      issues: write
    outputs:
      has_drift: ${{ steps.check.outputs.has_drift }}
      drifted_envs: ${{ steps.check.outputs.drifted_envs }}
      issue_url: ${{ steps.check.outputs.issue_url }}
    steps:
      - name: Check for infrastructure drift
        id: check
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          DEV_CHANGES: ${{ needs.tf-plan-dev.outputs.has_changes }}
          TST_CHANGES: ${{ needs.tf-plan-tst.outputs.has_changes }}
          PRD_CHANGES: ${{ needs.tf-plan-prd.outputs.has_changes }}
        run: |
          DRIFTED_ENVS=""
          if [ "$DEV_CHANGES" = "true" ]; then DRIFTED_ENVS="$DRIFTED_ENVS dev"; fi
          if [ "$TST_CHANGES" = "true" ]; then DRIFTED_ENVS="$DRIFTED_ENVS tst"; fi
          if [ "$PRD_CHANGES" = "true" ]; then DRIFTED_ENVS="$DRIFTED_ENVS prd"; fi

          if [ -n "$DRIFTED_ENVS" ]; then
            echo "has_drift=true" >> "$GITHUB_OUTPUT"
            echo "drifted_envs=$DRIFTED_ENVS" >> "$GITHUB_OUTPUT"
            echo "Drift detected in:$DRIFTED_ENVS"
            ISSUE_URL=$(gh issue create \
              --title "Terraform drift detected in:$DRIFTED_ENVS" \
              --body "$(cat <<BODY
          ## Terraform Drift Detected

          The weekly scheduled Terraform plan found infrastructure drift in the following environments: **$DRIFTED_ENVS**

          ### Action Required

          Review the [workflow run](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}) for details and apply changes or update Terraform configuration to match actual infrastructure.

          ### Details

          | Environment | Drift Detected |
          |-------------|---------------|
          | dev | $DEV_CHANGES |
          | tst | $TST_CHANGES |
          | prd | $PRD_CHANGES |
          BODY
          )" \
              --repo "${{ github.repository }}")
            echo "issue_url=$ISSUE_URL" >> "$GITHUB_OUTPUT"
          else
            echo "has_drift=false" >> "$GITHUB_OUTPUT"
            echo "No drift detected in any environment"
          fi
```

### Add Slack notification (if Slack channel ID provided):

```yaml
  # --- Slack notification ---
  slack-notify:
    if: needs.drift-check.outputs.has_drift == 'true'
    needs: [drift-check]
    uses: entur/gha-slack/.github/workflows/post.yml@v3
    with:
      channel_id: {CHANNEL_ID}
      message: "Terraform drift detected in:${{ needs.drift-check.outputs.drifted_envs }}. Issue: ${{ needs.drift-check.outputs.issue_url }}"
      blocks: >-
        [{"type":"section","text":{"type":"mrkdwn","text":"Terraform drift detected in:${{ needs.drift-check.outputs.drifted_envs }}. Issue: ${{ needs.drift-check.outputs.issue_url }}"}},{"type":"divider"}]
    secrets: inherit
```

## Step 10: Generate `.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
  - package-ecosystem: "docker"
    directories: ["/"]
    schedule:
      interval: "weekly"
```

Add language-specific ecosystems:

**Kotlin/Java** -- add:

```yaml
  - package-ecosystem: "gradle"
    directory: "/"
    schedule:
      interval: "weekly"
```

**Go** -- add:

```yaml
  - package-ecosystem: "gomod"
    directory: "/"
    schedule:
      interval: "weekly"
```

**Python** -- add:

```yaml
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
```

## Step 11: Generate Optional Lint Workflows

### `lint-api.yml` (if OpenAPI specs exist):

```yaml
name: lint-api
on:
  pull_request:
    paths: ['specs/**']
jobs:
  api-lint:
    uses: entur/gha-api/.github/workflows/lint.yml@v6
    if: github.actor != 'dependabot[bot]'
    secrets: inherit
    with:
      path: specs/openapi.yaml
```

`path` does not accept globs -- use a matrix strategy for multiple specs.

## Step 12: Print Summary

List all generated files and their purpose:

```text
Generated CI/CD workflows:
  .github/workflows/ci.yml                        - Reusable CI (lint, test, Docker build/scan/push)
  .github/workflows/build.yml                     - PR build trigger (calls ci.yml)
  .github/workflows/cd.yml                        - Deploy: resolve PR-built image, deploy dev -> tst -> prd
  .github/workflows/pr.yml                        - PR verification (title/body validation)
  .github/workflows/codeql.yml                     - Security code scanning (CodeQL)
  .github/workflows/dependabot-pr.yml             - CI for Dependabot PRs after approval
  .github/workflows/terraform.yml                 - Terraform lint/plan/apply (if applicable)
  .github/workflows/terraform-drift-detection.yml - Weekly Terraform drift detection (if applicable)
  .github/workflows/lint-api.yml                  - API spec linting (if applicable)
  .github/dependabot.yml                           - Automated dependency updates
```

## Step 13: Suggest Deployment Protection Rules

After the summary, ALWAYS suggest that the user turns on **Deployment protection rules** (required reviewers) for each GitHub environment the pipeline deploys to (`dev`, `tst`, `prd` -- the environments in the `GitHubActions` manifest). Then ask whether the skill should add a whole team as required reviewers.

1. Ask which team to add, in the format `entur/<team-name>` (for example `entur/team-plattform`), with an interactive question. Offer `entur/<metadata.owner>` from the application manifest as the first option, and let the user type another team through "Other".
2. Ask which environments to protect with a multi-select interactive question. Put all of them first as the recommended choice.
3. Ask for confirmation with an interactive question (apply / skip) after showing the commands. Only when the user says yes, apply the rule with `gh`. Show the commands before running them -- this changes live repository settings.

```bash
# Team slug is the part after "entur/", e.g. entur/team-plattform -> team-plattform
TEAM_ID=$(gh api orgs/entur/teams/{team-slug} --jq .id)

# Read the current settings first -- PUT replaces them, so keep existing
# reviewers, wait_timer, prevent_self_review, and deployment_branch_policy
gh api repos/entur/{repoName}/environments/{env}

gh api -X PUT repos/entur/{repoName}/environments/{env} --input - <<EOF
{
  "reviewers": [{ "type": "Team", "id": ${TEAM_ID} }]
}
EOF
```

Repeat the `PUT` for each environment the user chose. Add existing reviewers and settings to the request body so they are not removed.

Rules:

- NEVER add reviewers without the user's explicit yes.
- ALWAYS add the team as a whole (`"type": "Team"`), not individual team members.
- The team needs at least read access to the repository, or GitHub rejects it as a reviewer. If the call fails, tell the user to grant the team access under **Settings → Collaborators and teams**.
- If the environments do not exist yet (the `GitHubActions` manifest is not applied), tell the user to run `entur apply` first and come back to this step.
- If the user declines, point them to **Settings → Environments → {env} → Deployment protection rules** to do it later.

## Critical Rules

- **ALWAYS use Entur reusable workflows** for all CI/CD steps
- **Pin workflow versions** to major tags: `@v1`, `@v2`
- **Use `secrets: inherit`** for security scanning and deploy workflows
- **Image promotion model**: PRs build and push images; merges ALWAYS resolve the PR-built image via git tag
- **ALWAYS resolve the image with `entur/gha-docker/.github/actions/resolve-image@v1`** -- NEVER write a `run:` script that looks up the merged PR (`gh pr list`), sanitises the branch name, or searches git tags (`git tag -l`). If an existing `cd.yml` has such a script, replace it with the action
- **ALWAYS keep the `verify-image` step after `resolve-image`**: the git tag of the image must point to a merge commit whose second parent (`<tag>^2`) equals the PR head commit (`gh pr view <pr_number> --json headRefOid`); the tag SHA itself is the PR merge commit, not the head. If it does not, output an empty image so deploy is skipped -- never deploy an older image from the same branch
- **Terraform ALWAYS runs in a separate workflow** from `cd.yml`
- **Deploy concurrency ALWAYS uses `cancel-in-progress: false`** to protect running deployments
- **ALWAYS suggest Deployment protection rules** for each environment and ask before adding an `entur/<team-name>` team as required reviewers (see Step 13)
- **Plan concurrency uses `cancel-in-progress: true`** -- only the latest plan matters
- **Use `has_changes` output** from terraform-plan to skip unnecessary applies
- **Use the conditional pattern** for deploy jobs with multiple dependency paths:

  ```yaml
  if: >-
    always() && !cancelled() && !contains(needs.*.result, 'failure')
  ```

- **Dependabot PRs need approval** before CI runs with secrets (`dependabot-pr.yml`)
- **Use `paths-ignore`** on build and cd workflows to skip Terraform-only and docs-only changes
- **Use `paths` triggers** on Terraform workflows to only run on infrastructure changes
- **Upload test reports** using `dorny/test-reporter` for PR check visibility (Java/Kotlin)
- **Upload build artifacts** for Docker builds that need compiled output (Java/Kotlin)
