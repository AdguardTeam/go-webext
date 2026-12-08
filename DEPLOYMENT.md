# Deployment

`go-webext` is a stateless CLI tool distributed as a Go module. There is no
server or infrastructure to deploy. "Deployment" means publishing a new version
that users can install via `go install`.

The package is developed in the private repository
`AdGuardSoftwareLimited/ext-go-webext` and mirrored to the public repository
`AdguardTeam/go-webext`. The Go module path
(`github.com/adguardteam/go-webext`) points to the public mirror so that
`go install` works for external consumers. From this change onward the private
release of record in this repository is new (forward-only); the public release
on the mirror continues as before, now gated by the `github-release` approval.

## Table of Contents

- [CI/CD Workflows](#cicd-workflows)
  - [Build (`build.yml`)](#build-buildyml)
  - [Mirror (`mirror.yml`)](#mirror-mirroryml)
  - [Prepare Release (`prepare-release.yml`)](#prepare-release-prepare-releaseyml)
  - [Publish Release (`publish-release.yml`)](#publish-release-publish-releaseyml)
  - [Cleanup Merged Branch](#cleanup-merged-branch-cleanup-merged-branchyml)
- [Release Process](#release-process)
  - [Step-by-Step](#step-by-step)
  - [Pipeline Stages](#pipeline-stages)
- [Notifications](#notifications)
- [Environment Variables](#environment-variables)
- [Troubleshooting](#troubleshooting)

## CI/CD Workflows

All workflows live in `.github/workflows/`.

### Build (`build.yml`)

Runs on every pull request and push to `master`.

| Trigger | Purpose |
|---|---|
| `pull_request` | Lint, test, and verify build on PRs |
| `push` to `master` | Lint, test, and verify build on merge |

Jobs (run in parallel):

| Job | Purpose |
|---|---|
| `test` | Run tests via Docker (`docker build --target test-output`) |
| `lint` | Run linters via Docker (`docker build --target lint-output`) |
| `build` | Verify the binary compiles via Docker (`docker build --target build-output`) |

The binary is not published by this workflow — it is only compiled to catch
build breaks early.

### Mirror (`mirror.yml`)

Mirrors code from the private repo to the public mirror
(`AdguardTeam/go-webext`) on every push to `master`, using the shared
`mirror.yml` workflow from `AdGuardSoftwareLimited/actions`. It pushes
branches and notes only: release tags are pushed by the post-approval `mirror`
job in `publish-release.yml`.

### Prepare Release (`prepare-release.yml`)

Manually triggered workflow that opens a release pull request.
A manual run shows the requested tag in the Actions run list (for example,
`Prepare release v0.5.0`).

| Trigger | Purpose |
|---|---|
| `workflow_dispatch` | Manual trigger with tag input (e.g., `v0.5.0`) |

Calls the shared `create-release-pr.yml` workflow from
`AdGuardSoftwareLimited/actions` which:

1. Validates the tag and resolves version metadata via
   `version-metadata.yml`
2. Patches `CHANGELOG.md` — resets `[Unreleased]`, creates a new version
   section with previously-unreleased entries, updates reference links
3. Commits the changelog on a `release-bump/v{version}` branch
4. Opens a PR (attributed to the Octopass app via Octopass token)

**No tags are created by this workflow** — it only opens a PR.

### Publish Release (`publish-release.yml`)

Automatically triggered when a release PR is merged, or manually for
re-runs. Handles tagging, testing, mirroring, release creation, and
notification in a single workflow.

| Trigger | Purpose |
|---|---|
| `pull_request: [closed]` | Auto-fires when a release PR is merged |
| `workflow_dispatch` with ref input | Manual re-run of failed release |

Jobs (`tag` → `test` are serial; `gh-release` runs before the
`approve-release` hold; `mirror` and `release-public` run only after the
approval):

| Job | Runner | Purpose |
|---|---|---|
| `tag` | `team-extensions` (shared workflow) | Parse CHANGELOG, create `v{version}` tag |
| `test` | `team-extensions` | Lint, test, and build via Docker (only on merged release-bump PRs or manual dispatch) |
| `gh-release` | `team-extensions` (shared workflow) | Create the assetless GitHub Release of record in this repository |
| `approve-release` | `team-extensions` | Hold the public side until an extensions-team reviewer approves the deployment in the `github-release` environment |
| `mirror` | `team-extensions` (shared workflow) | Mirror the tag to the public repo (after the approval) |
| `release-public` | `team-extensions` (shared workflow) | Create the assetless public GitHub Release (after the mirror and the private release) |
| `notify` | `team-extensions` (shared action) | Slack notification of success or failure |

There is no npm publish step — `go-webext` is a Go module. Consumers install
it via `go install github.com/adguardteam/go-webext@v{version}`.

### Cleanup Merged Branch (`cleanup-merged-branch.yml`)

- **Trigger**: `pull_request: [closed]`; the callee deletes only merged heads.
- **Callee**: `AdGuardSoftwareLimited/ext-shared-actions/.github/workflows/delete-merged-branch.yml@master`.
- **Permissions**: workflow-level `contents: read`, job-level `contents: write`.
- **Behavior**: deletes the merged PR head branch unless it matches the callee
  default keep-list `(release|hotfix|master$)`, skips fork heads, and refuses to
  delete a branch that moved past the merged head. `delete_branch_on_merge`
  stays `false`.

## Release Process

### Step-by-Step

| # | Who | Action |
|---|-----|--------|
| 1 | Developer | Go to **Actions → Prepare release → Run workflow**, enter tag (e.g., `v0.5.0`) |
| 2 | CI | Opens PR: `release-bump/v0.5.0` → `master` with finalized `CHANGELOG.md` |
| 3 | Reviewer | Review the PR body (shows changelog section), approve, merge |
| 4 | CI | `publish-release.yml` auto-fires: creates tag `v0.5.0` → lint → test + build → private release → waits for an extensions-team approval on the `github-release` environment → mirror + public release → Slack. A rejected approval cancels the public side and keeps the private release |
| 5 | Developer | Verify the version is installable: `go install github.com/adguardteam/go-webext@v0.5.0` |
<!-- markdownlint-disable MD029 -->

### Pipeline Stages

```text
Prepare release (manual)
     │
     ▼
  PR opens (CHANGELOG finalized)
     │
     ▼
  Merge PR
     │
     ▼
  Publish release (auto)
     │
     ▼
  tag → test → gh-release → approve-release (extensions-team approval)
         → mirror → release-public → notify
```
<!-- markdownlint-enable MD029 -->

## Notifications

The `notify` job posts the release outcome to Slack via the shared
`AdGuardSoftwareLimited/actions/actions/slack` action. Releases are
forward-only: the private release appeared with the first release after the
change; older versions are not backfilled.

| Parameter | Value |
|---|---|
| **Channel** | `#adguard-extension-vcs` |
| **Product name** | `@adguard/go-webext` |
| **Success message** | `:white_check_mark: … released` (`color=good`) |
| **Failure message** | `:x: … release failed (build: …, approval: …, private release: …, mirror: …, release: …)` (`color=danger`) |

A failed `tag` is also reported, with an `unknown` version. A skipped `tag`
(for example, a non-release PR close) stays silent. The job runs on failure or
skip but not when the run is cancelled. Slack notification failures are
non-blocking — the release continues even if Slack is unreachable.

## Environment Variables

This tool requires store API credentials at **runtime** (not at release time).
See the [README.md](README.md#environment-variables) for the full list of
environment variables for Chrome, Firefox, and Edge stores.

## Troubleshooting

**Release pipeline fails with "No released version found in
CHANGELOG.md"**

The `publish-release.yml` workflow expects `CHANGELOG.md` to follow
keepachangelog format with bracket version headings
(`## [X.Y.Z] - date`). Ensure the latest version heading matches this
format.

**Tag creation fails**

Check that `CHANGELOG.md` has a `## [Unreleased]` section at the top.
The `create-release-pr` workflow requires this to finalize the
changelog.

**Re-running a failed release**

If `publish-release.yml` fails after the tag was created, go to
**Actions → Publish release → Run workflow** and enter the ref (e.g.,
`v0.5.0` or a commit SHA). This manually triggers the release pipeline.
