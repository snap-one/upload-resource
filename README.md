# upload-resource

Reusable GitHub Action that uploads build artifacts to the
[Resource Repository](https://github.com/snap-one/resource-repository) API
(`POST /api/v1/resources`), so consuming repos don't each hand-roll their own
auth/retry step. It uses the GitHub Actions-provided Node runtime and requires
no tools or packages to be installed on the runner.

## Usage

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    environment: resource-repository
    permissions:
      contents: read
      id-token: write # lets the action request the job's GitHub OIDC token
    steps:
      # ... build dist/mydriver.c4z ...
```

```yaml
- name: Upload driver package
  uses: snap-one/upload-resource@v1
  id: upload
  with:
    file: dist/mydriver.c4z
    resource-type: driver
    version: ${{ github.ref_name }}
    metadata: '{"platform":"control4"}'
    api-base-url: https://resources.snapone.com

- run: echo "Uploaded ${{ steps.upload.outputs.resource-id }} v${{ steps.upload.outputs.resource-version }} into ${{ steps.upload.outputs.batch-name }}"
```

Uploading several files into one batch, one path per line, with `*` wildcards in the last path segment:

```yaml
- uses: snap-one/upload-resource@v1
  id: upload
  with:
    file: |
      dist/*.c4z
      docs/release-notes.pdf
    resource-type: driver
    version: ${{ github.ref_name }}
    api-base-url: https://resources.snapone.com

- env:
    RESOURCE_IDS: ${{ steps.upload.outputs.resource-ids }}
  run: echo "$RESOURCE_IDS" | jq -r '.[]'
```

Gating a release behind a feature flag instead of the default beta (`ManualApproval`) state:

```yaml
- uses: snap-one/upload-resource@v1
  with:
    file: dist/mydriver.c4z
    resource-type: driver
    version: 2.0.0
    release-action: feature_flag_variation
    flag: enable-motion-sensor-v2
    provider: split
    project: home-automation
    api-base-url: https://resources.snapone.com
```

Sending a publisher signature with the upload, so the Resource Repository verifies and stores it before anything is saved:

```yaml
- name: Sign the package
  id: sign
  env:
    SIGNING_KEY: ${{ secrets.PUBLISHER_SIGNING_KEY }}
    KEY_ID: ${{ vars.PUBLISHER_KEY_ID }}
  run: |
    sig=$(openssl dgst -sha256 -sign <(printf '%s' "$SIGNING_KEY") dist/mydriver.c4z | base64 -w0)
    echo "signatures=$(jq -cn --arg keyId "$KEY_ID" --arg sig "$sig" '[{keyId: $keyId, algorithm: "ecdsa-p256-sha256", signature: $sig}]')" >> "$GITHUB_OUTPUT"

- uses: snap-one/upload-resource@v1
  with:
    file: dist/mydriver.c4z
    resource-type: driver
    version: ${{ github.ref_name }}
    signatures: ${{ steps.sign.outputs.signatures }}
    api-base-url: https://resources.snapone.com
```

## Authentication

With no `client-id`, the action authenticates with the job's GitHub OIDC token, so there is no secret to store or rotate.
The job needs `permissions: id-token: write`; a called workflow (`workflow_call`) gets it only if its caller's job grants it too.
The token is requested for the origin of `api-base-url` (`https://resources.snapone.com`), which is the audience each Resource Repository environment expects, so a stage token is refused by prod; set `audience` only if yours expects another.
A fresh token is requested for every file, since each lasts only minutes.

The Resource Repository records the job on its first call, under the token's `sub`, which the step log prints.
Ask a Resource Repository admin to grant that subject `resources:write` in **Admin > User access**, then re-run: until then the upload gets HTTP 403.
Run the job in a GitHub environment, as above: the `sub` is then `repo:<org>/<repo>:environment:<name>` (or with numeric IDs, `repo:<org>@<id>/<repo>@<id>:environment:<name>`), the same for every run.
Without one it names the branch or tag, so every release tag would be a new subject to grant.
Anything that can run a job in that environment uploads with its grant, so limit the environment's deployment branches.

The Resource Repository has to trust the GitHub server the job runs on (github.com, or a GitHub Enterprise Server), which its admins configure (see its README, "GitHub Actions tokens").

The client-credentials grant still works: set `client-id` and `client-secret` (a confidential, client-credentials-only Keycloak client scoped `resources:write`, with the `basic` client scope so its tokens carry `sub`; see [resource-repository's Keycloak requirements doc](https://github.com/snap-one/resource-repository/blob/main/docs/keycloak-requirements.md)).
`token-url` defaults to the shared realm every environment uses, so you don't need to know it.
Only set it if your client lives elsewhere.

## Batches

Every upload joins a batch, the group the admin Resources workspace reviews together.
The action sends `batch-name` with every file, and the API joins uploads with the same name, from the same client and of the same resource type, into one batch.

The default name is `<repo name>-<UTC date YYYY-MM-DD>-<resource type>`, for example `mydriver-2026-10-16-driver`.
So every workflow and every run in a repo on the same UTC day lands in one batch per resource type.
The date is UTC, so the day rolls over at 18:00 MDT (17:00 MST), not at local midnight.
The repo is in the name because batches are owned by the client that started them: two repos with different CI clients sharing one name would make the second one fail with `BATCH_NAME_TAKEN`.
The resource type is in the name because a batch holds one type.

Set `batch-name` to choose the batch yourself, for example to put several repos that share one CI client into one batch, or to give each run its own batch with `batch-name: ${{ github.event.repository.name }}-${{ github.run_id }}-driver`.
An empty `batch-name` uses the default; there is no way to ask for a server-generated name.

Batches never close.
A later upload on the same day joins that day's batch even after earlier files in it were released or rejected; the admin Pre-release view shows only the files still waiting.

After the upload, the step summary lists each file with its version and admission verdict, and links the batch in the admin workspace (`<api-base-url>/admin/resources?view=pre-release&group=batch&batch=<batch-id>`).

## Signatures

`signatures` sends publisher signatures in the same request as the file, as the `signatures` form field of `POST /api/v1/resources`.
The API verifies each one before storing anything: the key exists, is an active publisher key inside its validity window, is allowed for the resource type and belongs to the caller's organization, and the signature verifies over the uploaded bytes.
Sending them with the upload saves a separate attach call (`POST /api/v1/resources/{id}/signatures`), which needs its own permission, and a version of a resource type whose signature policy is `required` cannot be released until it carries a valid publisher signature.
`keyId` is `sha256:` followed by the hex SHA-256 of the key's DER SubjectPublicKeyInfo, as `GET /api/v1/public/signing-keys` lists it.
See [resource-repository's signatures doc](https://github.com/snap-one/resource-repository/blob/main/docs/signatures.md).

The action checks that `signatures` is a JSON array and leaves the rest to the API.
A signature covers one file's bytes, so the action refuses `signatures` when several files upload.

## Inputs

| Name | Required | Description |
|---|---|---|
| `file` | yes | Path of the file to upload, or several paths one per line. The last path segment may use `*` wildcards. A pattern that matches nothing fails the step. Files upload one after another into the same batch. |
| `filename` | no | Upload the file as this name instead of its local name. Only allowed when `file` names a single file. |
| `resource-type` | yes | `resourceType` field |
| `batch-name` | no | Batch to upload into, trimmed, at most 128 characters. Defaults to `<repo name>-<UTC date>-<resource type>`; see [Batches](#batches). |
| `version` | no | Resource version, applied to every file |
| `metadata` | no | Metadata as a JSON string, applied to every file |
| `signatures` | no | JSON array of publisher signatures over the file, each `{"keyId", "algorithm", "signature"}`, where `algorithm` is `ed25519` or `ecdsa-p256-sha256` and `signature` is base64. The API verifies and stores them with the upload; see [Signatures](#signatures). Only allowed when `file` names a single file. |
| `release-action` | no | `reject`, `feature_flag`, or `feature_flag_variation`. Omitted defaults to beta (`ManualApproval`). **`release` (immediate production release) is rejected by this action**; promote via the admin UI instead. |
| `flag` | no | Feature flag name, required when `release-action` is `feature_flag`/`feature_flag_variation` |
| `provider` | no | Feature flag provider (e.g. `launchdarkly`, `split`), required with the flag actions above |
| `project` | no | Provider project identifier, scoping flag targeting rules |
| `api-base-url` | yes | Base URL of the Resource Repository API |
| `client-id` | no | OIDC client ID for the client-credentials grant. Leave it and `client-secret` unset to authenticate with the job's GitHub OIDC token; see [Authentication](#authentication). |
| `client-secret` | no | OIDC client secret, with `client-id`. Pass via `secrets`, never hardcode. |
| `token-url` | no | OIDC token endpoint to exchange `client-id`/`client-secret` at. Defaults to the shared realm all environments use; override only if your client lives elsewhere. |
| `audience` | no | Audience to request the GitHub OIDC token for. Defaults to the origin of `api-base-url`. |
| `retries` | no | Retry attempts for transient network/5xx failures, per file (default `3`) |

## Outputs

| Name | Description |
|---|---|
| `resource-id` | ID of the created resource (the first file, when several upload) |
| `resource-version` | Version of the created resource (the first file) |
| `response` | Full JSON response body (the first file) |
| `batch-id` | ID of the batch the files joined |
| `batch-name` | Name of the batch the files joined |
| `resource-ids` | JSON array of the created resource IDs, in upload order |
| `responses` | JSON array of the response bodies, in upload order |
| `sha256` | Hex SHA-256 of the uploaded file (the first file) |

If a later file fails, the outputs and step summary still describe the files uploaded before it, so a cleanup step can find them.

## Checks and failures

On any non-2xx response the step fails with the HTTP status and response body.
The token is masked via `::add-mask::` before the request runs, so it never appears in logs.

- **Integrity.** The action hashes each file locally and fails when the API reports a different `sha256` for what it stored.
- **Admission.** When the resource type has an admission plugin, a rejected upload (HTTP 422 `ADMISSION_REJECTED`) fails the step with one line per finding: severity, code, message and path. Warning findings on an accepted upload show as `::warning::` annotations.
- **Signatures.** When the API refuses a signature (HTTP 422 `SIGNATURE_REJECTED`), nothing is stored and the step fails with one line per refused signature: its index, key ID, reason and message.
- **Cloudflare.** When the response is a Cloudflare error page (for example a WAF block), the step prints its headline and Cloudflare Ray ID instead of the page's HTML.

## Troubleshooting

- **`the job cannot request one`.** Add `permissions: id-token: write` to the job, and to the calling job too when the upload runs in a called workflow.
- **HTTP 401 on upload with the GitHub OIDC token.** The Resource Repository does not trust this GitHub server's tokens for that audience yet, or (on github.com) the repository is outside the organization it accepts.
- **HTTP 401 on upload with a client.** The API needs a `sub` claim in the token. Ask your Keycloak admin to add the `basic` client scope to the client.
- **HTTP 403 on upload.** The caller is not granted yet. Grant the subject the step log printed in the Resource Repository's **Admin > User access**, then re-run.
- **HTTP 409 `BATCH_NAME_TAKEN`.** Another client started a batch with this name, or the batch holds another resource type. Set a different `batch-name`.
- **`file pattern matched no files`.** Check the path relative to the workspace. Wildcards only work in the last path segment (`dist/*.c4z`, not `*/mydriver.c4z`).
- **Files you did not expect in a batch.** Batches never close, so every run in the repo on the same UTC day joins the same batch. Set `batch-name` per run if you want them apart.

## Using this from git.control4.com (GHES)

This repo is public specifically so GitHub Connect can proxy it into
`git.control4.com`; a private repo isn't reachable that way. If a consuming
repo there can't resolve `uses: snap-one/upload-resource@v1`, ask your GHES
admin to confirm "Actions using GitHub Connect" is enabled and, if an actions
allowlist policy is in effect, that this repo is on it.

## Development

```bash
node test/upload_test.js
```

Runs the action's upload logic against local mock servers, including success,
retry, authentication (client credentials and the GitHub OIDC token), batch naming, multi-file and wildcard input, integrity,
admission, signatures, step summary, filename override, output, and blocked-release paths.
CI runs the same test on every push/PR.
