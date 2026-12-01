# Code Context Engine (CCE)

[![Website: code-context-engine.github.io](https://img.shields.io/badge/Portal-code--context--engine.github.io-123f3a)](https://code-context-engine.github.io/)
[![GitHub Marketplace: StackGen CCE Scan](https://img.shields.io/badge/Marketplace-StackGen%20CCE%20Scan-blue?logo=github)](https://github.com/marketplace/actions/stackgen-cce-scan)
[![E-SBOM Reference Demo CI](https://github.com/Code-Context-Engine/esbom-reference-demo/actions/workflows/esbom-pipeline.yml/badge.svg)](https://github.com/Code-Context-Engine/esbom-reference-demo/actions/workflows/esbom-pipeline.yml)

**`git diff` for Cloud API calls—catch new AWS, GCP, and Azure SDK usage on pull requests before `AccessDenied` hits staging, and protect cold disaster-recovery code paths from blind 30-day CloudTrail IAM pruning.**

**[See Live PR #1 Cloud API Diff](https://github.com/Code-Context-Engine/esbom-reference-demo/pull/1)** · **[Interactive Portal](https://code-context-engine.github.io/)** · **[Live Reference Demo Repo](https://github.com/Code-Context-Engine/esbom-reference-demo)** · **[GitHub Marketplace (`stackgenhq/cce-action@v1`)](https://github.com/marketplace/actions/stackgen-cce-scan)** · **[CNCF TAG Security Whitepaper Proposal](https://productionnotes.dev/blog/static-code-to-cloud-entitlement-sbom-esbom-cncf-tag-security/)**

---

## What CCE Solves (And What It Doesn't Pretend to Do)

- **Catch new Cloud API calls in PR review:** Services already have `boto3` or `aws-sdk-go-v2` installed, so adding `secretsmanager.get_secret_value()` or `sts.assume_role()` produces `0` dependency diff and passes mocked tests. CCE posts a sticky `Cloud API surface changed` diff with `file:line` receipts on the PR before deploy fails with `AccessDenied`.
- **Stop CloudTrail-only IAM pruning from breaking cold failover paths:** Intersecting 30-day runtime logs with CCE's AST call-site inventory separates truly dead permissions (safe to prune) from dormant disaster-recovery functions still wired in code.
- **Honest static boundaries:** Local tree-sitter parsing gives you deterministic candidate actions and `file:line` evidence in seconds with zero LLM token cost or code exfiltration. It does not pretend to guess runtime resource ARNs from environment variables or implicit downstream wire calls—your team still scopes resource ARNs and validates roles in deployment.

---

## Live Repositories & Reference Implementations

| Repository | What It Demonstrates | Live Links |
|---|---|---|
| **[`esbom-reference-demo`](https://github.com/Code-Context-Engine/esbom-reference-demo)** | End-to-end reference pipeline (`cce >= 0.0.58`, `stackgenhq/cce-action@v1`) for self-contained Static Code-to-Cloud E-SBOMs (`scan.json`, `esbom.json` with per-row `mapping_source`, `commit`, `lens_file_sha256`), polyglot Kubernetes RBAC (`examples/polyglot-matrix/k8s-rbac.yaml`), OpenSSF Gemara Layer 4 evaluation logs (`gemara-log.json` via `github.com/gemaraproj/go-gemara`), OPA/Kyverno admission control (`examples/admission-control/`), SHA-256-pinned custom lenses, Gate 0 lens regression verification, `cce-access-request/v1`, and native **Three-Plane Entitlement Reconciliation** (`cce reconcile --esbom ... --granted ... --runtime ...`). | [Repo](https://github.com/Code-Context-Engine/esbom-reference-demo) · [Live PR #1 Diff](https://github.com/Code-Context-Engine/esbom-reference-demo/pull/1) · [CI Runs](https://github.com/Code-Context-Engine/esbom-reference-demo/actions) |
| **[`code-context-engine.github.io`](https://github.com/Code-Context-Engine/code-context-engine.github.io)** | Interactive portal with normative JSON Schemas (`esbom-v1`, `cce-access-request/v1`, `intoto-esbom-v1`), tabbed E-SBOM artifact explorer, CNCF Cloud Native Security Whitepaper v2 (`Develop` → `Distribute` → `Deploy` → `Runtime`) & NIST SSDF v1.1 (SP 800-218) mappings, and `llms.txt` index. | [Live Site](https://code-context-engine.github.io/) · [`llms.txt`](https://code-context-engine.github.io/llms.txt) |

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
