# Branch Protection & Release Modes Guide

[← Back to DEPLOYMENT.md](../DEPLOYMENT.md) | [Tokens & Secrets Guide →](./github-tokens.md)

This guide covers how to configure **GitHub Branch Protection / Rulesets** so automated releases succeed on protected branches, how to pick a **release mode**, and how to run **manual releases**.

---

## 1. Setting Up Branch Protection with Release Bypass

When `RELEASE_MODE` is `in-place` (default) or `git-flow`, the `release` job pushes version commits and git tags directly to `master` (and `develop` in `git-flow`). If `master` requires Pull Requests, the default `GITHUB_TOKEN` will be rejected with `GH006: Protected branch update failed`.

### Step 1.1 — Create `RELEASE_GIT_TOKEN` First

Follow [docs/github-tokens.md §2](./github-tokens.md#2-generating-release_git_token-for-protected-branches) to generate a Fine-Grained PAT (`Contents: Read and write`) and save it as Repository Secret `RELEASE_GIT_TOKEN`.

### Step 1.2 — Create a Branch Ruleset (Recommended Over Classic Branch Protection)

1. Open your GitHub repository → **Settings**.
2. In the left sidebar, click **Rules → Rulesets**.
3. Click **New ruleset** → **New branch ruleset**.
4. Configure the ruleset:
   - **Ruleset Name:** `Protect master`
   - **Enforcement status:** `Active`
5. Under **Bypass list**, click **+ Add bypass**:
   - Add the **Repository admin** role (or the specific Team / GitHub App whose token you stored in `RELEASE_GIT_TOKEN`).
   - Set bypass mode to **Always allow**.
   - *(Note: If you use a personal Fine-Grained PAT from an account that is a Repository Admin, adding **Repository admin** allows that token to push release commits directly while normal developers still go through PRs.)*
6. Under **Target branches**, click **Add target** → **Include default branch** (i.e. `master`).
7. Under **Branch rules**, enable the protections you want for humans:
   - **Restrict deletions**
   - **Require a pull request before merging** (e.g., 1 approval)
   - **Require status checks to pass** *(optional — add `Build & Docker` if you want PRs to pass CI before merging; note that path-filtered workflows only trigger when their app's files change)*
   - **Block force pushes**
8. Click **Create**.

### Optional: Protect Release Tags

To prevent accidental deletion or overwriting of version tags (`demo-server/v*`, `demo-platform/v*`):

1. Go to **Settings → Rules → Rulesets → New ruleset → New tag ruleset**.
2. Target pattern: `demo-server/v*` and `demo-platform/v*`.
3. Enable **Restrict deletions** and **Block force pushes**.
4. Add your release actor to the **Bypass list** (only needed if you ever re-create tags; normal tag creation does not need bypass unless **Restrict creations** is enabled).

---

## 2. How Versioning & Tagging Work

Each application versions independently inside this monorepo:

| App | Version Manifest | Initial Version | Git Tag Format |
| :--- | :--- | :--- | :--- |
| `demo-server` | `app/demo-server/build.gradle` (`version = '...'`) | `0.0.1-SNAPSHOT` | `demo-server/v0.0.1` |
| `demo-platform` | `app/demo-platform/package.json` + `package-lock.json` | `0.0.1-SNAPSHOT` | `demo-platform/v0.0.1` |

When a release runs with empty version inputs:
1. **Release version** = current version with `-SNAPSHOT` stripped (`0.0.1-SNAPSHOT` → `0.0.1`).
2. **Next snapshot** = patch incremented by 1 + `-SNAPSHOT` (`0.0.1` → `0.0.2-SNAPSHOT`).
3. **Duplicate tag guard:** If tag `<app>/v0.0.1` already exists on `origin`, the release job fails immediately before modifying git history.
4. **Loop protection:** Every bot commit ends with `[skip ci]` so pushing release commits does not re-trigger the `push` workflow.
5. **Monorepo race protection:** Both workflows declare the shared job-level concurrency group `release-${{ github.ref }}` (`cancel-in-progress: false`), so if a single commit touches both apps, their `release` jobs run sequentially without `non-fast-forward` push conflicts.

---

## 3. Option A — `in-place` Mode *(Default)*

Best for **trunk-based development** where everything merges into `master`.

### What Happens on Push to `master`

1. `docker-build` builds & tests the current `0.0.1-SNAPSHOT` code and pushes `ghcr.io/<owner>/<app>:0.0.1-SNAPSHOT-<sha>`.
2. `release` checks out the tip of `master` and creates two commits:
   - Commit 1: `release(<app>): version 0.0.1 [skip ci]` — tagged `<app>/v0.0.1`
   - Commit 2: `chore(<app>): update snapshot version to 0.0.2-SNAPSHOT [skip ci]`
3. `release` pushes `master` and tag `<app>/v0.0.1` in one `--atomic` push (either both land or neither does).
4. `docker-promote` re-tags `0.0.1-SNAPSHOT-<sha>` to `0.0.1` and `latest`.

### Resulting Git History

```text
* chore(demo-server): update snapshot version to 0.0.2-SNAPSHOT [skip ci]   (HEAD -> master)
* release(demo-server): version 0.0.1 [skip ci]                             (tag: demo-server/v0.0.1)
* feat: add health endpoint
```

No extra branches are required.

---

## 4. Option B — `git-flow` Mode

Best for teams keeping a persistent `develop` branch for active work and `master` strictly for released code.

### Step 4.1 — Create the `develop` Branch

```bash
git checkout master
git checkout -b develop
git push -u origin develop
```

### Step 4.2 — Update Workflow Configuration

In [`.github/workflows/demo-server.yml`](../.github/workflows/demo-server.yml) and/or [`.github/workflows/demo-platform.yml`](../.github/workflows/demo-platform.yml):

1. Change `RELEASE_MODE` in `env:`:
   ```yaml
   env:
     RELEASE_MODE: "git-flow"
     RELEASE_BRANCH: "master"
     DEVELOP_BRANCH: "develop"
   ```
2. Change the `on.push.branches` trigger if you want releases triggered on pushes to `develop` (or keep `workflow_dispatch` manual releases only):
   ```yaml
   on:
     push:
       branches: [develop]
   ```
3. Ensure your Ruleset bypass (Section 1) covers **both** `master` and `develop` if both are protected.

### What Happens in `git-flow` Mode

1. Cuts temporary branch `release/<app>/<version>` from `origin/develop`.
2. Stamps `<version>` into the manifest and commits on `release/<app>/<version>`.
3. Merges `--no-ff` into `master`, creates annotated tag `<app>/v<version>`, and pushes `master` + tag atomically.
4. Merges `--no-ff` back into `develop`, bumps manifest to `<next-patch>-SNAPSHOT`, pushes `develop`, and deletes `release/<app>/<version>`.

---

## 5. Option C — `none` Mode (CI-Only)

Use `RELEASE_MODE: "none"` if you want CI to build, test, and push `<version>-<short-sha>` images **without** writing git commits, creating tags, or promoting `:latest`.

- On Pull Requests, workflows automatically force `release-mode: none` and `push: false`.
- To make pushes to `master` CI-only by default (and only release when you click **Run workflow**), set `RELEASE_MODE: "none"` in the workflow `env:` block.

---

## 6. Manual Runs & Version Overrides

Use manual `workflow_dispatch` runs for minor/major version bumps (e.g., `0.0.5-SNAPSHOT` → `1.0.0`), hotfixes, or one-off CI builds.

### Via GitHub Web UI

1. Go to your repository → **Actions** tab.
2. In the left sidebar, click **`demo-server · CI / Release`** or **`demo-platform · CI / Release`**.
3. Click **Run workflow** (right side).
4. Fill in the inputs:
   - **Use workflow from:** `Branch: master` (or `develop` for `git-flow`)
   - **Release mode:** `in-place` | `git-flow` | `none`
   - **Explicit release version:** leave blank to strip `-SNAPSHOT`, or enter e.g. `1.0.0`
   - **Explicit next snapshot version:** leave blank for patch+1, or enter e.g. `1.1.0-SNAPSHOT`
   - **Skip unit tests:** `false` (check only for emergency builds)
   - **Skip the docker promote stage:** `false`
5. Click the green **Run workflow** button.

### Via GitHub CLI (`gh`)

```bash
# Promote demo-server to 1.0.0 and bump snapshot to 1.1.0-SNAPSHOT
gh workflow run demo-server.yml --ref master \
  -f release-mode=in-place \
  -f release-version=1.0.0 \
  -f next-snapshot-version=1.1.0-SNAPSHOT

# Release demo-platform using its current version (strip -SNAPSHOT)
gh workflow run demo-platform.yml --ref master -f release-mode=in-place

# CI-only image build without git release or :latest promote
gh workflow run demo-server.yml --ref master -f release-mode=none

# Watch the live run in your terminal
gh run watch
```

---

**Next:** [Deploy Released Containers to Servers / Kubernetes →](./target-deployment.md)
