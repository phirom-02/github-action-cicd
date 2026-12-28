# Deployment & CI/CD Setup Handbook

This manual explains how to configure, run, and operate the CI/CD and release pipelines for this repository (`demo-server` and `demo-platform`), and how to deploy the resulting container images.

---

## 1. Architecture Overview

This repository uses **direct, self-contained GitHub Actions workflows** adapted from `github-actions-lib`, with all dynamic build-tool detection (`detect`), reusable `workflow_call` indirection, and unused language providers stripped out. Each application has its own dedicated workflow that calls local composite actions directly under `.github/actions/`.

### Repository Layout

```text
.
├── .github/
│   ├── workflows/
│   │   ├── demo-server.yml              # Direct Gradle / Spring Boot CI & release pipeline
│   │   └── demo-platform.yml            # Direct npm / Vite + React CI & release pipeline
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
└── docs/
    └── DEPLOYMENT_HANDBOOK.md           # This manual
```

### Pipeline Stages

Every push to `main` (touching an app's files) or manual `workflow_dispatch` runs five stages:

```text
initialization ──▶ docker-build ──▶ release ──▶ docker-promote ──▶ post (always)
```

| Stage | What It Does | Runs On |
| :--- | :--- | :--- |
| **1. `initialization`** | Resolves effective config, installs JDK/Node, reads app version (`build.gradle` or `package.json`), and computes CI image tag `<version>-<short-sha>`. | PR, push, manual |
| **2. `docker-build`** | Runs Gradle/npm build & unit tests, uploads test reports as artifacts, builds Docker image, and pushes it to the registry (on PRs, builds locally without pushing). | PR, push, manual |
| **3. `release`** | Closes the version (`in-place` commits + tag, or `git-flow` release branch merge + tag) and bumps the manifest to the next `-SNAPSHOT` version. Uses a shared concurrency group (`release-<ref>`) so both apps never race on git push. | Push, manual (when `release-mode != none`) |
| **4. `docker-promote`** | Pulls the exact CI image built in stage 2 and re-tags/pushes it as `<released-version>` and `latest` without rebuilding. | Push, manual (when `release-mode != none` and `skip-promote != true`) |
| **5. `post`** | Publishes a final status summary to `$GITHUB_STEP_SUMMARY` and optionally sends a JSON webhook payload. | Always |

---

## 2. Prerequisites

- A GitHub repository with **GitHub Actions** enabled.
- A container registry:
  - **GitHub Container Registry (`ghcr.io`)** — works out of the box with zero extra secrets using `GITHUB_TOKEN`.
  - Or any OCI-compliant registry (Docker Hub, AWS ECR, GAR, Harbor, etc.) using `REGISTRY_USERNAME` and `REGISTRY_PASSWORD`.
- For local verification:
  - Java 21 (for `demo-server`)
  - Node.js 24 & npm (for `demo-platform`)
  - Docker Engine 24+

---

## 3. Initial Repository Setup

### 3.1 Push the Repository to GitHub

The repository is already initialized on the `main` branch. Add your GitHub remote and push:

```bash
git remote add origin git@github.com:<ORG_OR_USER>/<REPO_NAME>.git
git push -u origin main
```

> If you plan to use `release-mode: git-flow`, also create and push the `develop` branch:
> ```bash
> git checkout -b develop
> git push -u origin develop
> git checkout main
> ```

### 3.2 Configure GitHub Actions Permissions

1. Open **Settings → Actions → General** in your GitHub repository.
2. Under **Workflow permissions**, select **Read and write permissions** (the workflows also explicitly declare `contents: write` and `packages: write`).
3. Click **Save**.

### 3.3 Configure Branch Protection / Rulesets (Important for Releases)

Because the `release` stage pushes version commits and git tags directly to `main` (and `develop` in `git-flow`), protected branches will reject the push unless configured properly:

- **Option A — Ruleset bypass (recommended for protected `main`):**
  1. Create a Fine-Grained Personal Access Token (PAT) or GitHub App token with **Contents: Read and write** on this repository.
  2. Store it as a repository secret named `RELEASE_GIT_TOKEN` (see Section 4.1).
  3. Under **Settings → Rules → Rulesets** (or Branch Protection for `main`), add the token's user/app to the **Bypass list** so release commits can land directly without a PR.
- **Option B — Unprotected `main` / default token:**
  - Leave `RELEASE_GIT_TOKEN` unset. The workflow automatically falls back to `secrets.GITHUB_TOKEN`.

> **Note on infinite loops:** All release commits include `[skip ci]` in the commit message so they do not re-trigger the `push` workflow.

---

## 4. Secrets & Workflow Configuration

### 4.1 Repository Secrets

Configure secrets in **Settings → Secrets and variables → Actions → Repository secrets**:

| Secret | Required? | Default Fallback | Description |
| :--- | :---: | :--- | :--- |
| `REGISTRY_USERNAME` | Optional for GHCR; **Required** for other registries | `github.actor` | Container registry username. |
| `REGISTRY_PASSWORD` | Optional for GHCR; **Required** for other registries | `secrets.GITHUB_TOKEN` | Container registry password or access token (e.g., Docker Hub PAT). |
| `RELEASE_GIT_TOKEN` | Optional | `secrets.GITHUB_TOKEN` | PAT with `contents: write` used to push release commits, merges, and tags (needed if `main` has branch protection). |
| `NOTIFY_WEBHOOK` | Optional | *(none)* | Webhook URL (Slack, Discord-compatible, Teams, or custom endpoint) that receives `{ "text": "..." }` on every run. |

### 4.2 Workflow `env:` Settings

Each workflow is configured via the top-level `env:` block in:
- `.github/workflows/demo-server.yml`
- `.github/workflows/demo-platform.yml`

| Variable | `demo-server` Default | `demo-platform` Default | Description |
| :--- | :--- | :--- | :--- |
| `APP_NAME` | `demo-server` | `demo-platform` | Logical app name used in commit messages, summaries, and default image name. |
| `WORKING_DIRECTORY` | `app/demo-server` | `app/demo-platform` | Subdirectory containing the build manifest and `Dockerfile`. |
| `JAVA_VERSION` / `NODE_VERSION` | `21` | `24` | Runtime version provisioned on the runner. |
| `REGISTRY` | `ghcr.io` | `ghcr.io` | Target container registry host (e.g., `docker.io`, `asia-southeast1-docker.pkg.dev`). |
| `IMAGE_NAME` | `""` (`<owner>/demo-server`) | `""` (`<owner>/demo-platform`) | Image repository path without registry or tag. Automatically lowercased. |
| `DOCKERFILE` | `Dockerfile` | `Dockerfile` | Dockerfile path relative to `WORKING_DIRECTORY`. |
| `TAG_PREFIX` | `demo-server/v` | `demo-platform/v` | Git tag prefix so both apps version independently in the same repo (e.g., `demo-server/v0.0.1`). |
| `RELEASE_MODE` | `in-place` | `in-place` | Default release strategy on `push`: `in-place`, `git-flow`, or `none`. |
| `RELEASE_BRANCH` | `main` | `main` | `git-flow` only: branch receiving the released version. |
| `DEVELOP_BRANCH` | `develop` | `develop` | `git-flow` only: branch receiving the next `-SNAPSHOT` version. |
| `SKIP_TESTS` | `false` | `false` | Set `"true"` to skip unit tests during the build stage. |
| `SKIP_PROMOTE` | `false` | `false` | Set `"true"` to skip re-tagging the CI image to `<version>` and `latest`. |

### 4.3 Switching Container Registry (Example: Docker Hub)

1. Add `REGISTRY_USERNAME` (Docker Hub username) and `REGISTRY_PASSWORD` (Docker Hub access token) to Repository Secrets.
2. Update `env:` in both workflow files:
   ```yaml
   REGISTRY: "docker.io"
   IMAGE_NAME: "<your-dockerhub-namespace>/demo-server"   # or demo-platform
   ```

---

## 5. Release Modes & Versioning Strategy

Both apps follow the `-SNAPSHOT` convention:
- `app/demo-server/build.gradle`: `version = '0.0.1-SNAPSHOT'`
- `app/demo-platform/package.json`: `"version": "0.0.1-SNAPSHOT"` (synced with `package-lock.json`)

When a release runs:
1. **Release version** defaults to the current version with `-SNAPSHOT` stripped (e.g., `0.0.1-SNAPSHOT` → `0.0.1`).
2. **Next snapshot** defaults to incrementing the patch number (e.g., `0.0.1` → `0.0.2-SNAPSHOT`).
3. **Git tag** is `<TAG_PREFIX><RELEASE_VERSION>` (e.g., `demo-server/v0.0.1` or `demo-platform/v0.0.1`).
4. **Docker tags** produced per release:
   - CI image: `<registry>/<image-name>:<current-version>-<short-sha>` (e.g., `0.0.1-SNAPSHOT-a1b2c3d`)
   - Promoted release tags: `<registry>/<image-name>:0.0.1` and `<registry>/<image-name>:latest`

### Choosing a Release Mode

| Mode | Behavior | Best For |
| :--- | :--- | :--- |
| `in-place` *(default)* | Makes two commits directly on the current branch (`release(<app>): version X [skip ci]` tagged `<app>/vX`, followed by `chore(<app>): update snapshot version to Y [skip ci]`) and pushes branch + tag in a single atomic push. | Trunk-based development on `main`. |
| `git-flow` | Cuts `release/<app>/X` from `DEVELOP_BRANCH`, stamps `X`, merges `--no-ff` into `RELEASE_BRANCH` + tags `<app>/vX`, merges back into `DEVELOP_BRANCH`, bumps to `Y-SNAPSHOT`, and deletes the temporary release branch. | Teams using persistent `develop` + `main` branches. |
| `none` | Builds, tests, and pushes only the CI image (`<version>-<short-sha>`). No git commits, no tags, no image promotion. | CI-only branches or testing image builds without cutting a release. |

---

## 6. Operating the Pipelines

### 6.1 Automatic Runs

- **Pull Request to `main`:** Runs `initialization` + `docker-build` (with `push: false` and `release-mode: none`). Verifies compilation, tests, and Dockerfile build without mutating git or pushing images.
- **Push to `main`:** Triggered only for the app whose paths changed (see `paths:` filters in each workflow). Runs the full build → push → release → promote pipeline.

### 6.2 Manual Runs (`workflow_dispatch`)

**Via GitHub UI:**
1. Go to **Actions → `demo-server · CI / Release`** (or **`demo-platform · CI / Release`**).
2. Click **Run workflow**.
3. Choose the target branch and optional overrides:
   - `release-mode`: `in-place` | `git-flow` | `none`
   - `release-version`: e.g., `1.0.0` (useful for minor/major bumps)
   - `next-snapshot-version`: e.g., `1.1.0-SNAPSHOT`
   - `skip-tests`: `true` / `false`
   - `skip-promote`: `true` / `false`

**Via GitHub CLI (`gh`):**
```bash
# Release demo-server as 1.0.0 and bump to 1.1.0-SNAPSHOT
gh workflow run demo-server.yml --ref main \
  -f release-mode=in-place \
  -f release-version=1.0.0 \
  -f next-snapshot-version=1.1.0-SNAPSHOT

# Build & push CI image for demo-platform without creating a release
gh workflow run demo-platform.yml --ref main -f release-mode=none
```

---

## 7. Deploying the Published Containers

### 7.1 Container Specifications

| Service | Default Image | Exposed Port | Runtime Base | Notes |
| :--- | :--- | :---: | :--- | :--- |
| `demo-server` | `ghcr.io/<owner>/demo-server:<tag>` | `8080` | `eclipse-temurin:21-jre` | Runs as non-root UID `10001`. Configure Spring Boot via `SPRING_*` env vars. |
| `demo-platform` | `ghcr.io/<owner>/demo-platform:<tag>` | `80` | `nginx:stable-alpine` | Serves static SPA bundle from `/usr/share/nginx/html` with SPA history fallback (`nginx.conf`). |

### 7.2 Authenticating the Target Host to GHCR

If the GHCR packages are private:
1. Create a GitHub PAT (classic or fine-grained) with `read:packages` scope.
2. On the deployment server, log in:
   ```bash
   echo "$GHCR_READ_TOKEN" | docker login ghcr.io -u <GITHUB_USER> --password-stdin
   ```
   *(Alternatively, set the package visibility to Public under GitHub → Packages → Package settings → Change visibility.)*

### 7.3 Deploying with Docker Compose (Single-Host / Staging / Production)

Create a `compose.yaml` on your deployment host:

```yaml
services:
  demo-server:
    image: ghcr.io/<owner>/demo-server:${SERVER_VERSION:-latest}
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=75.0"

  demo-platform:
    image: ghcr.io/<owner>/demo-platform:${PLATFORM_VERSION:-latest}
    restart: unless-stopped
    ports:
      - "80:80"
    depends_on:
      - demo-server
```

Deploy a pinned release version (recommended for production):

```bash
export SERVER_VERSION=0.0.1
export PLATFORM_VERSION=0.0.1
docker compose pull
docker compose up -d
```

Roll back to a previous release by re-running with the prior version tag:

```bash
SERVER_VERSION=0.0.1 PLATFORM_VERSION=0.0.1 docker compose up -d
```

### 7.4 Deploying to Kubernetes

Reference the immutable promoted version tag (avoid `:latest` in production manifests):

```yaml
# Example container specs
containers:
  - name: demo-server
    image: ghcr.io/<owner>/demo-server:0.0.1
    ports:
      - containerPort: 8080
---
containers:
  - name: demo-platform
    image: ghcr.io/<owner>/demo-platform:0.0.1
    ports:
      - containerPort: 80
```

If packages are private, create an `imagePullSecret`:

```bash
kubectl create secret docker-registry ghcr-pull-secret \
  --docker-server=ghcr.io \
  --docker-username=<GITHUB_USER> \
  --docker-password=<GHCR_READ_TOKEN>
```

---

## 8. Local Verification Before Pushing

Because both Dockerfiles package artifacts produced by the build step, run the app build first before building the Docker image locally.

### `demo-server` (Gradle + Docker)

```bash
cd app/demo-server
./gradlew --no-daemon build
docker build -t demo-server:local .
docker run --rm -p 8080:8080 demo-server:local
```

### `demo-platform` (npm + Docker)

```bash
cd app/demo-platform
npm ci
npm run build
docker build -t demo-platform:local .
docker run --rm -p 8081:80 demo-platform:local
# Open http://localhost:8081
```

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `Permission denied` / `403` pushing to `ghcr.io` | Workflow lacks `packages: write`, or an existing GHCR package is not linked to this repository. | Confirm **Settings → Actions → General → Workflow permissions** is Read & Write, and ensure the package under **GitHub → Packages → Package settings → Manage Actions access** grants this repo **Write** access. |
| `remote: error: GH006: Protected branch update failed` during `release` | `GITHUB_TOKEN` cannot push directly to a protected `main` branch. | Set `RELEASE_GIT_TOKEN` secret to a PAT/GitHub App token that is in the branch protection / ruleset bypass list (Section 3.3). |
| `Tag demo-server/vX.Y.Z already exists` | Version `X.Y.Z` was already released, or the manifest was not bumped to `-SNAPSHOT`. | Bump the manifest version to the next `-SNAPSHOT` or trigger a manual run with an explicit `release-version`. |
| `docker build` fails copying `build/libs/` or `dist/` | `docker build` was run locally without building the app first. | Run `./gradlew build` (`demo-server`) or `npm ci && npm run build` (`demo-platform`) prior to `docker build`. |
| Both `demo-server` and `demo-platform` workflows trigger on the same commit | A commit touched files in both `app/demo-server/` and `app/demo-platform/` (or shared `.github/actions/`). | This is handled safely: both `release` jobs share the concurrency group `release-${{ github.ref }}` (`cancel-in-progress: false`), so they serialize git pushes cleanly. |
| Where are unit test reports? | Uploaded even on failure via `actions/upload-artifact@v5`. | Open the workflow run in GitHub Actions → **Artifacts** → download `demo-server-test-results` or `demo-platform-test-results`. |
