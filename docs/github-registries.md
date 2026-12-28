# Container Registries Setup Guide (GHCR, Docker Hub & Private OCI)

[← Back to DEPLOYMENT.md](../DEPLOYMENT.md) | [Tokens & Secrets Guide →](./github-tokens.md)

This guide explains how container images are built, tagged, pushed, linked, and pulled using **GitHub Container Registry (`ghcr.io`)** (default) or **Docker Hub / custom OCI registries**.

---

## 1. How Images Are Named and Tagged

Both workflows publish to `ghcr.io` by default:

| App | Default Repository Path | CI Image Tag (Stage 2) | Promoted Release Tags (Stage 4) |
| :--- | :--- | :--- | :--- |
| `demo-server` | `ghcr.io/<repo-owner>/demo-server` | `0.0.1-SNAPSHOT-<short-sha>` | `0.0.1`, `latest` |
| `demo-platform` | `ghcr.io/<repo-owner>/demo-platform` | `0.0.1-SNAPSHOT-<short-sha>` | `0.0.1`, `latest` |

- `<repo-owner>` is automatically lowercased (`GITHUB_REPOSITORY_OWNER`) because OCI registries reject uppercase characters in image names.
- Both images also embed standard OCI labels (`org.opencontainers.image.source` and `org.opencontainers.image.revision`) so GitHub Container Registry automatically links pushed packages to this repository.

---

## 2. Setting Up GitHub Container Registry (`ghcr.io` — Default)

GHCR works **out of the box with zero custom secrets** because both workflows fall back to:
- `registry-username`: `${{ secrets.REGISTRY_USERNAME || github.actor }}`
- `registry-password`: `${{ secrets.REGISTRY_PASSWORD || secrets.GITHUB_TOKEN }}`

### Step 2.1 — Enable Packages Permissions on the Repository

1. Open your GitHub repository → **Settings → Actions → General**.
2. Under **Workflow permissions**, select **Read and write permissions** → **Save**.
3. If using a GitHub Organization: also verify in **Organization Settings → Packages** that **Improved container support** is enabled and package creation is allowed.

### Step 2.2 — First Push & Viewing Your Packages

1. Push a commit to `master` (or trigger **Actions → `demo-server · CI / Release` → Run workflow** with `release-mode: none`).
2. Once `docker-build` finishes, open your repository's main page and look at the **Packages** section in the right-hand sidebar (or visit `https://github.com/<owner>?tab=packages`).
3. You should see `demo-server` and/or `demo-platform` listed.

### Step 2.3 — Linking Packages and Fixing `403 permission_denied`

If a package with the same name already existed under your account/org before this repo pushed to it, GHCR will reject the push with `403 Forbidden` / `permission_denied: write_package` until you link the package to this repository:

1. Go to `https://github.com/<owner>?tab=packages` and click the package (`demo-server` or `demo-platform`).
2. Click **Package settings** (right sidebar).
3. Under **Manage Actions access**, click **Add repository**.
4. Search for and select this repository.
5. Set its role to **Write** (or **Admin**).
6. Re-run the failed GitHub Actions workflow.

### Step 2.4 — Choosing Package Visibility (Private vs. Public)

By default, newly pushed GHCR packages inherit the repository's visibility (private repo → private package; public repo → public package). To change visibility:

1. Open the package (`demo-server` or `demo-platform`) → **Package settings**.
2. Scroll to **Danger Zone → Change package visibility**.
3. Choose **Private** (recommended for internal services; requires server login in Section 3) or **Public** (anyone can `docker pull` without credentials).
4. Type the package name to confirm.

---

## 3. Authenticating Deployment Hosts to Pull Images

If your GHCR packages are **Private**, every server or Kubernetes cluster that runs your containers must authenticate with a **read-only** token (`GHCR_READ_TOKEN` with `read:packages` — see [docs/github-tokens.md §3](./github-tokens.md#3-generating-a-ghcr-pull-token-ghcr_read_token-for-deployment-servers)).

### Option A — Linux / Docker Host (`docker login`)

Run this on the deployment server (as the user that runs `docker` / `docker compose`):

```bash
export GHCR_USER="<your-github-username>"
export GHCR_READ_TOKEN="ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

echo "$GHCR_READ_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
```

Verify you can pull both images:

```bash
docker pull ghcr.io/<owner>/demo-server:latest
docker pull ghcr.io/<owner>/demo-platform:latest
```

> Docker stores the credentials in `~/.docker/config.json`. Keep permissions tight (`chmod 600 ~/.docker/config.json`).

### Option B — Kubernetes (`imagePullSecret`)

Create a `docker-registry` secret in the target namespace:

```bash
kubectl create namespace demo --dry-run=client -o yaml | kubectl apply -f -

kubectl create secret docker-registry ghcr-pull-secret \
  --namespace demo \
  --docker-server=ghcr.io \
  --docker-username="<your-github-username>" \
  --docker-password="<GHCR_READ_TOKEN>" \
  --dry-run=client -o yaml | kubectl apply -f -
```

Then reference `ghcr-pull-secret` under `spec.template.spec.imagePullSecrets` in your Kubernetes manifests (see [docs/target-deployment.md §3](./target-deployment.md#3-deploying-to-kubernetes)).

---

## 4. Using Docker Hub Instead of GHCR

Follow these steps if you want to publish to **Docker Hub (`docker.io`)** instead of `ghcr.io`.

### Step 4.1 — Create a Docker Hub Access Token

1. Log in to [hub.docker.com](https://hub.docker.com).
2. Click your **profile avatar (top-right)** → **Account Settings** → **Personal access tokens**.
3. Click **Generate new token**.
4. Configure:
   - **Access token description:** `github-actions-<repo-name>`
   - **Expiration date:** 90 days (recommended)
   - **Access permissions:** **Read & Write**
5. Click **Generate** and copy the token (`dckr_pat_...`).

### Step 4.2 — Place Credentials in GitHub Repository Secrets

Go to **Repository → Settings → Secrets and variables → Actions → Repository secrets → New repository secret** (see [docs/github-tokens.md §4](./github-tokens.md#4-where-to-place-secrets-in-github-repository)) and add:

| Secret Name | Value |
| :--- | :--- |
| `REGISTRY_USERNAME` | Your Docker Hub username (or org bot username) |
| `REGISTRY_PASSWORD` | The `dckr_pat_...` access token generated above |

### Step 4.3 — Update Workflow `env:` Blocks

Edit `env:` in both workflow files:

1. In [`.github/workflows/demo-server.yml`](../.github/workflows/demo-server.yml):
   ```yaml
   env:
     REGISTRY: "docker.io"
     IMAGE_NAME: "<your-dockerhub-namespace>/demo-server"
   ```
2. In [`.github/workflows/demo-platform.yml`](../.github/workflows/demo-platform.yml):
   ```yaml
   env:
     REGISTRY: "docker.io"
     IMAGE_NAME: "<your-dockerhub-namespace>/demo-platform"
   ```

Commit and push these changes.

---

## 5. Using Other OCI Registries (Harbor, GitLab, GAR, ACR)

Any OCI registry that supports `docker login` works with the same two secrets (`REGISTRY_USERNAME` and `REGISTRY_PASSWORD`):

| Registry | `REGISTRY` Value | `IMAGE_NAME` Example | `REGISTRY_USERNAME` / `REGISTRY_PASSWORD` |
| :--- | :--- | :--- | :--- |
| **Harbor / Self-hosted** | `registry.example.com` | `my-project/demo-server` | Robot account name / Robot secret |
| **Google Artifact Registry (GAR)** | `asia-southeast1-docker.pkg.dev` | `<gcp-project>/<repo>/demo-server` | `_json_key` / Service Account JSON key *(or switch to `google-github-actions/auth`)* |
| **Azure Container Registry (ACR)** | `<name>.azurecr.io` | `demo-server` | Service Principal App ID / Password |
| **GitLab Container Registry** | `registry.gitlab.com` | `<group>/<project>/demo-server` | Deploy token username / Deploy token |

> **AWS ECR note:** ECR uses short-lived 12-hour passwords rather than static `REGISTRY_PASSWORD` secrets. If targeting ECR, replace the `docker/login-action@v3` step in [`.github/actions/docker-build/action.yml`](../.github/actions/docker-build/action.yml) and [`.github/actions/docker-promote/action.yml`](../.github/actions/docker-promote/action.yml) with `aws-actions/configure-aws-credentials@v4` + `aws-actions/amazon-ecr-login@v2`.

---

**Next:** [Configure Branch Protection & Release Modes →](./branch-protection-and-releases.md)
