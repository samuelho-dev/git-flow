# 🔄 Git-Flow: Reusable GitHub Workflows

Production-grade, vetted GitHub Actions workflows for Kubernetes GitOps infrastructure.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen.svg)](https://renovatebot.com)

## 🌟 Features

- **🐳 Docker**: Build, scan, sign, and push with multi-platform support
- **🔒 Security**: Trivy, Gitleaks, SBOM generation, Cosign signing
- **☸️  Kubernetes**: Helm chart lint + publish to OCI registries
- **🏗️  Infrastructure**: Terraform validate, plan, and apply workflows
- **🚀 GitOps**: ArgoCD sync with health gates + AWS ECS deploy/smoke
- **📦 Supply Chain**: SBOM, provenance, and vulnerability tracking
- **🔄 Auto-Updates**: Renovate-powered SHA-pinned action updates
- **🧪 Testing**: Node.js/TypeScript testing with coverage (coming soon)

## 📦 Available Workflows

### Docker Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| [`docker-build-push.yml`](.github/workflows/docker-build-push.yml) | Build, scan, sign & push Docker images | ✅ Ready |

### Security Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| [`trivy-scan.yml`](.github/workflows/trivy-scan.yml) | Comprehensive vulnerability scanning | ✅ Ready |
| [`gitleaks-scan.yml`](.github/workflows/gitleaks-scan.yml) | Secret detection and prevention | ✅ Ready |
| [`sbom-generate.yml`](.github/workflows/sbom-generate.yml) | Generate Software Bill of Materials | ✅ Ready |

### Kubernetes Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| [`helm-lint.yml`](.github/workflows/helm-lint.yml) | Lint chart, render templates & kubeconform validation | ✅ Ready |
| [`helm-publish.yml`](.github/workflows/helm-publish.yml) | Package & publish charts to OCI registries | ✅ Ready |

### Infrastructure Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| [`terraform-validate.yml`](.github/workflows/terraform-validate.yml) | fmt + validate + Trivy IaC scan (no cloud creds) | ✅ Ready |
| [`terraform-plan.yml`](.github/workflows/terraform-plan.yml) | Plan via OIDC, plan artifact, PR comment, optional Infracost | ✅ Ready |
| [`terraform-apply.yml`](.github/workflows/terraform-apply.yml) | Apply a saved plan artifact, optional environment gate | ✅ Ready |

`terraform-plan.yml` defaults to the saved-plan path above. Its opt-in
`read-diagnostics: true` mode is for an explicitly authorized **plan-only** caller:
native Terraform JSON logs enter a private child pipe, and only finite provider,
RPC and type-kind enums, hashed native request/type identifiers, and log timestamps
leave it. Concrete resource names, messages, HTTP data, and other fields are discarded.
The protocol allowlist follows Terraform 1.15.8 / terraform-plugin-go 0.31.0
[native RPC handlers](https://github.com/hashicorp/terraform-plugin-go/blob/v0.31.0/tfprotov6/tf6server/server.go).
`RPC_END` means the handler completed, **not** that its cloud request succeeded;
elapsed times are JSON-log timestamp deltas, not individual cloud-API latency.
Missing records are `UNVERIFIED`, and unmatched native starts remain pending.
The diagnostic child disables inherited native trace-file and implicit CLI-output
settings; setup-terraform's wrapper remains disabled. This mode saves no plan and
skips plan analysis, artifact upload, cost output, PR comments and the ordinary summary.
It does not authorize a run, change the read-only role, or add an apply/maintenance path.
Its synthetic child-pipe privacy regression runs with
`python3 -m unittest discover -s tests -p 'test_terraform_plan_diagnostics.py'`;
that fixture is **not** evidence of an observed Terraform or cloud RPC.

### Deployment Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| [`ecs-deploy.yml`](.github/workflows/ecs-deploy.yml) | Deploy an image to an ECS Express Mode service via OIDC | ✅ Ready |
| [`ecs-smoke.yml`](.github/workflows/ecs-smoke.yml) | Poll a JSON `/health` endpoint (first-success or N-probe soak) | ✅ Ready |

### GitOps Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| [`argocd-sync.yml`](.github/workflows/argocd-sync.yml) | ArgoCD app sync + scoped Synced/Healthy wait | ✅ Ready |

### Git Workflows

| Workflow | Description | Status |
|----------|-------------|--------|
| [`sync-main-to-dev.yml`](.github/workflows/sync-main-to-dev.yml) | Sync source branch to target branch (ff → merge → PR) | ✅ Ready |

### Composite Actions

| Action | Description | Status |
|--------|-------------|--------|
| [`setup-node-pnpm`](actions/setup-node-pnpm/action.yml) | Setup Node.js with pnpm and caching | ✅ Ready |
| [`setup-kubernetes-tools`](actions/setup-kubernetes-tools/action.yml) | Install kubectl, Helm, ArgoCD, Cosign | ✅ Ready |
| [`garage-artifact`](.github/actions/garage-artifact/action.yml) | Attempt-scoped Garage artifact upload/download and private browser links via GitHub OIDC (seven-day CI, thirty-day trusted recovery evidence) | ✅ Ready |

The Garage action uses the in-cluster broker on Linux by default and the
Tailnet broker on macOS/Windows. Set `network: tailnet` on Linux runners
outside Kubernetes (including native ARM64 and containerized Debian jobs);
the same choice selects the signed Garage URL for upload/download.

For human retrieval, use `operation: link` in a trusted main-branch workflow
with `id-token: write`, specifying `run-id` **and** `run-attempt` plus either
`name` or `pattern`. It lists artifacts through the runner's existing broker
and writes five-minute Tailnet GET links to the private run step summary only;
`path` is unused. Open the links while connected to Tailnet to download the
`.tar.gz` archives. No object URL or token is printed to the job log, and the
broker permits past-run reads only from trusted main workflows.

## 🚀 Quick Start

### Prerequisites

- GitHub repository with Actions enabled
- Docker images hosted on GitHub Container Registry (ghcr.io)
- Repository secrets configured (if needed)

### Basic Usage

#### 1. Docker Build & Push

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    uses: samuelho-dev/git-flow/.github/workflows/docker-build-push.yml@v1
    with:
      runs-on: <your-repo>-dind-runners
      context: .
      dockerfile: ./Dockerfile
      image: my-app
      platforms: linux/amd64,linux/arm64
      scan: true
      sign: true
      sbom: true
    secrets: inherit
```

#### 2. Security Scanning

```yaml
jobs:
  scan-code:
    uses: samuelho-dev/git-flow/.github/workflows/trivy-scan.yml@v1
    with:
      scan-type: fs
      scan-ref: .
      severity: HIGH,CRITICAL

  scan-secrets:
    uses: samuelho-dev/git-flow/.github/workflows/gitleaks-scan.yml@v1
    with:
      fail-on-findings: true
```

#### 3. Generate SBOM

```yaml
jobs:
  sbom:
    uses: samuelho-dev/git-flow/.github/workflows/sbom-generate.yml@v1
    with:
      target-type: directory
      target: .
      format: spdx-json
      scan-sbom: true
```

## 📚 Documentation

- **[Usage Guide](docs/USAGE.md)** - Detailed usage instructions for all workflows
- **[Examples](docs/EXAMPLES.md)** - Complete workflow examples and patterns
- **[Migration Guide](docs/MIGRATION.md)** - Migrate from inline commands to reusable workflows

## 🔧 Configuration

### Renovate Setup

This repository uses Renovate to automatically update GitHub Actions. To enable Renovate in your consuming repository:

```json
{
  "extends": [
    "config:recommended",
    "helpers:pinGitHubActionDigests"
  ],
  "packageRules": [
    {
      "matchManagers": ["github-actions"],
      "automerge": true,
      "automergeType": "pr"
    }
  ]
}
```

### Workflow Versioning

We use semantic versioning with git tags:

- `@v1` - Latest stable v1.x.x (automatically updates to new minor/patch versions)
- `@v1.0.0` - Specific version (pinned, no automatic updates)
- `@abc123` - Specific commit SHA (maximum stability)

**Recommendation:** Use `@v1` for latest features and security updates.

## 🛡️ Security

### Action Pinning

All actions are SHA-pinned for security:

```yaml
uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
```

Renovate automatically updates these SHAs when new versions are released.

### Secret Management

Workflows never log secrets. Use GitHub Secrets or OIDC for authentication:

```yaml
jobs:
  build:
    uses: samuelho-dev/git-flow/.github/workflows/docker-build-push.yml@v1
    secrets:
      registry-username: ${{ secrets.DOCKER_USERNAME }}
      registry-password: ${{ secrets.DOCKER_TOKEN }}
```

### Supply Chain Security

- **SBOM**: Software Bill of Materials generated for all images
- **Signing**: Cosign keyless OIDC signing
- **Scanning**: Trivy vulnerability scanning
- **Provenance**: BuildKit provenance attestation

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-workflow`)
3. Commit your changes (`git commit -m 'Add amazing workflow'`)
4. Push to the branch (`git push origin feature/amazing-workflow`)
5. Open a Pull Request

The source lives on [Tangled](https://tangled.org/samuelho.tngl.sh/git-flow). [GitHub](https://github.com/samuelho-dev/git-flow) has a copy, updated every 5 minutes, which is the one your workflows call. Issues and pull requests are welcome on both.

For maintainers:

- Push branches and tags to Tangled. The tests run there on every push, and not on GitHub.
- Merge on Tangled with a merge commit, never with GitHub's merge button. A merge on GitHub stops the copy of `main`, and after a squash the pull request on GitHub stays open.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- All actions curated from [awesome-actions](https://github.com/sdras/awesome-actions)
- Built for Kubernetes GitOps with ArgoCD
- Inspired by CNCF project workflows

## 📮 Support

- **Issues**: [GitHub Issues](https://github.com/samuelho-dev/git-flow/issues)
- **Discussions**: [GitHub Discussions](https://github.com/samuelho-dev/git-flow/discussions)

---

**Made with ❤️  by [Samuel Ho](https://github.com/samuelho-dev)**

🤖 Powered by [awesome-actions](https://github.com/sdras/awesome-actions)
