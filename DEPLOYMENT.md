# Deployment & CI/CD Handbook

This is the master setup and operations guide for this repository's CI/CD pipelines (`demo-server` and `demo-platform`). Each major setup topic has its own dedicated step-by-step guide linked below.

## Documentation Map

| Guide | What You Will Configure |
| :--- | :--- |
| **[GitHub Tokens & Secrets](./docs/github-tokens.md)** | Generate Fine-Grained / Classic PATs, choose exact scopes, place them in GitHub Repository Secrets, and rotate them safely. |
| **[Container Registries (GHCR & Docker Hub)](./docs/github-registries.md)** | Enable & link GHCR packages, control Private vs. Public visibility, authenticate CI & servers, or switch to Docker Hub / private OCI registries. |
| **[Branch Protection & Release Modes](./docs/branch-protection-and-releases.md)** | Configure Rulesets / Branch Protection bypass rules, choose `in-place` vs. `git-flow` vs. `none`, and trigger automatic or manual releases. |
| **[Development & Release Conventions](./docs/conventions.md)** | Follow the team rules for branches, commits, pull requests, versioning, releases, and hotfixes. |
| **[Target Server Deployment & Notifications](./docs/target-deployment.md)** | Deploy released containers via Docker Compose or Kubernetes, roll back versions, and configure Slack/Discord/Teams webhook alerts (`NOTIFY_WEBHOOK`). |

---

## 1. End-to-End Setup Checklist

Follow these steps in order the first time you set up this repository on GitHub:

1. **Push the repository to GitHub** (see [Section 3](#3-initial-repository-push)).
2. **Enable Actions Read & Write permissions** in your repository settings (see [Section 4](#4-enable-github-actions-permissions)).
3. **Generate tokens and add Repository Secrets** — follow **[docs/github-tokens.md](./docs/github-tokens.md)**.
   - *Minimum setup (unprotected `master` + GHCR):* **0 secrets required** — `GITHUB_TOKEN` handles both GHCR and git pushes.
   - *Production setup (protected `master` + private GHCR pull on servers):* create `RELEASE_GIT_TOKEN` (for CI) and a read-only `GHCR_READ_TOKEN` (for deployment hosts).
4. **Configure your Container Registry** — follow **[docs/github-registries.md](./docs/github-registries.md)**.
5. **Configure Branch Protection & Release Mode** — follow **[docs/branch-protection-and-releases.md](./docs/branch-protection-and-releases.md)**.
6. **Verify your first pipeline run** (push a change or click **Run workflow**).
7. **Deploy the published images to your server / cluster** — follow **[docs/target-deployment.md](./docs/target-deployment.md)**.

---

## 2. Architecture & Pipeline Stages

This repository runs **direct, self-contained GitHub Actions workflows** (no external reusable `workflow_call` repo, no dynamic build-tool detection). Each app has its own workflow calling local composite actions under `.github/actions/`:

```text
.
├── .github/
│   ├── workflows/
│   │   ├── demo-server.yml              # Gradle / Spring Boot CI + Release
│   │   └── demo-platform.yml            # npm / Vite + React CI + Release
│   └── actions/
│       ├── gradle/                      # setup, version, build, version-bump
│       ├── npm/                         # setup, version, build, version-bump
│       ├── docker-build/                # Build & push CI image (<version>-<short-sha>)
│       ├── docker-promote/              # Re-tag & push CI image to <release-version> + latest
│       ├── release/                     # prepare, commit-release, commit-snapshot
│       └── post-process/                # Always-run job summary + optional webhook
├── app/
│   ├── demo-server/                     # Spring Boot 4 (Java 21, Gradle 9) + Dockerfile
│   └── demo-platform/                   # React 19 + Vite 8 (Node 24, npm) + Dockerfile + nginx.conf
├── DEPLOYMENT.md                        # This handbook
└── docs/
    ├── github-tokens.md                 # Token generation & secret placement
    ├── github-registries.md             # GHCR, Docker Hub & OCI registry setup
    ├── branch-protection-and-releases.md# Rulesets, release modes & manual runs
    ├── conventions.md                   # Branch, commit, versioning & release rules
    └── target-deployment.md             # Docker Compose, Kubernetes & webhooks
```

### Stage Flow

```text
initialization ──▶ docker-build ──▶ release ──▶ docker-promote ──▶ post (always)
```

| Stage | Purpose | Pull Request | Push to `master` / Manual |
| :--- | :--- | :---: | :---: |
| **`initialization`** | Resolves config, installs JDK/Node, reads app version, computes `<version>-<short-sha>`. | Yes | Yes |
| **`docker-build`** | Compiles, runs unit tests, uploads test reports, builds Docker image. | Build only (`push: false`) | Build & push CI image |
| **`release`** | Commits release version, creates `<app>/vX.Y.Z` tag, bumps manifest to next `-SNAPSHOT`. | Skipped | Runs (if `release-mode != none`) |
| **`docker-promote`** | Re-tags the exact CI image to `<released-version>` and `latest` without rebuilding. | Skipped | Runs (if `release-mode != none` & `skip-promote != true`) |
| **`post`** | Writes Job Summary and optionally POSTs to `NOTIFY_WEBHOOK`. | Always | Always |

---

## 3. Initial Repository Push

Create an empty repository on GitHub (do **not** initialize with README/license), then push your local `master` branch:

```bash
git remote add origin git@github.com:<ORG_OR_USER>/<REPO_NAME>.git
git push -u origin master
```

If you plan to use `git-flow` instead of the default `in-place` release mode, also create `develop` (see **[docs/branch-protection-and-releases.md](./docs/branch-protection-and-releases.md#4-option-b--git-flow-mode)**):

```bash
git checkout -b develop
git push -u origin develop
git checkout master
```

---

## 4. Enable GitHub Actions Permissions

Before running any workflow:

1. In your GitHub repository, open **Settings** (top navigation bar).
2. In the left sidebar, click **Actions → General**.
3. Scroll to **Workflow permissions**.
4. Select **Read and write permissions**.
5. Click **Save**.

> The workflows also declare explicit job permissions (`contents: write` and `packages: write`), but if your GitHub Organization enforces read-only defaults at the org level, an org admin must allow write permissions in **Organization Settings → Actions → General**.

---

## 5. Quick Reference: Secrets & Workflow `env:`

### Repository Secrets Summary

Where to set them: **Repository → Settings → Secrets and variables → Actions → Repository secrets → New repository secret**.
For exact token creation steps and permission checklists, see **[docs/github-tokens.md](./docs/github-tokens.md)**.

| Secret Name | Required? | Default When Omitted | Detailed Guide |
| :--- | :--- | :--- | :--- |
| `RELEASE_GIT_TOKEN` | Only if `master`/`develop` is protected | `secrets.GITHUB_TOKEN` | [Generate & place `RELEASE_GIT_TOKEN`](./docs/github-tokens.md#2-generating-release_git_token-for-protected-branches) |
| `REGISTRY_USERNAME` | Only for non-GHCR registries (e.g., Docker Hub) | `github.actor` | [Container registry credentials](./docs/github-registries.md#4-using-docker-hub-instead-of-ghcr) |
| `REGISTRY_PASSWORD` | Only for non-GHCR registries (e.g., Docker Hub) | `secrets.GITHUB_TOKEN` | [Container registry credentials](./docs/github-registries.md#4-using-docker-hub-instead-of-ghcr) |
| `NOTIFY_WEBHOOK` | Optional | *(notifications disabled)* | [Configure webhook notifications](./docs/target-deployment.md#5-configuring-pipeline-notifications-notify_webhook) |

### Workflow `env:` Variables

Edit the top-level `env:` block in [`.github/workflows/demo-server.yml`](./.github/workflows/demo-server.yml) and [`.github/workflows/demo-platform.yml`](./.github/workflows/demo-platform.yml) to customize defaults:

| Variable | `demo-server` Default | `demo-platform` Default | Meaning |
| :--- | :--- | :--- | :--- |
| `APP_NAME` | `demo-server` | `demo-platform` | Component name in commits, tags, summaries, and default image path. |
| `WORKING_DIRECTORY` | `app/demo-server` | `app/demo-platform` | Directory holding build manifest + `Dockerfile`. |
| `JAVA_VERSION` / `NODE_VERSION` | `21` | `24` | Runtime version installed on runner. |
| `REGISTRY` | `ghcr.io` | `ghcr.io` | Container registry host (`ghcr.io`, `docker.io`, etc.). |
| `IMAGE_NAME` | `""` (`<owner>/demo-server`) | `""` (`<owner>/demo-platform`) | Image repository name without registry or tag (auto-lowercased). |
| `DOCKERFILE` | `Dockerfile` | `Dockerfile` | Dockerfile path relative to `WORKING_DIRECTORY`. |
| `TAG_PREFIX` | `demo-server/v` | `demo-platform/v` | Git tag prefix (`demo-server/v0.0.1`, `demo-platform/v0.0.1`). |
| `RELEASE_MODE` | `in-place` | `in-place` | Default push release mode: `in-place`, `git-flow`, or `none`. |
| `RELEASE_BRANCH` | `master` | `master` | `git-flow` only: branch receiving released versions. |
| `DEVELOP_BRANCH` | `develop` | `develop` | `git-flow` only: branch receiving next `-SNAPSHOT`. |
| `SKIP_TESTS` | `false` | `false` | Set `"true"` to skip unit tests in CI. |
| `SKIP_PROMOTE` | `false` | `false` | Set `"true"` to skip promoting CI image to `<version>` and `latest`. |

---

## 6. Local Verification Before Pushing

Both Dockerfiles package artifacts created during the build step, so build the application before building its image locally:

```bash
# demo-server (Gradle + Docker)
cd app/demo-server
./gradlew --no-daemon build
docker build -t demo-server:local .
docker run --rm -p 8080:8080 demo-server:local
```

```bash
# demo-platform (npm + Docker)
cd app/demo-platform
npm ci
npm run build
docker build -t demo-platform:local .
docker run --rm -p 8081:80 demo-platform:local
# Verify at http://localhost:8081
```

---

## 7. Quick Troubleshooting

| Error / Symptom | Likely Cause | Where to Fix |
| :--- | :--- | :--- |
| `403` / `permission_denied` pushing to `ghcr.io` | Package not linked to repo or Actions lacks `packages: write`. | [docs/github-registries.md §2.3](./docs/github-registries.md#step-23--linking-packages-and-fixing-403-permission_denied) |
| `GH006: Protected branch update failed` | `GITHUB_TOKEN` blocked by branch protection / ruleset. | [docs/github-tokens.md §2](./docs/github-tokens.md#2-generating-release_git_token-for-protected-branches) + [docs/branch-protection-and-releases.md §1](./docs/branch-protection-and-releases.md#1-setting-up-branch-protection-with-release-bypass) |
| `unauthorized` pulling image on server | Server not logged in to private GHCR package. | [docs/github-registries.md §3](./docs/github-registries.md#3-authenticating-deployment-hosts-to-pull-images) |
| `Tag demo-server/vX.Y.Z already exists` | Version already released or manifest not on `-SNAPSHOT`. | [docs/branch-protection-and-releases.md §6](./docs/branch-protection-and-releases.md#6-manual-runs--version-overrides) |
| `COPY build/libs/` or `COPY dist/` fails locally | `docker build` run before Gradle/npm build. | Run `./gradlew build` or `npm ci && npm run build` first (Section 6). |
