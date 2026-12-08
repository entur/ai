# Entur Composite Actions

Reference: [entur/gha-meta](https://github.com/entur/gha-meta)

Composite actions for authentication and common tasks. Used internally by reusable workflows but available for custom steps.

## Available Actions

| Action | Purpose |
|--------|---------|
| `entur/gha-meta/.github/actions/cloud-auth` | Authenticate with GCP |
| `entur/gha-meta/.github/actions/k8s-auth` | Authenticate with GKE |
| `entur/gha-meta/.github/actions/docker-auth` | Authenticate with Google Artifact Registry |
| `entur/gha-meta/.github/actions/posthog` | Send workflow analytics event to PostHog |
| `entur/gha-docker/.github/actions/resolve-image` | Resolve the image built during a merged PR, from its git tag |
| `entur/gha-docker/.github/actions/sanitize-ref` | Sanitise a git ref into a Docker-tag-safe string |

## Cloud Authentication

```yaml
steps:
  - uses: entur/gha-meta/.github/actions/cloud-auth@v1
    with:
      environment: dev
```

Sets up Workload Identity Federation for keyless authentication.

## Kubernetes Authentication

Fetches GKE credentials, configuring `kubectl` to target the Entur cluster for the given environment.

```yaml
steps:
  - uses: entur/gha-meta/.github/actions/k8s-auth@v1
    with:
      environment: dev
```

## Docker Registry Authentication

Authenticates Docker with Google Artifact Registry (`europe-west1-docker.pkg.dev`).

```yaml
steps:
  - uses: entur/gha-meta/.github/actions/docker-auth@v1
```

## PostHog Analytics

> **Audience:** Authors of Entur reusable workflows (e.g. `gha-helm`, `gha-docker`). Application teams do not need this action.

Sends a usage analytics event to PostHog whenever a reusable workflow runs. Use this to track adoption and inputs of your reusable workflow.

| Input | Required | Description |
|-------|----------|-------------|
| `api_key` | Yes | PostHog project API key -- use your team's org variable (e.g. `vars.POSTHOG_API_TOKEN_MYTEAM`) |
| `gha_repository` | Yes | Repo that owns the reusable workflow, e.g. `entur/gha-helm` |
| `workflow_name` | Yes | Event name in PostHog (e.g. `deploy`, `lint`) |
| `workflow_inputs` | No | Workflow inputs as a JSON string -- use `toJSON(inputs)`. Inputs with names matching `token`, `secret`, `key`, `password`, `credential`, or `auth` are stripped automatically. |

Events are sent to the Entur EU PostHog instance (`https://eu.i.posthog.com`). The action runs with `continue-on-error: true` so analytics failures never block a deployment.

Each team must create their own PostHog API token and store it as a GitHub org variable before using this action:

1. Create a PostHog API token for your team's project.
2. Add it as a GitHub org variable named `POSTHOG_API_TOKEN_{TEAMNAME}` (e.g. `POSTHOG_API_TOKEN_PLATTFORM` for the platform team).

Then reference it in the action with `vars.POSTHOG_API_TOKEN_{TEAMNAME}`.

```yaml
# Inside your reusable workflow (e.g. gha-helm/.github/workflows/deploy.yml)
jobs:
  deploy:
    runs-on: ubuntu-24.04
    steps:
      - uses: entur/gha-meta/.github/actions/cloud-auth@v1
        with:
          environment: ${{ inputs.environment }}
      # ... deploy steps ...
      - uses: entur/gha-meta/.github/actions/posthog@v1
        with:
          api_key: ${{ vars.POSTHOG_API_TOKEN_MYTEAM }}
          gha_repository: entur/gha-helm
          workflow_name: deploy
          workflow_inputs: ${{ toJSON(inputs) }}
```

## Resolve Image

Resolves the Docker image that was built during a PR, so `cd.yml` deploys that exact image instead of rebuilding. Used by the `resolve-image` job in [gha-workflows.md](gha-workflows.md).

```yaml
jobs:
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
```

| Input | Required | Description |
|-------|----------|-------------|
| `image_name` | No | Image name to resolve. Defaults to the repository name. |

| Output | Description |
|--------|-------------|
| `image` | `image_name:image_tag`, empty when no image was built for the PR |
| `image_tag` | The resolved tag alone, empty when no image was built for the PR |
| `pr_number` | The PR number merged at the current commit |

ALWAYS use this action rather than reimplementing the lookup in a `run:` block. It reuses `sanitize-ref` internally, so the branch-to-tag sanitisation cannot drift from the tag `gha-docker` actually created. The checkout ALWAYS needs `fetch-depth: 0` and `fetch-tags: true`, or no tags are present to match. When no image was built for the PR, the action warns and leaves `image` empty instead of failing -- deploy jobs ALWAYS gate on `needs.resolve-image.outputs.image != ''`. The action's `image` output alone can be an older image from the same branch, so the job output ALWAYS comes from the `verify-image` step, which accepts the image only when the tag's merge commit has the PR's current head as its second parent (`<tag>^2`). PR builds tag with the synthetic merge commit SHA, not the head SHA.

## When to Use Directly

Prefer reusable workflows (`gha-docker`, `gha-helm`, `gha-terraform`) for standard operations. Use composite actions directly only when:

- You need custom steps not covered by reusable workflows
- You need auth combined with custom commands in a single job
- You're building a new reusable workflow

Example -- custom kubectl deployment:

```yaml
jobs:
  custom-deploy:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - uses: entur/gha-meta/.github/actions/cloud-auth@v1
        with:
          environment: dev
      - uses: entur/gha-meta/.github/actions/k8s-auth@v1
        with:
          environment: dev
      - run: kubectl apply -f k8s/custom-resource.yaml
```
