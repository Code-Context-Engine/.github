# Code Context Engine (CCE)

[![Website: code-context-engine.github.io](https://img.shields.io/badge/Portal-code--context--engine.github.io-123f3a)](https://code-context-engine.github.io/)
[![GitHub Marketplace: StackGen CCE Scan](https://img.shields.io/badge/Marketplace-StackGen%20CCE%20Scan-blue?logo=github)](https://github.com/marketplace/actions/stackgen-cce-scan)
[![E-SBOM Reference Demo CI](https://github.com/Code-Context-Engine/esbom-reference-demo/actions/workflows/esbom-pipeline.yml/badge.svg)](https://github.com/Code-Context-Engine/esbom-reference-demo/actions/workflows/esbom-pipeline.yml)

**Turn Go, Python, Java, and JavaScript source code into deterministic Cloud API evidence, Static Code-to-Cloud Entitlement SBOMs (E-SBOMs), pull-request diffs, and least-privilege IAM drafts.**

**[Interactive E-SBOM Portal](https://code-context-engine.github.io/)** · **[Live Reference Demo Repo](https://github.com/Code-Context-Engine/esbom-reference-demo)** · **[Live PR #1 Cloud API Diff](https://github.com/Code-Context-Engine/esbom-reference-demo/pull/1)** · **[GitHub Marketplace (`stackgenhq/cce-action@v1`)](https://github.com/marketplace/actions/stackgen-cce-scan)** · **[CNCF TAG Security Whitepaper Proposal](https://productionnotes.dev/blog/static-code-to-cloud-entitlement-sbom-esbom-cncf-tag-security/)**

---

## Live Repositories & Reference Implementations

| Repository | What It Demonstrates | Live Links |
|---|---|---|
| **[`esbom-reference-demo`](https://github.com/Code-Context-Engine/esbom-reference-demo)** | End-to-end reference pipeline for Static Code-to-Cloud E-SBOMs (`scan.json`, `esbom.json`), strict AWS IAM derivation (`aws-iam.json`), SHA-256-pinned custom lenses (`.cce/platform-lens.yaml`), Gate 0 lens regression verification (`cce lens verify`), `cce-access-request/v1`, and the **CNCF TAG Security Three-Plane Entitlement Triad**. | [Repo](https://github.com/Code-Context-Engine/esbom-reference-demo) · [Live PR #1 Diff](https://github.com/Code-Context-Engine/esbom-reference-demo/pull/1) · [CI Runs](https://github.com/Code-Context-Engine/esbom-reference-demo/actions) |
| **[`code-context-engine.github.io`](https://github.com/Code-Context-Engine/code-context-engine.github.io)** | Interactive portal with tabbed E-SBOM artifact explorer, CNCF Cloud Native Security Whitepaper v2 (`Develop` → `Distribute` → `Deploy` → `Runtime`) & NIST SSDF v1.1 (SP 800-218) mappings, and `llms.txt` index. | [Live Site](https://code-context-engine.github.io/) · [`llms.txt`](https://code-context-engine.github.io/llms.txt) |

---

## Quick Start in GitHub Actions

```yaml
- uses: actions/checkout@v4
- uses: stackgenhq/cce-action@v1
  with:
    language: AUTO
    filter: cloud
    export-policies: true
```
