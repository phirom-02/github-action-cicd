# GitHub Tokens & Secrets Setup Guide

[← Back to DEPLOYMENT.md](../DEPLOYMENT.md)

This guide explains **which tokens you need**, **how to generate each one click-by-click in GitHub**, and **exactly where to place them**.

---

## 1. Which Tokens Do You Actually Need?

You do **not** need every token below. Pick the rows matching your setup:

| Token / Secret | Where It Lives | When You Need It | Token Type |
| :--- | :--- | :--- | :--- |
| *(built-in)* `GITHUB_TOKEN` | Automatically provided by GitHub Actions | Default for GHCR push + unprotected `master` release. **No setup required.** | Automatic ephemeral token |
| `RELEASE_GIT_TOKEN` | GitHub **Repository Secret** | Required if `master` (or `develop`) has **Branch Protection / Rulesets** enabled so the release job can push commits & tags. | Fine-Grained PAT *(or GitHub App)* |
| `GHCR_READ_TOKEN` | Your **deployment server** or **Kubernetes Secret** | Required to `docker pull` **private** `ghcr.io` images on your production/staging server. | Classic PAT (`read:packages`) |
| `REGISTRY_USERNAME` & `REGISTRY_PASSWORD` | GitHub **Repository Secrets** | Only needed if pushing to **Docker Hub** or another non-GHCR registry, or pushing to a GHCR org package owned by another account. | Registry PAT / Access Token |

> **Important GitHub limitation (as of GHCR):** Fine-grained PATs do **not** always support `read:packages` / `write:packages` for GitHub Container Registry across all accounts/orgs. Use a **Fine-Grained PAT** for `RELEASE_GIT_TOKEN` (git pushes), and use a **Classic PAT** (scoped strictly to `read:packages` or `write:packages`) when you need a standalone GHCR token.

---

## 2. Generating `RELEASE_GIT_TOKEN` (For Protected Branches)

Use a **Fine-Grained Personal Access Token** scoped to **only this single repository**.

### Step 2.1 — Open Token Creation in GitHub

1. Click your **profile avatar** in the top-right corner of GitHub.
2. Click **Settings**.
3. Scroll to the bottom of the left sidebar and click **Developer settings**.
4. Expand **Personal access tokens** → click **Fine-grained tokens**.
5. Click **Generate new token** (top-right).

### Step 2.2 — Configure the Token

Fill in the form with these exact values:

| Field | Value to Set |
| :--- | :--- |
| **Token name** | `ci-release-<repo-name>` (e.g., `ci-release-github-action-cicd`) |
| **Resource owner** | Your personal account or the GitHub Organization that owns this repo *(org tokens may require org admin approval)* |
| **Expiration** | `90 days` (recommended — set a calendar reminder to rotate) |
| **Description** | `Allows GitHub Actions release job to push version commits and tags` |
| **Repository access** | Select **Only select repositories** → pick **only this repository** |

### Step 2.3 — Select Exact Permissions

Expand **Repository permissions** and set **only** these permissions:

| Permission | Access Level | Why It Is Needed |
| :--- | :--- | :--- |
| **Contents** | **Read and write** | Push release commits, merge commits (`git-flow`), and annotated git tags (`demo-server/vX.Y.Z`, `demo-platform/vX.Y.Z`). |
| **Metadata** | **Read-only** *(auto-selected)* | Required by GitHub for all repo-scoped tokens. |

Leave every other permission as **No access**.

### Step 2.4 — Generate and Copy

1. Click **Generate token** at the bottom of the page.
2. **Copy the token immediately** (starts with `github_pat_...`). GitHub will never show it again.
3. Proceed immediately to [Section 4](#4-where-to-place-secrets-in-github-repository) to save it as `RELEASE_GIT_TOKEN`.
4. Then add the token's GitHub user account to your branch ruleset **Bypass list** — see [docs/branch-protection-and-releases.md](./branch-protection-and-releases.md#1-setting-up-branch-protection-with-release-bypass).

---

## 3. Generating a GHCR Pull Token (`GHCR_READ_TOKEN`) for Deployment Servers

Your production/staging server needs read-only access to pull private images from `ghcr.io`. **Never put a write token on a production server.**

### Step 3.1 — Create a Read-Only Classic PAT

1. Click your **profile avatar (top-right)** → **Settings**.
2. Left sidebar → **Developer settings**.
3. Expand **Personal access tokens** → click **Tokens (classic)**.
4. Click **Generate new token** → **Generate new token (classic)**.

### Step 3.2 — Configure Scopes

| Field | Value to Set |
| :--- | :--- |
| **Note** | `ghcr-pull-prod-<repo-name>` |
| **Expiration** | `90 days` (or per your org security policy) |
| **Scopes** | Check **ONLY** `read:packages` (do **not** check `repo`, `write:packages`, or `delete:packages`) |

1. Click **Generate token**.
2. Copy the token immediately (starts with `ghp_...`).
3. If your repository belongs to a GitHub Organization with SAML SSO enabled, click **Configure SSO** next to the new token and click **Authorize** for that organization.

> **Where this token goes:** It does **not** go into GitHub Actions secrets. Place it on your deployment host (`docker login ghcr.io`) or inside a Kubernetes `imagePullSecret` — see [docs/github-registries.md §3](./github-registries.md#3-authenticating-deployment-hosts-to-pull-images).

---

## 4. Where to Place Secrets in GitHub Repository

All CI secrets (`RELEASE_GIT_TOKEN`, `REGISTRY_USERNAME`, `REGISTRY_PASSWORD`, `NOTIFY_WEBHOOK`) are stored in **Repository Secrets**:

### Step 4.1 — Navigate to Actions Secrets

1. Open your GitHub repository in a browser.
2. Click the **Settings** tab (top bar).
3. In the left sidebar, under **Security**, expand **Secrets and variables**.
4. Click **Actions**.
5. Make sure the **Secrets** tab is selected (not *Variables*).
6. Under **Repository secrets**, click **New repository secret**.

### Step 4.2 — Add Each Secret

Enter the **exact** uppercase name and paste the value (with no leading/trailing spaces or newlines):

| Secret Name | Value to Paste | Required? |
| :--- | :--- | :--- |
| `RELEASE_GIT_TOKEN` | The `github_pat_...` token from [Section 2](#2-generating-release_git_token-for-protected-branches) | Only if `master`/`develop` is protected |
| `REGISTRY_USERNAME` | Your Docker Hub / custom registry username *(leave unset for default GHCR)* | Only for non-GHCR registries |
| `REGISTRY_PASSWORD` | Your Docker Hub Access Token / custom registry password *(leave unset for default GHCR)* | Only for non-GHCR registries |
| `NOTIFY_WEBHOOK` | Incoming Webhook URL from Slack / Discord / Teams | Optional |

Click **Add secret** after each entry.

### Optional: Adding Secrets via GitHub CLI (`gh`)

If you prefer the terminal:

```bash
# Set RELEASE_GIT_TOKEN from stdin (avoids saving token in shell history)
gh secret set RELEASE_GIT_TOKEN

# Set Docker Hub / custom registry credentials (only if not using default GHCR)
gh secret set REGISTRY_USERNAME --body "your-dockerhub-username"
gh secret set REGISTRY_PASSWORD

# Set optional notification webhook
gh secret set NOTIFY_WEBHOOK
```

---

## 5. Using a GitHub App Instead of a Personal Account PAT (Team / Production Best Practice)

Personal Access Tokens are tied to an individual developer's account (if that person leaves the org, CI breaks). For teams, replace `RELEASE_GIT_TOKEN` with a **GitHub App**:

1. Go to **Organization Settings → Developer settings → GitHub Apps → New GitHub App**.
2. Name it (e.g., `my-org-release-bot`), uncheck **Webhook Active**, and set:
   - **Repository permissions → Contents:** `Read and write`
3. Create the App, generate a **Private key (`.pem`)**, and **Install** the App on this repository.
4. Store two Repository Secrets: `RELEASE_APP_ID` and `RELEASE_APP_PRIVATE_KEY`.
5. Add `actions/create-github-app-token@v2` before checkout in the `release` job of [`.github/workflows/demo-server.yml`](../.github/workflows/demo-server.yml) and [`.github/workflows/demo-platform.yml`](../.github/workflows/demo-platform.yml), and pass `${{ steps.app-token.outputs.token }}` to `actions/checkout@v5`.
6. Add the GitHub App itself to your Ruleset **Bypass list** (see [docs/branch-protection-and-releases.md](./branch-protection-and-releases.md#1-setting-up-branch-protection-with-release-bypass)).

---

## 6. Rotating Expired Tokens

When a token approaches expiration:

1. Generate a new token with the exact same permissions (Sections 2 or 3).
2. In **Repository → Settings → Secrets and variables → Actions**, click the **pencil (Edit)** icon next to the secret name and paste the new value.
3. For server pull tokens (`GHCR_READ_TOKEN`), re-run `docker login ghcr.io` on each host or update the Kubernetes `imagePullSecret`.
4. Trigger a manual test run (`workflow_dispatch` with `release-mode: none`) to verify authentication, then delete the old token from **Developer settings → Personal access tokens**.

---

**Next:** [Configure Container Registries (GHCR & Docker Hub) →](./github-registries.md)
