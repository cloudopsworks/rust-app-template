<!--
##
# (c) 2021-2026
#     Cloud Ops Works LLC - https://cloudops.works/
#     Find us on:
#       GitHub: https://github.com/cloudopsworks
#       WebSite: https://cloudops.works
#     Distributed Under Apache v2.0 License
#
-->

# Rust Application Template

## Agent command policy

Use Tronador CLI (`tronador-cli`, installed as `tronador`) directly for project initialization, README generation,
branch management, and versioning. Do not invoke Makefile targets for these tasks.

- Run `tronador readme build` to render README output. If committed target/dependency
  documentation also needs refresh, run `tronador docs targets` first.
- Use `tronador versions` for branch and version workflows. Before starting a
  feature, verify that the active GitVersion configuration declares the intended
  `# Agents: WayOfWork=...` policy. Missing or contradictory metadata blocks a
  release, except for the verified template source described under [Release Workflow](#release-workflow--use-cw-release).
  `tronador versions feature start "<slug>"` starts from `develop` for GitFlow and
  from the configured primary branch for GitHub Flow or trunk-based development.
  Use the matching `publish` and `finish` subcommands, and use
  `tronador versions tag --publish` when creating and publishing a version tag.
- For destructive cleanup after a verified merge, use
  `tronador versions feature purge ... --allow-network`,
  `tronador versions hotfix purge ... --allow-network`, or
  `tronador versions release purge ... --allow-network`. Fail closed if the
  WayOfWork policy, merge evidence, authentication, or remote state is missing or
  contradictory; do not fall back to Make. For a GitFlow release merged into
  `support/*`, the release must also be back-integrated into `develop` before purge;
  otherwise Tronador intentionally refuses deletion. CI jobs must install the CLI first with
  `uses: cloudopsworks/install-tronador-cli@v1`.
- Run `tronador project version --generate --yes` only after verified GitHub-template
  or source-owner policy explicitly makes `_VERSION` writable. When authorized, the
  command only writes the guarded file; review, stage, and commit it through the normal
  feature-branch and pull-request flow. In downstream implementations `_VERSION` remains
  a protected template marker; marker presence or inherited prose never grants authority.

This repository is a **CloudOps Works Rust application template**. It gives you:

- a minimal Actix Web HTTP service scaffold
- CloudOps Works CI/CD wiring under `.cloudopsworks/`
- GitHub Actions workflows for build, scan, preview, release, and deployment
- deployment templates for Kubernetes, Lambda, Elastic Beanstalk, App Engine, and Cloud Run
- sample API definition placeholders under `apifiles/`

Use this template when you want a new Rust service that already follows the CloudOps Works delivery model.

---

## What this template includes

### Application scaffold
- `Cargo.toml` — crate metadata, dependencies, and binary name
- `src/main.rs` — Actix Web process entrypoint and server bootstrap
- `src/lib.rs` — library exports for routes and handlers
- `src/routes.rs` — route registration
- `src/handlers/` — sample `hello` and `health` handlers
- `tests/integration_tests.rs` — smoke coverage for the sample endpoints
- `apifiles/` — API definition placeholders and examples

### Delivery scaffold
- `.cloudopsworks/cloudopsworks-ci.yaml` — repository governance and environment mapping
- `.cloudopsworks/vars/inputs-global.yaml` — global build/deploy defaults
- `.cloudopsworks/vars/inputs-*.yaml` — target-specific environment templates
- `.cloudopsworks/gitversion_gitflow.yaml` — reference GitVersion config aligned with the template's default GitFlow release model
- `.cloudopsworks/gitversion_githubflow.yaml` — optional GitVersion reference for teams that explicitly rewire workflows away from GitFlow
- `.github/workflows/` — reusable CI/CD orchestration
- `.goreleaser.yml` — GoReleaser configuration for cross-platform binary releases (used when `rust.goreleaser.enabled: true` is set in `inputs-global.yaml`; add `macos.goreleaser.yml` / `windows.goreleaser.yml` yourself when you enable the macOS or Chocolatey runners)

---

## Quick start

### 1. Create a repository from this template
Create your new repository from `cloudopsworks/rust-app-template`, then clone it locally.

### 2. Initialize the crate metadata
Run the bootstrap command from the root of the new repository:

Install Tronador CLI v0.5.0 or newer and GitHub CLI, then authenticate `gh`
(`gh auth status` must succeed). Project initialization resolves the repository
owner through GitHub, so network access must be explicit:

```bash
tronador project init --allow-network
```

This command:
- updates `Cargo.toml` package name to the current directory name
- updates the first binary name in `Cargo.toml`
- rewrites Rust crate references from `hello_api::` to your repository name converted to snake case

> Rename the repository directory before running `tronador project init --allow-network` if you want the crate and binary names to match the final service name.

### 3. Update the sample application
At minimum, review and update:
- `Cargo.toml`
- `src/main.rs`
- `src/routes.rs`
- `src/handlers/`
- `tests/integration_tests.rs`
- `apifiles/`

The template starts with two working endpoints so the pipeline has a healthy baseline:
- `GET /` -> `Hello, world!`
- `GET /health` -> `{ "status": "OK" }`

### 4. Verify locally
```bash
cargo test
tronador project version
```

`tronador project version` writes a `VERSION` file using GitVersion semantics and then synchronizes the crate version in `Cargo.toml` with that computed version.

### 5. Run locally
```bash
cargo run
```

By default the service binds to `127.0.0.1:8080`.

Environment variables:
- `HOST` — optional bind host, defaults to `127.0.0.1`
- `PORT` — optional bind port, defaults to `8080`

---

## Required template configuration

### `.cloudopsworks/cloudopsworks-ci.yaml`
This file controls repository behavior and deployment routing.

Update these sections first:

#### `config`
- `branchProtection` — enable branch protection automation
- `gitFlow.enabled` — keep `true` if you use GitFlow branch conventions
- `gitFlow.supportBranches` — enable only if you maintain long-lived support branches
- `requiredReviewers`, `reviewers`, `owners`, `contributors` — repository governance

#### `cd.deployments`
This maps branch/tag flows to deployment environments.

Default mapping in this template:
- `develop` -> `dev`
- `release/**` -> `prod`
- internal `test` stage -> `uat`
- prerelease tags -> `demo`
- `hotfix` -> `hotfix`
- optional `support` mappings by version match

Adjust these names to match your environments and promotion flow.

### `.cloudopsworks/vars/inputs-global.yaml`
This is the main global configuration file used by the workflows.

Artifact packaging uses the defaults in
[`cloudopsworks/blueprints/artifacts/config/rust.yaml`](https://github.com/cloudopsworks/blueprints/blob/v5.10/artifacts/config/rust.yaml).
If you previously set `zipGlobs` or `excludeGlobs` in `.cloudopsworks/cloudopsworks-ci.yaml`,
move only project-specific patterns here as top-level lists. Both are optional:
`zipGlobs` adds paths to package and `excludeGlobs` filters paths out. Each list is
merged with the corresponding blueprint defaults, not used as a replacement.

Set these values before your first pipeline run:
- `organization_name`
- `organization_unit`
- `environment_name`
- `repository_owner`
- `cloud`
- `cloud_type`

Use `cloud: none` and `cloud_type: none` only for repositories that should build and scan without deployment.

Common optional sections:
- `rust` — Rust toolchain version, optional components, target dist/arch, build image variant, and optional GoReleaser publishing (including macOS and Chocolatey/Windows runners; requires `GPG_PRIVATE_KEY` and `GPG_PASSPHRASE` secrets; optional secrets enable Homebrew, Chocolatey, and Apple signing — see **GoReleaser secrets** below)
- `pages` — GitHub Pages publishing for Jekyll documentation (see [GitHub Pages documentation](#github-pages-documentation))
- `preview` — PR preview environment behavior
- `apis` — API Gateway publishing
- `observability` — tracing and monitoring agent configuration
- `snyk`, `semgrep`, `trivy`, `sonarqube`, `dependencyTrack` — security and quality tooling
- `docker_inline`, `docker_args`, `custom_run_command`, `custom_usergroup` — container customization
- `is_ooss` — mark the generated repository as open source when needed

To enable GoReleaser for tagged releases, configure the `goreleaser` block under `rust`:

```yaml
rust:
  goreleaser:
    enabled: true     # run GoReleaser on the default runner with .goreleaser.yml
    macos: true       # optional: run GoReleaser on a macOS runner with macos.goreleaser.yml
    chocolatey: true  # optional: run GoReleaser on a Windows runner with windows.goreleaser.yml
```

| Key | Runner | Config file (repository root) | Typical use |
|---|---|---|---|
| `enabled` | `runner_set` (default runner) | `.goreleaser.yml` | Cross-platform binaries, archives, checksums, Homebrew tap |
| `macos` | `macos-latest` | `macos.goreleaser.yml` | macOS code signing and notarization |
| `chocolatey` | `windows-latest` | `windows.goreleaser.yml` | Chocolatey package build and push |

Each key opts in independently and defaults to disabled. Enabling any of them makes the release job create the GitHub release as a draft for GoReleaser to complete. The macOS and Chocolatey jobs run first, and the main GoReleaser job runs after them. A failure in the macOS or Chocolatey job does not block the main job. All GoReleaser jobs run only after a successful release job, and only for release builds without a prerelease qualifier.

The boolean form `rust.goreleaser: true` is deprecated but still supported; it is equivalent to `goreleaser.enabled: true`.

Leave GoReleaser unset when the repository should only build container/image artifacts. The release workflow keeps GoReleaser disabled by default.

---

## Choose one deployment target per environment

Each active environment should have exactly one matching deployment-target file under `.cloudopsworks/vars/`. Files that contain `ENV` in the name are placeholders: copy or rename them for each real environment as part of repository setup.

### Kubernetes / EKS / AKS / GKE
Use `inputs-KUBERNETES-ENV.yaml`.

Key fields:
- `container_registry`
- `cluster_name`
- `namespace`
- target-cloud credentials/settings
- optional Helm, secret, and external-secret overrides

### AWS Lambda
Use `inputs-LAMBDA-ENV.yaml`.

Key fields:
- `versions_bucket`
- `aws.region`
- Lambda runtime/handler settings
- IAM, VPC, and trigger configuration

### AWS Elastic Beanstalk
Use `inputs-BEANSTALK-ENV.yaml`.

Key fields:
- `versions_bucket`
- `container_registry`
- `aws.region`
- Beanstalk platform, instance, port, and extra settings

Use this file as a starting point only: review the Beanstalk platform defaults carefully and replace them with the runtime strategy your Rust service actually uses.

`runner_set` is optional and only needed when you use self-hosted runners.

### Google App Engine
Use `inputs-APPENGINE.yaml`.

Key fields:
- `versions_bucket`
- `container_registry`
- `gcp.region`
- `gcp.project_id`
- `appengine.runtime` — use `custom` for Rust App Engine deployments
- `appengine.type` — use `flexible` for Rust custom runtimes
- `appengine.entrypoint_shell` — startup command App Engine should execute, for example `./your-service-binary`

For Rust services on App Engine, prefer the flexible environment with a custom runtime.

### Google Cloud Run
Use `inputs-CLOUDRUN.yaml`.

Key fields:
- `versions_bucket`
- `container_registry`
- `gcp.region`
- `gcp.project_id`
- `cloudrun.type`

---

## Preview environments

Preview environments are configured from:
- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`

Enable them in `inputs-global.yaml`:

```yaml
preview:
  enabled: true
```

Use preview environments when pull requests from `feature/**` or `hotfix/**` should deploy an isolated review environment.

---

## GitHub Pages documentation

The `docs-pages.yml` workflow builds a Jekyll site from your repository docs and deploys it to GitHub Pages. It is disabled by default. Enable it in `inputs-global.yaml`:

```yaml
pages:
  enabled: true
  docs_path: "docs"         # Jekyll source folder (default: docs)
  pages_path: "docs-pages"  # build output folder uploaded to Pages (default: docs-pages)
```

Requirements:
- Jekyll-format docs under `docs_path`, including a `_config.yml`
- `Gemfile` and `Gemfile.lock` at the repository root that pin Jekyll and its plugins
- Repository **Settings → Pages → Build and deployment → Source** set to **GitHub Actions**

The workflow runs on pushes to `master` that change `docs/**`, `Gemfile`, or `Gemfile.lock`, and on manual dispatch. If you set a custom `docs_path`, pushes under that folder do not trigger it automatically, so run it manually (`docs-pages.yml` is template-owned and is overwritten on upgrade). When `pages.enabled` is not `true`, the build step and deploy job are skipped.

---

## GitHub Actions workflow model

Important workflows in this template:

- `main-build.yml` — build, test, containerize, scan, and release/deploy on branch/tag events
- `pr-build.yml` — PR validation and optional preview deployment
- `deploy-container.yml` — push application container artifacts
- `deploy.yml` — standard deployment flow
- `deploy-blue-green.yml` — blue/green deployment flow
- `scan.yml` — SAST/SCA/DAST orchestration
- `environment-unlock.yml` / `environment-destroy.yml` — environment operations
- `docs-pages.yml` — Jekyll build and GitHub Pages deployment when `pages.enabled: true`
- `automerge.yml`, slash-command workflows, Jira integration workflows — repo automation

When GoReleaser is enabled under `rust.goreleaser`, `main-build.yml` runs GoReleaser publication jobs after the standard GitHub release is created: `goreleaser_mac` (macOS runner) and `goreleaser_chocolatey` (Windows runner) when their flags are set, then `goreleaser_main`. Use that mode only when the generated repository includes valid GoReleaser configuration files and the signing secrets described below.

This template also includes dedicated GitVersion reference files for both GitFlow and GitHub Flow release models. The default repository behavior remains GitFlow. Treat the GitHub Flow file as reference-only unless you also update workflow triggers, deployment mapping, and branch policy to match it. If your generated repository wants to use one of these files directly, wire it explicitly in your generator or build logic rather than assuming automatic selection.

---

## Secrets and variables expected by workflows

The workflows expect GitHub repository or organization configuration for build, preview, and deploy credentials.

Typical examples:
- `BOT_TOKEN`
- `BUILD_AWS_ACCESS_KEY_ID` / `BUILD_AWS_SECRET_ACCESS_KEY`
- `DEPLOYMENT_AWS_ACCESS_KEY_ID` / `DEPLOYMENT_AWS_SECRET_ACCESS_KEY`
- `BUILD_GCP_CREDENTIALS` — GCP authentication for container registry publication in the main and PR workflows.
- `DEPLOY_GCP_CREDENTIALS` — GCP authentication for deployment, environment destroy, and unlock. The non-native PR preview job also exports it as `GOOGLE_CREDENTIALS`.
- `PREVIEW_GCP_CREDENTIALS` — GCP authentication for preview deployment and PR-close preview cleanup.
- `BUILD_AZURE_SERVICE_ID` / `BUILD_AZURE_SERVICE_SECRET`
- `DEPLOYMENT_AZURE_SERVICE_ID` / `DEPLOYMENT_AZURE_SERVICE_SECRET`
- runner, registry, region, and state configuration variables

The caller passes the GitHub deployment secret as `gcp_credentials` to reusable
workflows and Blueprint actions. `gcp_credentials` and `GOOGLE_CREDENTIALS`
are a reusable workflow secret or action input and an environment variable,
respectively, not additional repository secret names.

Review the `with:` and `secrets:` blocks in the workflow files and align your repository settings before enabling deployments.

### GoReleaser secrets (required when goreleaser is enabled)

When you enable any GoReleaser job (`enabled`, `macos`, or `chocolatey`) under `rust.goreleaser` in `.cloudopsworks/vars/inputs-global.yaml`, the `main-build.yml` pipeline activates the matching GoReleaser release jobs. These jobs sign artifacts using GPG and require the following secrets to be present at the **repository or organization level** before the first pipeline run:

**Required secrets:**

| Secret | Description |
|--------|-------------|
| `GPG_PRIVATE_KEY` | ASCII-armored GPG private key used to sign release artifacts. Export with `gpg --armor --export-secret-keys <KEY_ID>`. |
| `GPG_PASSPHRASE` | Passphrase that unlocks the private key above. |

**Optional secrets (enable additional distribution channels):**

| Secret | Exposed as | Description |
|--------|------------|-------------|
| `HOMEBREW_TAP_TOKEN` | `HOMEBREW_TAP_TOKEN` | GitHub token with write access to the Homebrew tap repository. Falls back to `BOT_TOKEN` when not set. |
| `CHOCOLATEY_API_KEY` | `CHOCOLATEY_API_KEY` | API key for publishing packages to the Chocolatey community repository (used by the `chocolatey` job). |
| `APPLE_SIGN_CERTIFICATE_BASE64` (or `XCODE_BUILD_CERTIFICATE_BASE64`) | `MACOS_SIGN_P12` | Base64-encoded P12 certificate used to sign macOS binaries. Preferred name is `APPLE_SIGN_CERTIFICATE_BASE64`; the legacy `XCODE_BUILD_CERTIFICATE_BASE64` is accepted as a fallback. |
| `APPLE_SIGN_CERTIFICATE_PASS` (or `XCODE_BUILD_CERTIFICATE_PASS`) | `MACOS_SIGN_PASSWORD` | Passphrase that unlocks the P12 certificate above. Preferred name is `APPLE_SIGN_CERTIFICATE_PASS`; the legacy `XCODE_BUILD_CERTIFICATE_PASS` is accepted as a fallback. |
| `APPLE_KEYCHAIN_PASSWORD` (or `XCODE_KEYCHAIN_PASSWORD`) | `KEYCHAIN_PASSWORD` | Password used to create the temporary macOS keychain that holds the signing certificate on the macOS runner. Preferred name is `APPLE_KEYCHAIN_PASSWORD`; the legacy `XCODE_KEYCHAIN_PASSWORD` is accepted as a fallback. |
| `APPLE_STORE_CONNECT_KEY_BASE64` | `MACOS_NOTARY_KEY` | Base64-encoded App Store Connect API private key used for macOS notarization. |
| `APPLE_STORE_CONNECT_KEY_ID` | `MACOS_NOTARY_KEY_ID` | Key ID corresponding to the App Store Connect API key. |
| `APPLE_STORE_CONNECT_ISSUER_ID` | `MACOS_NOTARY_ISSUER_ID` | Issuer ID for the App Store Connect API key. |

> **Note:** When goreleaser is active, standard cloud deployment jobs (`deploy.yml` and `deploy-blue-green.yml`) are skipped automatically. Set `cloud_type: none` in `inputs-global.yaml` to make this intent explicit and avoid configuration drift.

### GoReleaser configuration requirements

The `.goreleaser.yml` file included in this template is pre-configured for the CloudOps Works release workflow. The template does not ship `macos.goreleaser.yml` or `windows.goreleaser.yml`; add them at the repository root when you enable the `macos` or `chocolatey` jobs. The most important setting is:

```yaml
release:
  use_existing_draft: true
```

**This setting is required in every GoReleaser config file you enable** (`.goreleaser.yml`, `macos.goreleaser.yml`, `windows.goreleaser.yml`). The CloudOps Works pipeline pre-creates a draft GitHub Release before invoking GoReleaser. Without `use_existing_draft: true`, GoReleaser will attempt to create a second release for the same tag and fail. Do not remove or set this value to `false`.

---

## Release and versioning expectations

This template repository follows semantic versioning.

- documentation/template-only fixes -> patch release
- backward-compatible template capability additions -> minor release
- breaking workflow or template contract changes -> major release

Version calculation is GitVersion-based, and release automation relies on commit/PR annotations such as:
- `+semver: patch`
- `+semver: fix`
- `+semver: minor`
- `+semver: feature`
- `+semver: major`
- `+semver: hotfix`

If you use the CloudOps Works release workflow, keep changes grouped by release intent so the generated version bump stays predictable.

---

## Recommended first-pass checklist for new repositories

- [ ] Create repo from template
- [ ] Run `tronador project init --allow-network`
- [ ] Rename/update the sample Actix handlers and routes
- [ ] Review crate metadata and dependencies in `Cargo.toml`
- [ ] Update `.cloudopsworks/cloudopsworks-ci.yaml`
- [ ] Update `.cloudopsworks/vars/inputs-global.yaml`
- [ ] Configure exactly one target file per active environment
- [ ] Configure preview settings if needed
- [ ] Configure GitHub Pages docs (`pages`) and GoReleaser runners (`rust.goreleaser`) if needed
- [ ] Add required GitHub secrets and variables (include `GPG_PRIVATE_KEY` and `GPG_PASSPHRASE` if any GoReleaser job is enabled; add optional Homebrew, Chocolatey, or Apple signing secrets as needed)
- [ ] Run `cargo test`
- [ ] Open a PR and verify `pr-build.yml`
- [ ] Merge and verify the first environment deployment

---

## Notes

- `.omx/`, `.claude/`, `.opencode/`, and similar agent/tooling directories are intentionally ignored and are not part of the application template contract.
- The template is designed for CloudOps Works blueprint-backed automation; if you remove that integration, also prune the related workflows and `.cloudopsworks/` configuration.

---

### Native Azure and DigitalOcean deployments

**Existing applications:** Azure's new federated deployments are opt-in. Set
the GitHub Actions configuration variable `AZURE_NATIVE_DEPLOYMENTS=true` at
repository or organization scope, not just on a GitHub Environment, so the
initial unprivileged job can select the Azure path. Select `cloud: azure` and
a supported target in `inputs-global.yaml`. Without the variable, legacy Azure
GHCR and client-secret registry publication keep their original credentials;
Azure application, API and preview deployment do not run. DigitalOcean uses
its native path when `cloud: digitalocean` is selected and does not use OIDC.
Close outstanding previews with their original provider, opt-in setting, state backend,
namespace and credentials before changing any of them. A template rollback does not remove a preview.

**Patch upgrade for existing native Azure repositories:** Before running the upgraded
workflows, change the common deployment caller's
`id-token: none` to `write` in `.github/workflows/main-build.yml` and, when
publishing preview images, in `.github/workflows/pr-build.yml`. GitHub permissions
apply to the entire job, not to a provider step. Leave this permission disabled for
AWS, GCP and DigitalOcean. Never grant it to the untrusted PR build job itself.
Recheck these permissions after each template upgrade.

Custom callers of this template's reusable deployment or registry workflow must
pass `native_azure: true` and grant their Azure-only calling job
`permissions: {id-token: write}` **in addition to their other required
permissions**. Do not grant it to AWS/GCP callers or the untrusted PR build job.

Set one `cloud` and `cloud_type` in `.cloudopsworks/vars/inputs-global.yaml`, then copy the matching catalog from the [upgrade mapping below](#step-2--identify-the-deployment-type-for-each-environment-file)
to `.cloudopsworks/vars/inputs-<environment>.yaml` and replace its placeholders.
Only the Kubernetes deployment catalog is shared across clouds. The existing deployment and
preview jobs call the provider-specific Blueprint actions alongside AWS and GCP. Terragrunt
uses Terraform/OpenTofu to manage only application resources; provision
the selected target and its registry/state dependencies first.

The Azure and DigitalOcean target files already identify the cloud: put the
target settings at the root under their workload key, without an outer
`azure` or `digitalocean` key. Use existing resource names where possible;
the examples show optional ID alternatives. In the shared Kubernetes and
preview inputs, put settings directly under `azure`, `digitalocean` or `gcp`.
These examples require Blueprint v5.10.117 or later. Template workflows follow the
`v5.10` tag for both the checkout action and the Blueprint code, so new patches
on that line take effect without another template upgrade.

For Kubernetes secrets, use [Azure Key Vault](https://external-secrets.io/latest/provider/azure-key-vault/)
on AKS or [Google Secret Manager](https://external-secrets.io/latest/provider/google-secrets-manager/)
on GKE with the External Secrets Operator. Use an existing store backed by
a workload identity, or configure a namespaced store with an existing
federated service account where supported. Explicit mappings in
`inputs-KUBERNETES-ENV.yaml` keep payloads out of Terraform plans and state.
Previews can reuse a platform-owned `ClusterSecretStore` scoped to trusted
preview namespaces and preview-only secrets.

- **Images:** AKS, DOKS, Azure Container Apps, Azure Web App in `image` mode, and
  DigitalOcean App Platform use the published image digest, never `latest`. DOKS needs
  DOCR image pull access in the target namespace (including ephemeral preview namespaces).
  App Platform uses the connected account's DOCR and runs a service or worker, not a Function.
- **ZIPs and static builds:** Set the top-level `artifact_path` in the environment
  file to the prebuilt ZIP or static directory relative to the checkout root. For this language use Azure Web App in `image` mode;
  the Blueprint package module does not have a built-in runtime for it.
  Prepare Functions as a custom-handler ZIP with root-level `host.json`,
  the handler executable and function bindings. Static builds need
  `index.html` and dedicated Storage/Spaces;
  DigitalOcean Spaces does not configure CDN, DNS, or routing.
- **Build output:** The starter does not automatically produce an Azure Functions ZIP or a prebuilt static site. Configure your existing build to produce the selected archive or site directory before artifact collection.
- **Application APIs (AWS and Azure):** Enable `apis.enabled` in
  `.cloudopsworks/vars/inputs-global.yaml`. Both providers use the same
  [API list](.cloudopsworks/vars/apigw/apis-global.yaml) and environment
  files: [dev](.cloudopsworks/vars/apigw/apis-dev.yaml),
  [uat](.cloudopsworks/vars/apigw/apis-uat.yaml), and
  [prod](.cloudopsworks/vars/apigw/apis-prod.yaml). Add each `name` and
  `version` to the shared list. In every API-enabled environment, add a matching
  entry for each API under `apigw_definitions` for AWS or `azure_apim` for Azure.
  The deployment uses only the list for the selected cloud. Set each entry's
  `file_name` to a **stem relative to** the shared `api_files_dir`
  (default: `apifiles`), without a file extension. Keep AWS artifacts at the
  top of that directory (for example, `file_name: test` for
  `apifiles/test.yaml`). Azure reads specs from the checkout and can use
  `file_name: azure/test` for `apifiles/azure/test.yaml`.
  The commented `status/v1` examples show where to add a second API: enable it in
  the shared list and in the selected provider list for each API-enabled environment.
- **Provider settings:** AWS uses `mapping` and the existing AWS settings.
  For Azure, set `azure.resource_group` and `azure.api_management_name` once per
  environment to select an existing APIM service. Set optional defaults under
  `azure`: `service_url`, `subscription_required`, `required_product_ids`, and
  `policy_xml`. Set the same field directly on an `azure_apim` entry to replace
  its default for that API, including `subscription_required: false` or
  `required_product_ids: []`. Product IDs are read-only prerequisites. A
  default `policy_xml` is applied to each API separately, never to the service.
  Each API's `path` defaults to `name/version`; AWS `mapping` has no effect on
  it. Use a distinct route for each API/version. Adding a version does not
  create an APIM version set. The platform Terragrunt project owns the APIM
  service, global policies, products and product associations. If an application
  already manages a singleton Azure API, keep its existing configuration until the
  Terraform state handoff has been reviewed. The catalog uses the same backend
  and will not silently replace the old API.
- **Try the Azure samples in a test environment:** Fresh templates include
  [test.yaml](apifiles/azure/test.yaml) and [status.json](apifiles/azure/status.json).
  `tronador repos upgrade` preserves application-owned API files: in an existing
  repository, copy these two samples into `<api_files_dir>/azure/` yourself
  before enabling the demo. If the catalog files are missing too, copy
  `apis-global.yaml` and the desired `apis-<environment>.yaml` into
  `.cloudopsworks/vars/apigw/`. Do not overwrite production specs or singleton
  overlays. Select your existing APIM
  service by uncommenting the Azure catalog example in `apis-dev.yaml` (remove one
  leading `# ` from each example line). Leave the UAT/prod examples commented.
  Enable `status/v1` in both the shared list and
  the dev Azure list to publish both specs. Use an HTTPS `azure.service_url`
  that serves `/test` and `/status`, or temporarily set the following
  [mock-response policy](https://learn.microsoft.com/azure/api-management/mock-response-policy)
  under `azure:` to test both APIs without a backend:

  ```yaml
  policy_xml: |-
    <policies>
      <inbound>
        <base />
        <mock-response status-code="200" content-type="application/json" />
      </inbound>
      <backend><base /></backend>
      <outbound><base /></outbound>
      <on-error><base /></on-error>
    </policies>
  ```

  Use your gateway hostname to request `GET /test-apis/api/2.0/test`
  and `GET /status/v1/status`. Send your `Ocp-Apim-Subscription-Key` header
  when the API requires a key. To test an override, place `subscription_required: false`
  or a different `policy_xml` on the `status/v1` entry; the test API still
  inherits the shared settings. Remove the mock policy before configuring
  a real backend.
- **Previews:** Set `preview.enabled: true` and `preview.kubernetes: true` and
  configure `preview/inputs.yaml` and `preview/values.yaml` for the existing AKS
  or DOKS cluster. Previews use a PR-specific namespace and state. Do not enable
  native blue/green on these targets.
- **Unsupported on DigitalOcean:** Functions, API Gateway policies (including
  `apis.enabled: true`), and device testing. Do not select these routes.

**Environment credentials and state:** Use the protected GitHub deployment environment,
not committed inputs. In Azure, configure OIDC federation with `AZURE_CLIENT_ID`,
`AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, optional `AZURE_RESOURCE_GROUP`, and
`AZURE_REGISTRY_CLIENT_ID` for image publication. In DigitalOcean, use scoped
`DIGITALOCEAN_TOKEN` and (for DOCR publishing) `DIGITALOCEAN_REGISTRY_TOKEN`.
Set separately scoped `DO_STATE_ACCESS_KEY_ID`/`DO_STATE_SECRET_ACCESS_KEY` and,
only for Spaces uploads, `SPACES_ACCESS_KEY_ID`/`SPACES_SECRET_ACCESS_KEY`.

Set `DEPLOYMENT_STATE_CONF` in the same environment, without secrets:

```json
{"type":"azurerm","resource_group_name":"state-rg","storage_account_name":"examplestate","container_name":"tfstate"}
```

Or for DigitalOcean:

```json
{"type":"spaces","region":"nyc3","bucket":"example-dedicated-state"}
```

## Upgrading from the Template

Repositories derived from this template stay in sync with upstream releases using the
`tronador repos` command set. An agent asked to "upgrade", "update from template",
"sync with template", "apply template changes", or "bump template version" should use
these commands — never fetch or apply template changes manually.

### Available upgrade commands

| Command | When to use |
|---|---|
| `tronador repos upgrade` | **Default — patch upgrade.** Pulls the latest patch within the **same minor version**. No breaking changes. Use for routine maintenance. |
| `tronador repos upgrade major` | Pulls the latest release within the **same major version**. May include workflow-level changes. |
| `tronador repos upgrade master` | Pulls from the template's `master` branch tip. Use only when explicitly asked to track the latest unreleased template state. |
| `tronador repos upgrade develop` | Pulls from the template's `develop` branch. Use only for pre-release or preview upgrades. |
| `tronador repos available` | Lists the latest available patch and major versions without modifying anything. Run this first to see what is available. |

### Upgrade workflow for agents

1. Run `tronador repos available` to see the current and latest available versions.
2. Choose the appropriate command (default: `tronador repos upgrade` for a routine patch upgrade).
3. Review the diff — the upgrade overwrites `.github/workflows/` and selected `.cloudopsworks/` metadata; application source files are never touched.
4. Commit the result with: `chore: upgrade from <template-name> <old-version> → <new-version> +semver: patch`
5. Use `/cw-release` to create and merge the hotfix PR (see [Release Workflow — use `cw-release`](#release-workflow--use-cw-release)).

> **Note:** `Makefile`, `.github/`, `.cloudopsworks/labeler.yml`,
> and `.cloudopsworks/LICENSE` are owned by the template and will be overwritten on every upgrade.
> Do not edit these files manually in derived repositories.

---

## AI-assisted upgrade of `.cloudopsworks/vars` configuration files

This section is a machine-readable protocol for AI agents performing a seamless, non-destructive upgrade of all configuration files under `.cloudopsworks/vars/` when a new template version is released. Follow the steps below in order.

### Upgrade overview

The template version locked into this repository is recorded in `.cloudopsworks/_VERSION`. The canonical upstream source is the GitHub repository `cloudopsworks/rust-app-template`, pinned to the tag that matches the content of `_VERSION`.

An upgrade merges new keys, updated comments, and structural changes from the upstream template into local files **without overwriting values the operator has already set**.

---

### Step 1 — determine current and target versions

1. Read `.cloudopsworks/_VERSION` to get the **current locked version** (e.g., `v1.4.15`).
2. The **target version** is either supplied by the operator or is the latest release tag on `cloudopsworks/rust-app-template`.
3. Fetch any upstream file from GitHub using the pattern:
   ```
   https://raw.githubusercontent.com/cloudopsworks/rust-app-template/<version>/<path>
   ```
   Example:
   ```
   https://raw.githubusercontent.com/cloudopsworks/rust-app-template/v1.4.15/.cloudopsworks/vars/inputs-global.yaml
   ```

---

### Step 2 — identify the deployment type for each environment file

Each `inputs-<name>.yaml` file under `.cloudopsworks/vars/` maps to a specific upstream template. Determine the type using the following priority order:

**Priority 1 — `Agents:` header comment**

If the file contains an `# Agents:` line in its header block, read `cloud` and `cloud_type` directly from it:

```yaml
# Agents: cloud=aws ; cloud_type=lambda
```

Multiple valid combinations may be listed separated by `|`:

```yaml
# Agents: cloud=aws|gcp|azure|digitalocean ; cloud_type=kubernetes
```

**Priority 2 — fallback to `inputs-global.yaml`**

If no `# Agents:` line is present, read the active `cloud` and `cloud_type` values from `.cloudopsworks/vars/inputs-global.yaml` and apply the mapping table below.

**`cloud` / `cloud_type` → upstream template file:**

| `cloud`                  | `cloud_type`                   | Upstream template file         |
|--------------------------|--------------------------------|--------------------------------|
| `aws`                    | `eks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `azure`                  | `aks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `gcp`                    | `gke` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `aws`                    | `lambda`                       | `inputs-LAMBDA-ENV.yaml`       |
| `aws`                    | `beanstalk`                    | `inputs-BEANSTALK-ENV.yaml`    |
| `gcp`                    | `appengine`                    | `inputs-APPENGINE.yaml`        |
| `gcp`                    | `cloudrun`                     | `inputs-CLOUDRUN.yaml`         |
| `aws` / `gcp` / `azure`  | `none` or library mode         | `inputs-LIB-ENV.yaml`          |
| `digitalocean` | `doks` or `kubernetes` | `inputs-KUBERNETES-ENV.yaml` |
| `azure` | `webapp` | `inputs-AZURE-WEBAPP-ENV.yaml` |
| `azure` | `function` | `inputs-AZURE-FUNCTION-ENV.yaml` |
| `azure` | `containerapp` | `inputs-AZURE-CONTAINERAPP-ENV.yaml` |
| `azure` | `static` | `inputs-AZURE-STATIC-ENV.yaml` |
| `digitalocean` | `appplatform` | `inputs-DIGITALOCEAN-APPPLATFORM-ENV.yaml` |
| `digitalocean` | `static` | `inputs-DIGITALOCEAN-STATIC-ENV.yaml` |

`inputs-global.yaml` always maps to the upstream `inputs-global.yaml` regardless of cloud type.

---

### Step 3 — upgrade deployment target files

The deployment target files identified by the Step 2 mapping table — such as `inputs-KUBERNETES-ENV.yaml`, `inputs-LAMBDA-ENV.yaml`, `inputs-BEANSTALK-ENV.yaml`, `inputs-APPENGINE.yaml`, `inputs-CLOUDRUN.yaml`, `inputs-LIB-ENV.yaml`, and mobile equivalents such as `inputs-ANDROID-ENV.yaml` and `inputs-XCODE-ENV.yaml` — are **scaffolding templates**. They provide placeholder structures and documented examples, not finalized operator configuration.

**Do not merge these files. Overwrite them.**

Upgrade procedure for each deployment target file:

1. **Before overwriting** — inspect the local file and record any operator-configured values (keys that have been uncommented and set to non-placeholder values).
2. **Replace the file** — overwrite the local file entirely with the upstream template version.
3. **Re-apply operator values** — after overwriting, set each previously recorded operator-configured value at its corresponding key in the new file.
4. **Copy in absent files** — if a deployment target file is present in the upstream template but absent locally, copy it in from the upstream template as a new file.

---

### Step 4 — merge `inputs-global.yaml`

`inputs-global.yaml` requires special handling because it contains mandatory operator identity fields alongside a large body of optional commented-out sections.

Merge procedure:

1. **Retain the four mandatory identity fields** verbatim at the top of the file:
   ```yaml
   organization_name: "..."
   organization_unit: "..."
   environment_name: "..."
   repository_owner: "..."
   ```
2. **Retain `cloud` and `cloud_type`** exactly as the operator set them.
3. **For every optional commented-out section** in the upstream template, check the local file:
   - If the operator **has uncommented and configured it** — keep the operator's values; update only surrounding comment text if it changed upstream.
   - If the section **is still fully commented out locally** — replace the entire commented block with the upstream version, capturing any new fields or updated documentation within it.
4. **Append new optional sections** that appear in the upstream template but are entirely absent locally, in fully commented-out form, preserving their upstream position and comments.

---

### Step 5 — upgrade subdirectory files

Apply the merge rules from Step 4 to every file in the following subdirectories, matching each local file to its corresponding upstream file at the same relative path:

- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`
- `.cloudopsworks/vars/apigw/apis-global.yaml`
- `.cloudopsworks/vars/apigw/apis-dev.yaml`
- `.cloudopsworks/vars/apigw/apis-uat.yaml`
- `.cloudopsworks/vars/apigw/apis-prod.yaml`
- `.cloudopsworks/vars/helm/values-dev.yaml`
- `.cloudopsworks/vars/helm/values-uat.yaml`
- `.cloudopsworks/vars/helm/values-prod.yaml`

---

### Step 6 — verify the protected `_VERSION` marker

Do not write `.cloudopsworks/_VERSION` during a manual downstream merge. It is a protected template-generation marker and may change only through the repository's verified, authorized template-upgrade owner (for example `tronador repos upgrade`). After all merges are verified, confirm the authorized upgrade recorded the expected template version; otherwise leave the marker unchanged and report the mismatch.

---

### Upgrade invariants

An agent performing this upgrade must **never**:

- Overwrite a field the operator has explicitly set to a non-placeholder value.
- Remove a commented-out operator value without first reporting it.
- Change the YAML structure of any active (uncommented) operator section.
- Alter a file's opening description comment (`# This file contains...`) unless the upstream version changed it.
- Modify `.cloudopsworks/cloudopsworks-ci.yaml`, `gitversion_*.yaml`, or any file under `.github/workflows/` as part of a vars upgrade — those follow their own upgrade path.
- Hand-edit or stage `_VERSION`; only the verified, authorized template-upgrade owner may change it after the file merges are complete.

---

### Conflict resolution

When a merge cannot be resolved automatically (for example, the upstream template restructured a section that the operator has customized):

1. Emit a diff showing both the upstream template block and the local operator block side by side.
2. Pause and present the conflict to the operator, asking which version to keep or whether a manual merge is needed.
3. Never silently choose one side.

---

## Release Workflow — use `cw-release`

All releases **must** be performed using the `cw-release` skill from the CloudOps Works skill set. Do **not** create release branches, hotfix branches, version tags, or release PRs manually — the skill owns the full GitFlow-aware release lifecycle for this repository.

**Template source only:** When GitHub confirms the repository is the canonical
`cloudopsworks/rust-app-template` template and `.cloudopsworks/gitversion.yaml`
is absent from the checkout, index and primary branch, release the template from
a feature branch based on `master`, using GitVersion defaults. Do not install a
preset just to release the template. For a patch, the branch calculation and
Tronador marker/tag previews must agree on the next patch after the last stable
release. After the PR merges, operator publication is permitted only if repository
Actions are disabled, no effective rules require checks, and no CI publisher owns
the release. If any condition changes, recheck release ownership before tagging.

This exception does not apply to generated applications or forks: select the
appropriate GitVersion preset there. It does not change their CI or their
`_VERSION` upgrade marker.

### When to invoke `cw-release`

Use it whenever you are asked to:
- Release, ship, or publish a new version (patch, minor, or major)
- Create a hotfix or patch release
- Create a release branch or feature-merge PR
- Tag and publish a version

### How to run it

In Claude Code (CLI, IDE extension, or web):

```
/cw-release
```

### What the skill does

1. Verifies the active GitVersion flow, or the canonical template-source exception above.
2. Reads the repo-local release policy from `.cloudopsworks/cloudopsworks-ci.yaml`.
3. Drives the shared `tronador` CLI / `gh` release path end-to-end.
4. Creates the correct branch, PR, tag, and GitHub Release in the right sequence.

> **Do not** run `git tag`, `gh release create`, or `tronador versions tag --publish` directly. Always let `cw-release` orchestrate these steps to keep version history and CI consistent.
