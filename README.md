# GitHub Actions CI/CD Monorepo

Self-contained GitHub Actions CI, Docker image build/promotion, and versioned release pipelines for two applications:

| Application | Path | Stack | Workflow |
| :--- | :--- | :--- | :--- |
| **demo-server** | `app/demo-server` | Spring Boot 4 / Java 21 / Gradle | [`.github/workflows/demo-server.yml`](.github/workflows/demo-server.yml) |
| **demo-platform** | `app/demo-platform` | React 19 / Vite 8 / Node 24 / npm | [`.github/workflows/demo-platform.yml`](.github/workflows/demo-platform.yml) |

## Quick Start

1. Push this repository to GitHub (`main` branch).
2. Ensure **Settings → Actions → General → Workflow permissions** is set to **Read and write permissions**.
3. *(Optional)* Configure secrets (`REGISTRY_USERNAME`, `REGISTRY_PASSWORD`, `RELEASE_GIT_TOKEN`, `NOTIFY_WEBHOOK`). By default, images publish to `ghcr.io/<owner>/<app>` using `GITHUB_TOKEN`.
4. Push a change to `app/demo-server/` or `app/demo-platform/`, or trigger either workflow manually via **Actions → Run workflow**.

## Documentation

See the full setup, configuration, release strategy, and deployment guide in **[docs/DEPLOYMENT_HANDBOOK.md](docs/DEPLOYMENT_HANDBOOK.md)**.
