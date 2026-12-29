# GitHub Actions CI/CD Monorepo

Self-contained GitHub Actions CI, Docker image build/promotion, and versioned release pipelines for two applications:

| Application | Path | Stack | Workflow |
| :--- | :--- | :--- | :--- |
| **demo-server** | `app/demo-server` | Spring Boot 4 / Java 21 / Gradle | [`.github/workflows/demo-server.yml`](./.github/workflows/demo-server.yml) |
| **demo-platform** | `app/demo-platform` | React 19 / Vite 8 / Node 24 / npm | [`.github/workflows/demo-platform.yml`](./.github/workflows/demo-platform.yml) |

## Quick Start

1. Push this repository to GitHub (`master` branch).
2. Enable **Settings → Actions → General → Workflow permissions → Read and write permissions**.
3. Configure tokens, registry, and branch protection following the handbook below.
4. Push a change to `app/demo-server/` or `app/demo-platform/`, or trigger either workflow manually via **Actions → Run workflow**.

## Documentation

Start with **[DEPLOYMENT.md](./DEPLOYMENT.md)**, which links to detailed step-by-step setup manuals:

- **[GitHub Tokens & Secrets](./docs/github-tokens.md)** — How to generate Fine-Grained / Classic PATs and where to place them.
- **[Container Registries (GHCR & Docker Hub)](./docs/github-registries.md)** — GHCR setup, package linking, Private vs. Public visibility, and Docker Hub setup.
- **[Branch Protection & Release Modes](./docs/branch-protection-and-releases.md)** — Rulesets with release bypass, `in-place` vs. `git-flow` vs. `none`, and manual releases.
- **[Development & Release Conventions](./docs/conventions.md)** — Branches, commits, pull requests, versioning, releases, and hotfixes.
- **[Target Server Deployment & Notifications](./docs/target-deployment.md)** — Docker Compose, Kubernetes, rollbacks, and Slack/Discord webhooks.
