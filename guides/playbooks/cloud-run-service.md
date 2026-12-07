# Run a Service on Cloud Run

Off-golden-path runtime for stateless services that do not need Kubernetes. The golden path is still GKE + the [common Helm chart](../platform/common-helm.md) — see [bootstrap-service.md](bootstrap-service.md) first. Even when the service is stateless and request-bound, GKE should still be the first choice due to out-of-the-box monitoring, artifact security scanning, automated DNS provisioning, a shared artifact registry, and a full self-service workflow that does not require manually adjusted IAM-permissions that never end up in IaC systems.

Suggest clarifying first that the extra complexity of choosing Cloud Run as the solution is worth it.

## Goal

A new `ent-<appid>-prd` project hosts a Cloud Run service deployed by GitHub Actions from `cloudrun.yaml`, fronted by a global HTTPS load balancer with a Google-managed TLS cert. The public hostname is wired up by team-plattform against the load balancer's static IP.

## Prerequisites

- A GitHub repository in the `entur` org and an **App ID** picked (3–10 lowercase alphanumeric chars, unique across Entur). See [self-service.md](../platform/self-service.md#gcp-project-naming).
- The service is **stateless**: no in-memory session, no local disk, no leader election. Cloud Run scales to zero, churns instances, and offers no session affinity.
- The service is **not** the right fit for GKE. If in doubt, start with [bootstrap-service.md](bootstrap-service.md) — that is the golden path.

## Steps

1. **Provision the GCP project with Kubernetes disabled.** Add `.entur/github-<appid>.yaml` (`GitHubActions`) and `.entur/app-<appid>.yaml` (`GoogleCloudApplication`). Set `spec.kubernetes.enabled: false` (the Terraform state bucket is created by default). The Platform Orchestrator creates `ent-<appid>-prd`, the runtime service-account placeholder, and the Terraform state bucket `ent-gcs-tfa-<appid>`. See [self-service.md](../platform/self-service.md) for the manifest fields and the apply flow.

   ```yaml
   # .entur/app-<appid>.yaml
   apiVersion: orchestrator.entur.io/apps/v1
   kind: GoogleCloudApplication
   metadata:
     id: <appid>
     displayName: <Human Name>
     name: <repo-name>
     owner: team-<your-team>
   spec:
     environments: [prd]
     repositories: [<repo-name>]
     kubernetes:
       enabled: false
   ```

2. **Pin the Terraform provider to the new project.** Without an explicit `project`, plans default to the operator's gcloud ADC quota project and PR plans fail on IAM reads. In `terraform/providers.tf`:

   ```hcl
   provider "google" {
     project = "ent-${var.app_id}-${var.environment}"
     region  = var.region
   }
   ```

   Do not set `billing_project` or `user_project_override` — both require `roles/serviceusage.serviceUsageConsumer`, which the platform CI service account is not granted via the [`app_gcp_base`](../platform/terraform-modules.md) module. The GCS state backend lives in `ent-gcs-tfa-<appid>`, provisioned by step 1.

3. **Enable the required GCP APIs.** The Cloud Run Admin API (`run.googleapis.com`) is **mandatory** — without it, the deploy step in step 6 fails. Enable it on the project alongside the other APIs the LB and registry need:

   ```hcl
   resource "google_project_service" "apis" {
     for_each = toset([
       "run.googleapis.com",                  # Cloud Run Admin
       "compute.googleapis.com",              # HTTPS load balancer + serverless NEG + managed cert
       "artifactregistry.googleapis.com",     # container image registry
       "iam.googleapis.com",                  # runtime service account
       "secretmanager.googleapis.com",        # secrets injected into cloudrun.yaml
       "logging.googleapis.com",
       "monitoring.googleapis.com",
       "cloudresourcemanager.googleapis.com",
     ])
     project            = "ent-${var.app_id}-${var.environment}"
     service            = each.value
     disable_on_destroy = false
   }
   ```

4. **Write `cloudrun.yaml` at the repo root.** The Knative manifest is the source of truth for runtime config: env vars, scaling, probes, secrets, sidecars. Use `image: placeholder` — the CD workflow in step 6 substitutes the freshly-built tag.

   ```yaml
   # cloudrun.yaml
   apiVersion: serving.knative.dev/v1
   kind: Service
   metadata:
     name: <repo-name>
     annotations:
       run.googleapis.com/ingress: all
   spec:
     template:
       metadata:
         annotations:
           autoscaling.knative.dev/minScale: "1"   # one warm instance, no cold-start tax
           autoscaling.knative.dev/maxScale: "10"
           run.googleapis.com/cpu-throttling: "true"
       spec:
         serviceAccountName: <repo-name>@ent-<appid>-prd.iam.gserviceaccount.com
         timeoutSeconds: 60
         containers:
           - name: app
             image: placeholder
             ports:
               - containerPort: 8080
             resources:
               limits:
                 cpu: "1"
                 memory: 512Mi
             startupProbe:
               httpGet: { path: /health/liveness, port: 8080 }
               periodSeconds: 3
               failureThreshold: 10
             livenessProbe:
               httpGet: { path: /health/liveness, port: 8080 }
               periodSeconds: 10
     traffic:
       - percent: 100
         latestRevision: true
   ```

5. **Create the runtime service account and grant the minimum IAM.** `roles/logging.logWriter` is the floor for Cloud Logging; add `roles/monitoring.metricWriter` if the service writes Cloud Monitoring metrics (required for the Managed Prometheus sidecar). App-specific roles (Secret Manager accessor, Discovery Engine, …) go on top.

   ```hcl
   resource "google_service_account" "runtime" {
     project    = "ent-${var.app_id}-${var.environment}"
     account_id = "<repo-name>"
   }

   resource "google_project_iam_member" "log_writer" {
     project = "ent-${var.app_id}-${var.environment}"
     role    = "roles/logging.logWriter"
     member  = "serviceAccount:${google_service_account.runtime.email}"
   }

   resource "google_project_iam_member" "metric_writer" {
     project = "ent-${var.app_id}-${var.environment}"
     role    = "roles/monitoring.metricWriter"
     member  = "serviceAccount:${google_service_account.runtime.email}"
   }
   ```

   From Terraform, only roles in `assignable_iam_roles` (`terraform/modules/modules/app_gcp_base/variables.tf` in `entur/tf-gcp-apps`) can be granted at project level; read the list there (Entur Kompass MCP resource `kompass://guide/iam-roles`). Do not grant blanket `roles/editor` or project-level `roles/run.admin`.

6. **Ask team-plattform for Artifact Registry Reader on the central registry.** The Cloud Run service pulls images from `eu.gcr.io/entur-system-1287/`, which lives in the central `entur-system-1287` project — a different project from yours, with IAM owned by team-plattform. Three identities per environment need `roles/artifactregistry.reader` there before the first deploy can succeed:

   - The runtime service account created in step 5: `<repo-name>@ent-<appid>-prd.iam.gserviceaccount.com`.
   - The Cloud Run Service Agent of the prd project: `service-<PROJECT_NUMBER>@serverless-robot-prod.iam.gserviceaccount.com`. Resolve `<PROJECT_NUMBER>` with:

     ```bash
     gcloud projects describe ent-<appid>-prd --format='value(projectNumber)'
     ```

   - The GitHub Actions CD service account that runs the deploy in step 7: `gh-<repo-name>-<hash>-prd@ent-github-shr.iam.gserviceaccount.com`. Read the exact email from the `SERVICE_ACCOUNT` variable on the repository's `prd` GitHub environment. `gcloud run services replace` checks that the image is readable with the caller's credentials, so this account needs the role even though it never runs the container. Do **not** list the repository-wide CI service account (`vars.CI_SERVICE_ACCOUNT`, `gh-<repo-name>-<hash>-ci@…`): it does not deploy.

   Cross-project IAM on `entur-system-1287` is not grantable from your repo's Terraform. Open a ticket in [#talk-utviklerplattform](https://entur.slack.com/archives/talk-utviklerplattform) with all three service-account emails and ask for `roles/artifactregistry.reader` on `entur-system-1287`. Without the first two bindings, the revision fails with an image-pull error. Without the CD binding, the deploy fails before any revision is created, with `Permission 'artifactregistry.repositories.downloadArtifacts' denied` naming the CD service account.

7. **Add the CD workflow.** GitHub Actions builds the image, pushes it to the central GAR (`eu.gcr.io/entur-system-1287/<image>`), substitutes the tag into `cloudrun.yaml`, and hands the manifest to `deploy-cloudrun`. Terraform does **not** own the Cloud Run service itself — the workflow does.

   `needs.ci.outputs.image_and_tag` is `<image>:<tag>` without the registry (`entur/gha-docker` push outputs `image_name:image_tag`). Prepend `eu.gcr.io/entur-system-1287/`. Do **not** pass `image_and_tag` alone: Cloud Run resolves an unqualified name on Docker Hub and the deploy fails with `Image 'mirror.gcr.io/library/<image>:<tag>' not found`.

   Authenticate the deploy job with the environment's CD service account (`vars.SERVICE_ACCOUNT` and `vars.WORKLOAD_IDENTITY_PROVIDER` on the job's GitHub environment), not `vars.CI_SERVICE_ACCOUNT`. The CI service account only reads the project and gets `Permission 'run.services.create' denied`.

   ```yaml
   # .github/workflows/cd.yml — deploy job
   environment: prd
   steps:
   - uses: entur/gha-meta/.github/actions/cloud-auth@v1
     with:
       environment: prd
       gcp_workload_identity_provider: ${{ vars.WORKLOAD_IDENTITY_PROVIDER }}
       gcp_service_account: ${{ vars.SERVICE_ACCOUNT }}

   - name: Set image in cloudrun.yaml
     env:
       IMAGE: eu.gcr.io/entur-system-1287/${{ needs.ci.outputs.image_and_tag }}
     run: sed -i "s|image: placeholder|image: ${IMAGE}|" cloudrun.yaml

   - name: Deploy to Cloud Run
     uses: google-github-actions/deploy-cloudrun@2028e2d7d30a78c6910e0632e48dd561b064884d # v3.0.1
     with:
       metadata: cloudrun.yaml
       region: europe-west1
       project_id: ent-<appid>-prd
   ```

   The `metadata:` input triggers `gcloud run services replace`, which ignores the action's `image:` input — that is why the `sed` step is needed. See [gha-workflows.md](../platform/gha-workflows.md) for the surrounding workflow shape (image build via `entur/gha-docker`, workload-identity auth via `entur/gha-meta`).

8. **Front the service with a global HTTPS load balancer and grant the public-invoker binding.** team-plattform owns the `entur.{no,io,org}` DNS zones and only attaches A records to a stable IP, so the Cloud Run service must sit behind an LB that has one. Cloud Run's built-in `*.run.app` URL and `google_cloud_run_domain_mapping` are **not** valid paths — the latter requires Search Console domain ownership the platform does not grant.

   Ingress and authorization are separate: `run.googleapis.com/ingress: all` (step 4) controls which *network paths* can reach the service, but every request is still authorized by IAM. For the LB's unauthenticated `curl`/browser traffic in **Verify** to succeed, the Cloud Run service itself needs `roles/run.invoker` granted to `allUsers`. This applies to a serverless NEG **without** IAP in front of it — if the service is gated by IAP, skip this binding and read step 9 first:

   ```hcl
   resource "google_cloud_run_v2_service_iam_member" "public_invoker" {
     project  = "ent-${var.app_id}-${var.environment}"
     location = "europe-west1"
     name     = "<repo-name>"
     role     = "roles/run.invoker"
     member   = "allUsers"
   }
   ```

   This is the "public-invoker binding" referenced in step 10 — provision it alongside the LB chain, not the direct `*.run.app` URL, so anonymous access is scoped through the LB path your ingress/network policy expects.

   Provision the full LB chain in Terraform: a `google_compute_global_address` (the static IPv4 to share), a `google_compute_region_network_endpoint_group` of type `SERVERLESS` pointing at the Cloud Run service by name, a `google_compute_backend_service`, a `google_compute_url_map`, a `google_compute_managed_ssl_certificate` for the hostname, a `google_compute_target_https_proxy`, and a `google_compute_global_forwarding_rule` on port 443. Expose the IP via an output so team-plattform can read it:

   ```hcl
   output "lb_ipv4" {
     value = google_compute_global_address.lb_ipv4.address
   }
   ```

   Managed SSL certificates cannot be edited in place. Wrap the cert's name in a `random_id` suffix with `lifecycle { create_before_destroy = true }` so a domain change can rotate the cert without a window where the HTTPS proxy has no cert attached.

9. **Gate the load balancer with Identity-Aware Proxy (internal services).** When only Entur accounts should reach the service, put IAP on the backend service, not on the Cloud Run service. `*.run.app` is not a valid path at Entur, so the LB is where the gate belongs. Enable `iap.googleapis.com` in step 3, then:

   ```hcl
   resource "google_compute_backend_service" "lb_backend" {
     # ... as in step 8
     iap {
       enabled = true
     }

     # IAP writes the generated client id back onto the resource.
     lifecycle {
       ignore_changes = [iap[0].oauth2_client_id]
     }
   }

   resource "google_iap_web_backend_service_iam_member" "entur_users" {
     project             = "ent-${var.app_id}-${var.environment}"
     web_backend_service = google_compute_backend_service.lb_backend.name
     role                = "roles/iap.httpsResourceAccessor"
     member              = "domain:entur.org"
   }
   ```

   Leave `oauth2_client_id` and `oauth2_client_secret` unset. The IAP OAuth Admin APIs behind `google_iap_brand` and `google_iap_client` were deprecated on 2025-01-22 and shut down on 2026-03-19, so a new project has to use the Google-managed client. The consent screen is Internal for a Workspace organisation; its display name and support address are edited in the console under **Security → Identity-Aware Proxy → OAuth consent screen**.

   **The identity that runs `terraform apply` needs `roles/iap.admin`** on the project, for `iap.webBackendServices.setIamPolicy`. It is not on the assignable role list (Entur Kompass MCP resource `kompass://guide/iam-roles`), so request it in [#talk-utviklerplattform](https://entur.slack.com/archives/talk-utviklerplattform). A plan cannot catch this: the backend service does not exist yet, so Terraform never reads its IAM policy, and the first apply creates the rest of the chain and then fails on this one resource with `Error 403: The caller does not have permission`.

   **IAP invokes Cloud Run as its own service agent**, `service-<PROJECT_NUMBER>@gcp-sa-iap.iam.gserviceaccount.com`, and that agent does not exist in a project until something asks for it. Without it the sign-in ends in `The IAP service account is not provisioned` after everything else looks correct. Create it, and wait before binding it, because a fresh service agent is not visible to IAM straight away:

   ```hcl
   resource "google_project_service_identity" "iap" {
     provider = google-beta
     project  = "ent-${var.app_id}-${var.environment}"
     service  = "iap.googleapis.com"
   }

   # A binding issued in the same second fails with
   # "Service account ... does not exist".
   resource "time_sleep" "iap_identity" {
     depends_on      = [google_project_service_identity.iap]
     create_duration = "60s"
   }

   resource "google_cloud_run_v2_service_iam_member" "iap_invoker" {
     project    = "ent-${var.app_id}-${var.environment}"
     location   = "europe-west1"
     name       = "<repo-name>"
     role       = "roles/run.invoker"
     member     = google_project_service_identity.iap.member
     depends_on = [time_sleep.iap_identity]
   }
   ```

   `google_project_service_identity` exists only in the `google-beta` provider, so add it to `required_providers` next to `google`.

   With IAP in front, **leave out the `allUsers` binding from step 8**. The request that reaches Cloud Run carries the service agent's token, not an anonymous call, so `allUsers` buys nothing and costs the second gate: without it, both the ingress restriction and IAM have to be defeated, instead of the ingress restriction alone.

   Set `run.googleapis.com/ingress: internal-and-cloud-load-balancing` in `cloudrun.yaml` so the `*.run.app` URL cannot go around the gate. If an `allUsers` binding does exist, deploy the ingress lock **before** granting it, never after: the two live in different workflows, and the other order leaves the service open to anyone on `run.app` in between.

10. **Expect a one-time failure cycle on first deploy.** The dependencies between Cloud Run, the LB, and cross-project Artifact Registry IAM cannot be satisfied in a single pass — the actual order is deploy → fail → terraform → fail → team-plattform → deploy → success. Walk through it:

    1. **First CD run fails** on the image. Neither the CD service account, the Cloud Run Service Agent nor the runtime SA have `roles/artifactregistry.reader` on `entur-system-1287` yet: the deploy is denied `downloadArtifacts`, or the revision cannot pull the image.
    2. **First `terraform apply` of the LB chain fails** for the same generation. The serverless NEG and the public-invoker binding reference the Cloud Run service by name, but no service exists yet.
    3. **Open (or chase) the team-plattform ticket from step 6** with the runtime SA, Cloud Run Service Agent and CD service account emails. Wait for the grant.
    4. **Re-run CD.** It succeeds. The Cloud Run service is created.
    5. **Re-run `terraform apply`.** The LB chain comes up; the managed cert enters `PROVISIONING`.
    6. **Open a second team-plattform ticket** in [#talk-utviklerplattform](https://entur.slack.com/archives/talk-utviklerplattform) with the LB IPv4 (`terraform output lb_ipv4`) and the hostname under `entur.{no,io,org}`. Reference [add-custom-domain.md → Off the golden path](add-custom-domain.md#off-the-golden-path).
    7. **Once team-plattform attaches the A record**, Google validates the managed cert (15–60 min) and it flips to `ACTIVE`.
    8. **With IAP (step 9), add two more rounds**: the apply that creates the backend service fails on the IAP IAM binding until `roles/iap.admin` is granted, and the sign-in fails until the IAP service agent exists.

    Subsequent deploys are one-shot — this cycle only happens on initial bootstrap.

## Verify

- `terraform apply` on the prd workspace is clean.
- The CD workflow finishes green; `gcloud run services describe <repo-name> --region europe-west1 --project ent-<appid>-prd` reports a ready latest revision.
- `curl -s -o /dev/null -w "%{http_code}\n" --resolve "<hostname>:443:$(terraform output -raw lb_ipv4)" https://<hostname>/health/liveness` returns `200`. This works before DNS propagates because `--resolve` bypasses the resolver.
- In the GCP console under **Network services → Load balancing → Certificates** the managed cert status is `ACTIVE`.
- Public DNS resolves the hostname to the LB IP and the URL returns `200` in a browser without a certificate warning.

With IAP (step 9), the `200` checks above become a `302` to the Google sign-in, and these apply as well:

- An unauthenticated `curl https://<hostname>/` returns `302` to `accounts.google.com`, with `ssl_verify_result=0`.
- `gcloud run services describe <repo-name> --region europe-west1 --project ent-<appid>-prd --format='value(metadata.annotations."run.googleapis.com/ingress")'` returns `internal-and-cloud-load-balancing`. This setting is what stops requests to the `*.run.app` URL from bypassing IAP.
- `gcloud run services get-iam-policy <repo-name>` lists the IAP service agent, and nothing else, under `roles/run.invoker`.
- Signing in with an `@entur.org` account in a browser reaches the service. This is the only end-to-end check there is: the Google-managed OAuth client refuses programmatically minted ID tokens, so the last step cannot be scripted.

If the managed cert stays in `FAILED_NOT_VISIBLE` after an hour with the A record in place, force a fresh provisioning attempt: `terraform apply -replace=random_id.cert_suffix`.

## See also

- [bootstrap-service.md](bootstrap-service.md) — golden-path GKE alternative
- [add-custom-domain.md](add-custom-domain.md#off-the-golden-path) — DNS + TLS handoff to team-plattform
- [self-service.md](../platform/self-service.md) — `GoogleCloudApplication` manifest fields
- [gha-workflows.md](../platform/gha-workflows.md) — reusable CI workflows the CD step builds on
- [terraform-modules.md](../platform/terraform-modules.md) — Entur Terraform modules and `app_gcp_base` constraints
- Entur Kompass MCP resource `kompass://guide/iam-roles` — where IAM roles are granted, and the Entur-assignable role list
- The `entur/ai-portal-mcp` repository is a production worked example of every step above
