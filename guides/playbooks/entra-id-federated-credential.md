# Authenticate to Entra ID Without a Client Secret

Let a GKE service authenticate to Microsoft Entra ID with the Google ID token of its Workload Identity service account as client assertion.

## Goal

The service gets tokens from Entra ID, for user login or for calls such as Microsoft Graph, with no client secret in Entra ID, Secret Manager, Terraform, or Helm.

## Prerequisites

- The application runs on GKE with Workload Identity (otherwise start with [bootstrap-service.md](bootstrap-service.md)). The pod runs as the `application@ent-<appid>-<env>.iam.gserviceaccount.com` service account.
- Each environment has its own app registration in Entra ID. Digital arbeidsplass (DAP) owns app registrations. Ask in `#open-internsupport`.

## Steps

1. **Find the unique ID of the service account in each environment.**

    ```bash
    gcloud iam service-accounts describe application@ent-<appid>-<env>.iam.gserviceaccount.com \
      --format='value(uniqueId)'
    ```

2. **Ask DAP to add a federated credential to the app registration** for each environment, in `#open-internsupport`:

    | Field | Value |
    |-------|-------|
    | Issuer | `https://accounts.google.com` |
    | Subject | The unique ID from step 1 |
    | Audience | `api://AzureADTokenExchange` |

3. **Fetch a Google ID token from the metadata server** with the Entra audience. The token is valid for one hour. Fetch a new one for each token request, or cache it with a margin.

    ```text
    GET http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/identity?audience=api://AzureADTokenExchange
    Metadata-Flavor: Google
    ```

4. **Send the ID token as client assertion** to `https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token`, in place of `client_secret`. This works for the authorization code flow (login) and for `client_credentials`.

    ```text
    client_id=<client-id>
    client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
    client_assertion=<google-id-token>
    ```

5. **Remove the client secret** from Secret Manager, Terraform, and Helm once the flow works in every environment, and ask DAP to delete it from the app registration.

## Verify

- From a pod running as the application's Kubernetes service account, a `client_credentials` request with the assertion and `scope=https://graph.microsoft.com/.default` returns an `access_token`.
- DAP confirms that the app registration has no client secrets.

## See also

- Login with authorization code flow (TypeScript): [arshjul `src/auth/entra.ts`](https://github.com/entur/arshjul/blob/main/src/auth/entra.ts) and [ADR 0012](https://github.com/entur/arshjul/blob/main/doc/adr/0012-entra-uten-klienthemmelighet.adoc)
- Microsoft Graph with `client_credentials` (Kotlin): [psp-settlement-extractor `GraphTokenProviderService.kt`](https://github.com/entur/psp-settlement-extractor/blob/main/src/main/kotlin/org/entur/pspsettlementextractor/service/GraphTokenProviderService.kt)
- Authentication patterns: [security.md](../reference/security.md#authentication-patterns)
