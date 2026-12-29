# Development & Release Conventions

Day-to-day rules for changing, reviewing, and releasing `demo-server` and `demo-platform`. For GitHub settings and release mode setup, see [Branch Protection & Release Modes](./branch-protection-and-releases.md).

[← Back to Deployment Handbook](../DEPLOYMENT.md)

Rules marked **Enforced** are checked by the pipeline. Rules marked **Team rule** rely on authors and reviewers.

---

## 1. The Short Version

1. Branch from `master`, and open a pull request back to `master`.
2. Use Conventional Commits for commit messages and PR titles.
3. **Merging a PR that touches an app releases that app.** Only merge what is ready to ship.
4. Releases bump the patch version automatically. For a minor or major release, set the version in your PR.
5. Never move or reuse a release tag. Fix problems with a new version.

---

## 2. Development Workflow

```text
branch from master ──▶ pull request ──▶ CI + review ──▶ squash merge ──▶ automatic release ──▶ deploy
```

1. Update your local `master`. The release bot adds two commits per release, so pull before branching:
   ```bash
   git checkout master
   git pull
   git checkout -b feat/server-user-search
   ```
2. Make the change and [verify it locally](../DEPLOYMENT.md#6-local-verification-before-pushing).
3. Open a PR to `master`. CI builds, tests, and builds the Docker image, but pushes and releases nothing.
4. Get a review, then squash merge. The PR title becomes the commit message on `master`.
5. Check the run in the **Actions** tab, then [deploy the released version](./target-deployment.md). The pipeline publishes images but does not deploy them.

### Branch Names (Team rule)

Use `<type>/<short-description>` in lowercase with hyphens.

| Prefix | Use for | Example |
| :--- | :--- | :--- |
| `feat/` | New functionality | `feat/server-user-search` |
| `fix/` | Bug fixes, including urgent ones | `fix/platform-login-redirect` |
| `docs/` | Documentation only | `docs/release-guide` |
| `chore/` | Dependencies, CI, maintenance | `chore/update-gradle` |

`release/<app>/<version>` is reserved for the pipeline in `git-flow` mode. Do not create these branches by hand.

### Pull Requests (Team rule)

- Keep each PR to one purpose, and to one app where possible.
- Explain what changed, why, and how it was tested.
- State any breaking change, and include the version change it needs (see [Section 4](#4-versioning)).
- Merge only when CI passes and at least one other person has approved.

---

## 3. Commit Messages (Team rule)

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <summary>
```

| Type | Use for | Version change to choose |
| :--- | :--- | :--- |
| `feat` | New functionality | Minor |
| `fix` | Bug fix | Patch |
| `perf`, `refactor` | Internal improvement | Patch |
| `docs`, `test`, `chore`, `ci`, `build` | Supporting work | Patch, if it triggers a release |
| Any type with `!` | Breaking change | Major |

> **The commit type does not change the version.** The pipeline does not read commit messages to choose a version. This table tells you which version to set yourself.

- **Scope:** `demo-server` or `demo-platform`. Leave it out for repository-wide changes.
- **Summary:** imperative and lowercase, with no full stop.
- **Breaking changes:** add `!` and explain the change in a `BREAKING CHANGE:` footer.

```text
feat(demo-server): add user search endpoint
fix(demo-platform): keep session after page refresh
docs: explain release conventions
feat(demo-server)!: remove v1 user API
```

Two patterns belong to the release bot, so do not use them yourself:

- The `release(<app>): ...` commit type.
- `[skip ci]` in a commit message, which stops the push from being built or released.

---

## 4. Versioning

Each app has its own [semantic version](https://semver.org/), `MAJOR.MINOR.PATCH`.

| App | Version file | Tag format |
| :--- | :--- | :--- |
| `demo-server` | `app/demo-server/build.gradle` | `demo-server/vX.Y.Z` |
| `demo-platform` | `app/demo-platform/package.json` and `package-lock.json` | `demo-platform/vX.Y.Z` |

- **On `master`, versions end in `-SNAPSHOT` (Team rule).** `0.0.2-SNAPSHOT` means `0.0.2` is the next release.
- **The next version defaults to a patch bump (Enforced).** After `0.0.2` is released, the file becomes `0.0.3-SNAPSHOT`.
- **A version can be released only once (Enforced).** The release fails if its tag already exists.

### Choosing the Version (Team rule)

| Change | Bump | From `0.3.4-SNAPSHOT` | What to do |
| :--- | :--- | :--- | :--- |
| Bug fix or internal change | Patch | `0.3.4` | Nothing |
| New, backward-compatible feature | Minor | `0.4.0` | Set `0.4.0-SNAPSHOT` in the PR |
| Breaking change | Major | `1.0.0` | Set `1.0.0-SNAPSHOT` in the PR |

If a PR contains several kinds of change, use the largest bump.

**`demo-server`:** edit the version line in `app/demo-server/build.gradle`:

```groovy
version = '0.4.0-SNAPSHOT'
```

**`demo-platform`:** use npm so that both files are updated:

```bash
cd app/demo-platform
npm version --no-git-tag-version 0.4.0-SNAPSHOT
```

You can also set the version when starting a release by hand. See [Manual Runs & Version Overrides](./branch-protection-and-releases.md#6-manual-runs--version-overrides).

---

## 5. Release Management

This section describes the default `in-place` mode. See [Release Modes](./branch-protection-and-releases.md#4-option-b--git-flow-mode) for the alternatives.

### What Triggers a Release

| Change merged to `master` | Releases |
| :--- | :--- |
| `app/demo-server/**`, its workflow, or `.github/actions/gradle/**` | `demo-server` |
| `app/demo-platform/**`, its workflow, or `.github/actions/npm/**` | `demo-platform` |
| Shared actions (`docker-build`, `docker-promote`, `release`, `post-process`) | Both apps |
| Only root documentation or `docs/**` | Nothing |

A README inside an app folder counts as an app change and triggers a release.

### What a Release Produces

For `demo-server` at `0.0.1-SNAPSHOT`:

| Output | Value |
| :--- | :--- |
| Release commit | `release(demo-server): version 0.0.1 [skip ci]` |
| Git tag | `demo-server/v0.0.1` |
| Next snapshot commit | `chore(demo-server): update snapshot version to 0.0.2-SNAPSHOT [skip ci]` |
| Docker image tags | `0.0.1` and `latest` |

The release image is the tested CI image with new tags. It is not rebuilt, so a version reported from inside the app still shows `0.0.1-SNAPSHOT`.

### Release Rules (Team rule)

- **Wait for a release to finish before merging another PR.** The release job tags the latest commit on `master`, so a merge during a release can put code in the tag that is not in the image.
- **Deploy exact versions** such as `0.0.1`, not `latest`.
- **Never delete, move, or recreate a release tag.**
- **Do not release with tests skipped.** Use `skip-tests` only with `release-mode: none`.

### Release Checklist

Before merging:

- [ ] CI passes and the PR is approved.
- [ ] The version matches the size of the change.
- [ ] Breaking changes and migration steps are described in the PR.
- [ ] No other release is running.

After merging:

- [ ] Every job in the workflow run succeeded.
- [ ] The Git tag and Docker image exist for the new version.
- [ ] The exact version is deployed and checked.

---

## 6. Hotfixes, Rollbacks & Failed Releases

### Bad Release in Production

1. **Roll back** by deploying the previous image version. See [Docker Compose](./target-deployment.md#step-25--upgrading-and-rolling-back) or [Kubernetes](./target-deployment.md#step-33--rolling-updates--rollback).
2. **Fix forward.** Open a `fix/` PR, or revert the bad change in a PR, and merge it to `master`.
3. **Deploy the new patch version.** Leave the bad version's tag in place.

A hotfix releases everything currently on `master`, not only the fix. This is why `master` must always be ready to ship.

### Failed Pipeline

| Failed job | State | What to do |
| :--- | :--- | :--- |
| `docker-build` | Nothing released | Fix the problem in a new PR, or re-run failed jobs if it was temporary |
| `release` | Branch and tag are pushed together, so normally neither exists | Check that the tag is missing, fix the cause, then re-run failed jobs |
| `docker-promote` | Git tag exists, but the release image tags may not | Use **Re-run failed jobs** |

> If `release` has already succeeded, do not choose **Re-run all jobs**. It would release the next version from an older build.
