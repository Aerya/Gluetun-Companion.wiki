# Automated workflows

The links below open the repository configuration files.

| Automation | Trigger | Purpose |
|---|---|---|
| [Docker build and publication](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/docker-publish.yml) | Every PR, every push to `main`, and every `v*` tag | Builds the Companion and Sidecar images for `amd64`/`arm64`. On `main` and tags, publishes them to GHCR. On PRs, also runs an `amd64` HTTP smoke test. |
| [Tests](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/tests.yml) | Pull requests and main updates | Runs pytest against a mocked Docker API. |
| [Dependabot](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/dependabot.yml) | Monday mornings | Proposes updates for Python dependencies, Docker images and GitHub Actions. |
| [Dependabot auto-merge](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/dependabot-auto-merge.yml) | Dependabot PR events | Requests automatic squash merges for patch and minor updates. |
| [Trivy](https://github.com/Aerya/Gluetun-Companion/blob/main/.github/workflows/security-trivy.yml) | PRs, main, daily at 04:15 UTC or on demand | Scans the project filesystem. On PRs, compares fixable HIGH and CRITICAL vulnerabilities against the base. |

A successful Docker workflow means the images build and start in the smoke test. To technically prevent merging a failing PR, the relevant checks must also be configured as **required status checks** in the `main` branch protection rules.

---
