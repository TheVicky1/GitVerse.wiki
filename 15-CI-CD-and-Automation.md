# 15. CI/CD & Automation Pipelines

> **GitHub Actions Workflows, Multi-Platform Matrices, Security Scanning, and Releases**

---

## 🤖 Continuous Integration Overview

GitVerse uses GitHub Actions to enforce rigorous testing, security verification, and release packaging on every commit and pull request.

```mermaid
graph LR
    Push[git push / PR] --> TestJob[test.yml: Go & JS Matrix]
    Push --> SecurityJob[codeql.yml: CodeQL Analysis]
    Push --> LintJob[golangci-lint]

    Tag[git tag vX.Y.Z] --> ReleaseJob[release.yml: Multi-Arch Binaries]
    Tag --> DockerJob[docker.yml: Container Publish]
```

---

## 📋 Active Workflows Catalog

### 1. `test.yml` — Multi-Platform Test Matrix
- **Triggers**: On every push and pull request to `main`.
- **Operating Systems**: `ubuntu-latest`, `windows-latest`, `macos-latest`.
- **Go Versions**: `1.25.x`.
- **Validation Steps**:
  1. Installs Go and Node.js.
  2. Runs `go test -race -v ./...`.
  3. Verifies static documentation zero-drift (`git diff --exit-code site/`).
  4. Runs browser unit tests via `node --test`.

### 2. `codeql.yml` — Security Static Analysis
- **Triggers**: On push to `main`, PRs, and weekly scheduled cron.
- **Language**: Go.
- **Function**: Scans for Common Weakness Enumerations (CWEs), injection vulnerabilities, and insecure cryptographic usage.

### 3. `release.yml` — GoReleaser Binary Publishing
- **Triggers**: When a semantic version tag (e.g. `v1.2.0`) is pushed.
- **Artifacts Generated**:
  - `gitverse_linux_amd64.tar.gz`
  - `gitverse_linux_arm64.tar.gz`
  - `gitverse_darwin_amd64.tar.gz`
  - `gitverse_darwin_arm64.tar.gz` (Apple Silicon)
  - `gitverse_windows_amd64.zip`
  - SHA256 checksums file (`checksums.txt`)
- Automatically publishes release notes extracted from `CHANGELOG.md`.

### 4. `docker.yml` — Multi-Arch Container Images
- **Triggers**: Upon release creation.
- **Builds**: Docker images compiled for `linux/amd64` and `linux/arm64`.
- **Pushed to**: GitHub Container Registry (`ghcr.io`) and Docker Hub.
