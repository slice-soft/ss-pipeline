# ss-pipeline — Reusable GitHub Actions Workflows

A collection of reusable GitHub Actions workflows for automating CI/CD, code analysis, Docker image builds, and release management across all SliceSoft repositories.

---

## Available Workflows

### `ci-go.yml` — Go CI

Runs tests, static analysis, and build for Go projects.

**Inputs**
- `go-version` (string, optional) — Go version to use. Default: `"1.21"`
- `go-versions` (string, optional) — JSON list of versions to test as a matrix, e.g. `'["1.26.0", "stable"]'`. Overrides `go-version`.
- `max-go-directive` (string, optional) — highest `major.minor` the `go` directive in `go.mod` may declare, e.g. `"1.26"`. When set, the job fails if a dependency raised the directive, and runs with `GOTOOLCHAIN=local` so the version under test is the one installed (without it Go silently downloads the toolchain `go.mod` asks for).

**Steps:** go directive check (optional) → Go setup with cache → `go mod download` → `go vet` → `go test` with coverage → `go build`. Coverage is uploaded from the first version of the matrix.

```yaml
jobs:
  ci:
    uses: slice-soft/ss-pipeline/.github/workflows/ci-go.yml@v0
    with:
      go-version: "1.21"
```

Library that promises a minimum Go version — test the minimum and the latest release:

```yaml
jobs:
  ci:
    uses: slice-soft/ss-pipeline/.github/workflows/ci-go.yml@v0
    with:
      go-versions: '["1.26.0", "stable"]'
      max-go-directive: "1.26"
```

---

### `ci-node.yml` — Node.js CI

Runs tests, linting, and build for Node.js projects.

**Inputs**
- `node-version` (string, optional) — Node.js version to use. Default: `"22"`

**Steps:** Node.js setup → smart `node_modules` cache → install → test → lint → build

```yaml
jobs:
  ci:
    uses: slice-soft/ss-pipeline/.github/workflows/ci-node.yml@v0
    with:
      node-version: "22"
```

---

### `build-node.yml` — Node.js Build + Artifact

Checkout, `npm ci`, build, and upload artifact for downstream jobs.

**Inputs**
- `node-version` — Node.js version
- `build-command` — Build command. Default: `npm run build`
- `artifact-name` (required) — Name of the uploaded artifact
- `artifact-path` — Path to upload. Default: `dist/`
- `version` — Injected as `VERSION` env var
- `retention-days` — Artifact retention days

```yaml
jobs:
  build:
    uses: slice-soft/ss-pipeline/.github/workflows/build-node.yml@v0
    with:
      artifact-name: my-dist
      version: ${{ needs.release.outputs.tag_name }}
```

---

### `validate-pr.yml` — PR Label Validation

Validates that PRs have a semver label before merging.

**Required:** at least one of `patch`, `minor`, `major` must be present.

```yaml
jobs:
  validate:
    uses: slice-soft/ss-pipeline/.github/workflows/validate-pr.yml@v0
```

---

### `create-release.yml` — Automated Release

Generates a CHANGELOG from Conventional Commits, creates a version tag, and publishes a GitHub Release using `release-please`.

```yaml
permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    uses: slice-soft/ss-pipeline/.github/workflows/create-release.yml@v0
```

`create-release.yml` now supports two modes:

- `release_strategy: stable` keeps the current behavior and reads `release-please-config.json` plus `.release-please-manifest.json`.
- `release_strategy: rc` expects the caller workflow to run on both `release` and `main`. It reads `release-please-config.rc.json` plus `.release-please-manifest.rc.json` on `release`, and falls back to the stable files on `main`.

After a promotion, `release` is fast-forwarded to `main` and carries the new
stable manifest, but the rc manifest still holds the old prereleases; release-please
would then keep counting from them (`2.0.0-rc.4` after the `2.0.0` stable). So on
the `release` branch the workflow first compares both manifests. When a package's
rc version is not newer than its stable version it **skips release-please for that
run** and opens (or updates) a `chore(release): sync rc manifest with the stable
versions` PR against `release`. Merge it and the next rc builds on the stable
(`2.0.0` + `feat` → `2.1.0-rc.1`). Turn it off with `sync_rc_manifest: false`;
the `rc_manifest_stale` output tells callers that a sync PR was opened instead of
releasing.

**Back-merge after a stable release.** When a stable release is created on `main`
(rc strategy), the workflow opens (or updates) one `chore(release): merge main back
into release` PR from `chore/merge-main-into-release` into `release`. The branch
starts at `main`, merges `release` in when `release` has commits of its own (if they
conflict, the PR says so and you resolve them there), and moves stale rc manifest
entries to their stable version in the same PR. So after a promotion there is a
single PR to merge, and the sync PR above only shows up as a fallback (for example
when something else lands on `release` first). **Merge it with a merge commit, not
squash**: a squash drops the shared history and release-please on `release` would
miss the stable tag. Turn it off with `back_merge_release: false`; the
`back_merge_pr` output holds the PR URL. Like the sync PR it is opened with
`GITHUB_TOKEN`, so no checks run on it.

Example opt-in for RC repositories:

```yaml
on:
  push:
    branches:
      - main
      - release

jobs:
  release:
    uses: slice-soft/ss-pipeline/.github/workflows/create-release.yml@v0
    with:
      release_strategy: rc
    secrets: inherit
```

---

### `close-issues-on-release.yml` — Close Issues When a PR Lands on `release`

GitHub only honours closing keywords (`Closes #12`, `Fixes #12`, `Resolves #12`)
for PRs merged into the default branch, so in the rc flow issues fixed on
`release` stay open until a promotion reaches `main`. Call this workflow on every
push to `release`: it finds the merged PR behind the pushed commit, reads the
closing keywords in its body and closes those issues with a comment naming the PR
(the fix ships in the next rc). Only issues of the same repository are closed;
other repos, closed issues and PRs are skipped, and a missing permission only
warns. The `closed_issues` output lists what was closed.

It is a separate workflow because it needs `issues: write`; adding that to
`create-release.yml` would break callers that grant narrower explicit permissions.

```yaml
jobs:
  close-issues:
    if: github.ref_name == 'release'
    permissions:
      contents: read
      issues: write
      pull-requests: read
    uses: slice-soft/ss-pipeline/.github/workflows/close-issues-on-release.yml@v0
```

---

### `promote-release.yml` — Promote RC to Stable

Opens a PR from `release` to `main` using the latest `*-rc.N` tag merged in the release branch.

```yaml
jobs:
  promote:
    uses: slice-soft/ss-pipeline/.github/workflows/promote-release.yml@v0
    with:
      confirm: true
    secrets: inherit
```

---

### `validate-release-source.yml` — Require `release -> main`

Fails PR validation when a repository with RC flow receives a pull request into `main` from any branch other than `release`.

```yaml
jobs:
  release-source:
    name: release-source
    uses: slice-soft/ss-pipeline/.github/workflows/validate-release-source.yml@v0
```

---

### `deploy-cdn-cloudflare.yml` — CDN Deploy to Cloudflare R2

Downloads an artifact and syncs it to a Cloudflare R2 bucket. Supports versioned (`v{version}/`) and `latest/` paths.

**Inputs**
- `artifact-name` (required) — Artifact to download and deploy
- `destination-prefix` — R2 path prefix (e.g. `design-system/`)
- `version` — Version string (with or without `v`)
- `upload-latest` — Also sync to `latest/`. Default: `true`

**Secrets required:** `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_ENDPOINT`, `R2_BUCKET`, `CDN_BASE_URL`

```yaml
jobs:
  deploy:
    uses: slice-soft/ss-pipeline/.github/workflows/deploy-cdn-cloudflare.yml@v0
    with:
      artifact-name: cdn-dist
      destination-prefix: design-system/
      version: ${{ needs.release.outputs.tag_name }}
    secrets: inherit
```

---

### `worker-deploy.yml` — Cloudflare Worker Deploy

Installs dependencies and runs `wrangler deploy` with `cloudflare/wrangler-action`. The Worker's `wrangler.toml` declares its name, bindings and routes; a route with `custom_domain = true` creates its DNS record. Shared resources (zones, D1) stay in the `ss-infra-*` Terraform repos.

**Inputs**
- `wrangler-environment` — `[env.<name>]` to deploy (e.g. `production`). Default: top-level config
- `working-directory` — Directory with `package.json` and `wrangler.toml`. Default: `.`
- `node-version` — Default: `22`

**Secrets required:** `CLOUDFLARE_API_TOKEN` (Workers Scripts edit, plus Workers Routes when binding a domain), `CLOUDFLARE_ACCOUNT_ID`

```yaml
jobs:
  deploy:
    uses: slice-soft/ss-pipeline/.github/workflows/worker-deploy.yml@v0
    with:
      wrangler-environment: production
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

---

### `search-console-sitemap.yml` — Submit a Sitemap to Google Search Console

Submits one sitemap to a Search Console property as the `seo-bot` service account (Google Cloud project `slicesoft`). It signs in through Workload Identity Federation, so no key is stored; the pool only accepts repositories of the `slice-soft` org. Run it as a job after the deploy, on `main` only.

**Inputs**
- `property` — `sc-domain:<domain>` for a domain property, or the URL-prefix property
- `sitemap-url` — Full URL of the sitemap

**Requires:** the org variables `GCP_WIF_PROVIDER` and `GCP_SEO_SA`, `id-token: write` on the calling job, and `seo-bot` as an owner of the property.

```yaml
jobs:
  sitemap:
    needs: deploy
    if: github.ref == 'refs/heads/main'
    permissions:
      id-token: write
    uses: slice-soft/ss-pipeline/.github/workflows/search-console-sitemap.yml@v0
    with:
      property: sc-domain:abeki.studio
      sitemap-url: https://abeki.studio/sitemap-index.xml
```

---

### `discord-issue-notify.yml` — Post Issues to Discord

Posts new issues to Discord channels through incoming webhooks. The calling repo decides the routing: each label maps to the name of an org secret that holds a webhook URL (`DISCORD_WH_<KEY>`, created by `ss-discord-iac` and shared per repo by `ss-github-iac`). The workflow hard-codes no channel, server or label.

**Inputs**
- `routes` — One `label=SECRET_NAME` per line (labels are case-insensitive)
- `default-route` — Secret for opened issues with no routed label (default: empty, do not post)
- `thread-prefix` — Post title prefix, e.g. `[keel]` (default: `[<repo name>]`)
- `channel-type` — `forum` (one post per issue) or `text` (default: `forum`)
- `include-body` / `body-max-chars` — Add a body excerpt (default: `false` / `300`)
- `applied-tags` — Forum tags, one `label=TAG_ID` per line (optional)
- `username` / `avatar-url` — How the message is signed (default: `GitHub Issues` / webhook default)
- `labeled-grace-seconds` — Labels added this soon after creation are left to the `opened` run (default: `60`)

**Posting rules:** on `opened`, once per destination of the issue's labels (or `default-route`); on `labeled`, the new label's destination, unless another label on the issue already sends it there. Mentions are disabled, issue text is never interpolated into a script, and each job sees only the one secret it posts to.

**Requires:** `secrets: inherit`, and the repo listed for each secret in `ss-github-iac` (`discord_webhooks.tf`).

```yaml
on:
  issues:
    types: [opened, labeled]
jobs:
  notify:
    uses: slice-soft/ss-pipeline/.github/workflows/discord-issue-notify.yml@v0
    with:
      routes: |
        RFC=DISCORD_WH_RFCS
        bug=DISCORD_WH_KEEL_HELP
        question=DISCORD_WH_KEEL_HELP
      thread-prefix: "[keel]"
    secrets: inherit
```

---

### `analyze-code.yml` — Code Analysis

Uses GitHub Linguist to analyze the languages present in the repository and uploads a report artifact.

**Inputs**
- `workdir` (string, optional) — Working directory. Default: `"."`

---

### `build-docker.yml` — Docker Build & Push

Builds and publishes a Docker image to GitHub Container Registry.

**Inputs**
- `workdir` (required) — Working directory
- `dockerfile` (required) — Dockerfile path
- `image_name` (required) — Docker image name
- `version` (required) — Version tag for the image

**Secrets:** `SSH_PRIVATE_KEY` (required for private repo access during build)

---

### `tf-docs.yml` — Terraform Module Docs + PR

Generates Terraform module documentation with `terraform-docs`, injects the output between `<!-- BEGIN_TF_DOCS -->` and `<!-- END_TF_DOCS -->`, and opens a PR against `main` instead of pushing directly.

**Inputs**
- `module-paths` — Newline-separated list of module directories. Default: `.`
- `output-file` — README file name inside each module. Default: `README.md`
- `require-markers` — Fails if an existing README does not contain the TF docs markers. Default: `true`
- `branch` — Optional PR branch name. If omitted, an ephemeral branch is generated.

**Secret required:** `token` with `contents` and `pull-requests` write permissions on the target repo.

```yaml
jobs:
  docs:
    uses: slice-soft/ss-pipeline/.github/workflows/tf-docs.yml@v0
    with:
      module-paths: |
        .
        modules/network
    secrets:
      token: ${{ secrets.GITHUB_TOKEN }}
```

Expected README placeholder in each module:

```md
<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->
```

This workflow runs step by step inside the reusable workflow, uses `terraform-docs/gh-actions@v1.4.1` in `inject` mode, and opens a PR only when documentation changes are detected.

---

### `publish-godot-asset-store.yml` — Godot Asset Store Packaging

Prepares each released Godot addon for the [Godot Asset Store](https://store.godotengine.org). The store has no upload API yet, so the workflow does everything except the upload: for every addon in the release-please manifest whose release exists and is stable (no prerelease, no `-` in the version), it builds `<name>-v<version>-asset-store.zip` with the store's `addons/<name>/...` layout, attaches it to the release, and opens an issue `Publish <name> <version> on the Godot Asset Store` with the upload steps and the changelog. Idempotent: an attached zip is not uploaded again and an existing issue (open or closed) is not duplicated.

**Inputs**
- `manifest-file` — release-please manifest to read addon paths and versions from. Default: `.release-please-manifest.json`
- `include-root-docs` — Newline-separated repository-root files copied into `addons/<name>/` in the zip (e.g. `LICENSE`, `README.md`). Default: `""`
- `mode` — Only `manual` is supported today; any other value fails. A future API upload will be another mode here, with no change in caller repos. Default: `manual`

**Permissions:** `contents: write`, `issues: write` (only `GITHUB_TOKEN`).

```yaml
jobs:
  asset-store:
    needs: [release, release-addons]
    if: needs.release.outputs.releases_created == 'true' && needs.release.outputs.release_channel != 'rc'
    uses: slice-soft/ss-pipeline/.github/workflows/publish-godot-asset-store.yml@v0
    secrets: inherit
    with:
      include-root-docs: |
        LICENSE
        README.md
```

---

### `publish-itch.yml` — Publish to itch.io

Uploads a folder of the repository to an [itch.io](https://itch.io) project with [butler](https://itch.io/docs/butler/), itch.io's command-line tool. It does not build or export anything, so today it fits plain web builds (HTML, CSS, JavaScript).

**Inputs**
- `directory` — Folder to upload. It must be inside the repository and not its root. Required
- `target` — itch.io project as `account/game`. Required
- `channel` — itch.io channel. A name containing `html` requires an `index.html` in the folder. Default: `html5`
- `version` — Version shown on itch.io. Default: short commit SHA

**Secrets:** `BUTLER_API_KEY` — itch.io API key of the account that owns the project.

**By hand on itch.io:** create the project page with "Kind of project" set to HTML before the first run, and tick "This file will be played in the browser" on the channel after it. butler cannot set either.

```yaml
jobs:
  itch:
    uses: slice-soft/ss-pipeline/.github/workflows/publish-itch.yml@v0
    with:
      directory: prototype
      target: my-account/my-game
    secrets:
      BUTLER_API_KEY: ${{ secrets.BUTLER_API_KEY }}
```

---

## Requirements per workflow

| Workflow | Requirement |
|---|---|
| `ci-go.yml` | `go.mod` present, standard Go tests |
| `ci-node.yml` | `package.json` + `package-lock.json` |
| `build-node.yml` | `package.json` + `package-lock.json` |
| `create-release.yml` | Conventional Commits, write permissions |
| `deploy-cdn-cloudflare.yml` | R2 secrets configured, artifact uploaded |
| `build-docker.yml` | Dockerfile, GitHub Container Registry configured |
| `tf-docs.yml` | Terraform module directories, `README.md` marker block for injection-only updates |
| `publish-godot-asset-store.yml` | release-please manifest with addon paths, stable GitHub Releases tagged `<name>-v<version>`, Issues enabled |
| `publish-itch.yml` | `BUTLER_API_KEY` secret, itch.io project page already created, folder with an `index.html` for browser games |
| `search-console-sitemap.yml` | Org variables `GCP_WIF_PROVIDER`, `GCP_SEO_SA`; `id-token: write` on the calling job; `seo-bot` owns the property |
| `discord-issue-notify.yml` | `secrets: inherit`; repo allowed to read each routed `DISCORD_WH_*` secret (`ss-github-iac`) |

---

## Repository Permissions

Ensure your repository has the correct settings under `Settings > Actions > General`:

- Actions permissions: **Allow all actions and reusable workflows**
- Workflow permissions: **Read and write permissions**

---

## Commit Conventions

All SliceSoft repos follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: new feature        → MINOR
fix: bug fix             → PATCH
feat!: breaking change   → MAJOR
docs: documentation
refactor: refactoring
chore: tooling / config
ci: CI/CD changes
```

## Semver PR Labels

The `validate-pr.yml` workflow requires one of:

| Label | Meaning | Version impact |
|---|---|---|
| `patch` | Bug fix or small improvement | 1.0.**x** |
| `minor` | New non-breaking feature | 1.**x**.0 |
| `major` | Breaking change | **x**.0.0 |

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for repository-specific rules.
The base workflow, commit conventions, and community standards live in [ss-community](https://github.com/slice-soft/ss-community/blob/main/CONTRIBUTING.md).

## Community

- 💬 **Questions and chat:** [SliceSoft Discord](https://discord.gg/JTTXyX5cEQ)
- 🐛 **Bugs and ideas:** [open an issue](https://github.com/slice-soft/ss-pipeline/issues/new)
- 📜 **Governance:** the rules for every SliceSoft project live in [ss-community](https://github.com/slice-soft/ss-community). Key documents:

| Document | |
|---|---|
| [CONTRIBUTING.md](https://github.com/slice-soft/ss-community/blob/main/CONTRIBUTING.md) | Workflow, commit conventions, and PR guidelines |
| [GOVERNANCE.md](https://github.com/slice-soft/ss-community/blob/main/GOVERNANCE.md) | Decision-making, roles, and release process |
| [CODE_OF_CONDUCT.md](https://github.com/slice-soft/ss-community/blob/main/CODE_OF_CONDUCT.md) | Community standards |
| [SECURITY.md](https://github.com/slice-soft/ss-community/blob/main/SECURITY.md) | How to report vulnerabilities |

---

SliceSoft — Colombia 💙
