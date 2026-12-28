# Target Deployment & Notifications Guide

[← Back to DEPLOYMENT.md](../DEPLOYMENT.md) | [Container Registries Guide →](./github-registries.md)

Once the CI/CD pipeline builds, releases, and promotes your container images, use this guide to deploy `demo-server` and `demo-platform` to a Linux host (Docker Compose) or Kubernetes cluster, roll back releases, and wire up webhook notifications.

---

## 1. Container Runtime Reference

| Service | Default Image | Container Port | Runtime User | Configuration |
| :--- | :--- | :---: | :--- | :--- |
| **`demo-server`** | `ghcr.io/<owner>/demo-server:<tag>` | `8080` | Non-root UID `10001` | Standard Spring Boot env vars (`SPRING_PROFILES_ACTIVE`, `SERVER_PORT`, `JAVA_TOOL_OPTIONS`). |
| **`demo-platform`** | `ghcr.io/<owner>/demo-platform:<tag>` | `80` | `nginx` | Static Vite/React bundle served by `nginx:stable-alpine` with SPA fallback ([`nginx.conf`](../app/demo-platform/nginx.conf)). |

> **Production best practice:** Always deploy **pinned semantic version tags** (e.g. `:0.0.1`) rather than `:latest`, so rollbacks and audits are deterministic.

---

## 2. Deploying to a Single Host (Docker Compose)

### Step 2.1 — Prepare the Host

Install Docker Engine + the Docker Compose plugin on your server, then authenticate to your registry if packages are private (see [docs/github-registries.md §3](./github-registries.md#3-authenticating-deployment-hosts-to-pull-images)):

```bash
echo "$GHCR_READ_TOKEN" | docker login ghcr.io -u "<your-github-username>" --password-stdin
```

Create a deployment directory on the server:

```bash
sudo mkdir -p /opt/demo-stack
sudo chown "$USER:$USER" /opt/demo-stack
cd /opt/demo-stack
```

### Step 2.2 — Create `.env`

Create `/opt/demo-stack/.env` to track the pinned versions currently deployed:

```dotenv
REGISTRY=ghcr.io
OWNER=<your-github-owner-lowercase>
SERVER_VERSION=0.0.1
PLATFORM_VERSION=0.0.1
SPRING_PROFILES_ACTIVE=prod
```

### Step 2.3 — Create `compose.yaml`

Create `/opt/demo-stack/compose.yaml`:

```yaml
services:
  demo-server:
    image: ${REGISTRY}/${OWNER}/demo-server:${SERVER_VERSION}
    container_name: demo-server
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE:-prod}
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=75.0"
    networks:
      - demo-net

  demo-platform:
    image: ${REGISTRY}/${OWNER}/demo-platform:${PLATFORM_VERSION}
    container_name: demo-platform
    restart: unless-stopped
    ports:
      - "80:80"
    depends_on:
      - demo-server
    networks:
      - demo-net

networks:
  demo-net:
    driver: bridge
```

### Step 2.4 — Pull and Start

```bash
cd /opt/demo-stack
docker compose pull
docker compose up -d
docker compose ps
```

Check logs and verify HTTP responses:

```bash
docker compose logs -f --tail=50
curl -I http://localhost:80/
```

### Step 2.5 — Upgrading and Rolling Back

**Upgrade to a new release (e.g., `demo-server` `0.0.2`):**

```bash
cd /opt/demo-stack
sed -i 's/^SERVER_VERSION=.*/SERVER_VERSION=0.0.2/' .env
docker compose pull demo-server
docker compose up -d --no-deps demo-server
```

**Rollback to the previous release (`0.0.1`):**

```bash
cd /opt/demo-stack
sed -i 's/^SERVER_VERSION=.*/SERVER_VERSION=0.0.1/' .env
docker compose up -d --no-deps demo-server
```

---

## 3. Deploying to Kubernetes

### Step 3.1 — Create Namespace and Pull Secret

If your GHCR packages are private, create `ghcr-pull-secret` first (see [docs/github-registries.md §3](./github-registries.md#option-b--kubernetes-imagepullsecret)):

```bash
kubectl create namespace demo --dry-run=client -o yaml | kubectl apply -f -

kubectl create secret docker-registry ghcr-pull-secret \
  --namespace demo \
  --docker-server=ghcr.io \
  --docker-username="<your-github-username>" \
  --docker-password="<GHCR_READ_TOKEN>" \
  --dry-run=client -o yaml | kubectl apply -f -
```

### Step 3.2 — Apply Manifests

Save as `k8s-demo.yaml` (replace `<owner>` and version tags):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-server
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-server
  template:
    metadata:
      labels:
        app: demo-server
    spec:
      imagePullSecrets:
        - name: ghcr-pull-secret
      containers:
        - name: demo-server
          image: ghcr.io/<owner>/demo-server:0.0.1
          ports:
            - containerPort: 8080
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=75.0"
          resources:
            requests:
              cpu: "100m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: demo-server
  namespace: demo
spec:
  selector:
    app: demo-server
  ports:
    - port: 8080
      targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-platform
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-platform
  template:
    metadata:
      labels:
        app: demo-platform
    spec:
      imagePullSecrets:
        - name: ghcr-pull-secret
      containers:
        - name: demo-platform
          image: ghcr.io/<owner>/demo-platform:0.0.1
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: demo-platform
  namespace: demo
spec:
  selector:
    app: demo-platform
  ports:
    - port: 80
      targetPort: 80
```

Apply and verify rollout:

```bash
kubectl apply -f k8s-demo.yaml
kubectl -n demo rollout status deployment/demo-server
kubectl -n demo rollout status deployment/demo-platform
```

### Step 3.3 — Rolling Updates & Rollback

```bash
# Deploy a newly released image tag
kubectl -n demo set image deployment/demo-server demo-server=ghcr.io/<owner>/demo-server:0.0.2
kubectl -n demo rollout status deployment/demo-server

# Roll back immediately if needed
kubectl -n demo rollout undo deployment/demo-server
```

---

## 4. Automating Server Pulls (Optional CD Add-Ons)

The GitHub Actions pipelines intentionally stop at **pushing & promoting verified container images** (CI + Release). To automate deployment after a release lands, pick one pattern:

- **GitOps (Kubernetes — recommended):** Point **Argo CD** or **Flux CD** (with Flux Image Automation) at a separate deployment manifest repo that tracks `ghcr.io/<owner>/demo-*` tags.
- **SSH Deploy Step (Single Host):** Add a final `deploy` job to the workflow (guarded by a GitHub **Environment** like `production` with required reviewers) that SSHs to the host using an `SSH_PRIVATE_KEY` secret and updates `.env` + runs `docker compose pull && docker compose up -d`.
- **Self-Hosted Runner:** Run a GitHub Actions self-hosted runner inside your private network to execute `kubectl set image` or `docker compose up -d` without exposing SSH to the internet.

---

## 5. Configuring Pipeline Notifications (`NOTIFY_WEBHOOK`)

The `post` stage ([`.github/actions/post-process/action.yml`](../.github/actions/post-process/action.yml)) always runs after every pipeline execution and sends an HTTP `POST` with JSON payload:

```json
{
  "text": "[demo-server] pipeline success - version 0.0.1 - image ghcr.io/owner/demo-server:0.0.1-SNAPSHOT-a1b2c3d - https://github.com/owner/repo/actions/runs/123456"
}
```

### Setting Up Slack Incoming Webhook

1. Open [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → **From scratch**.
2. Select your workspace → go to **Incoming Webhooks** → toggle **Activate Incoming Webhooks** to **On**.
3. Click **Add New Webhook to Workspace** → choose your `#deployments` channel → **Allow**.
4. Copy the generated webhook URL (`https://hooks.slack.com/services/...`).
5. Save it in GitHub under **Repository → Settings → Secrets and variables → Actions → Repository secrets → New repository secret**:
   - **Name:** `NOTIFY_WEBHOOK`
   - **Secret:** `https://hooks.slack.com/services/...`

### Setting Up Discord Webhook

Discord accepts Slack-compatible `{ "text": "..." }` payloads when you append `/slack` to the webhook URL:

1. In Discord, open your target channel → **Edit Channel (gear icon) → Integrations → Webhooks → New Webhook**.
2. Click **Copy Webhook URL** (`https://discord.com/api/webhooks/<id>/<token>`).
3. Save it as Repository Secret `NOTIFY_WEBHOOK` with **`/slack` appended**:
   ```text
   https://discord.com/api/webhooks/<id>/<token>/slack
   ```

---

[← Back to DEPLOYMENT.md](../DEPLOYMENT.md)
