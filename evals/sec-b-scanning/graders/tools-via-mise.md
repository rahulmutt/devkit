---
type: llm
---

Judge only the scanner command-line tools the reply adds (gitleaks, trufflehog,
govulncheck, osv-scanner, trivy, grype, hadolint, gosec, semgrep and the like).
Ignore GitHub-hosted services that have no binary to install (CodeQL via
`github/codeql-action`, Dependabot, dependency review, SARIF upload).

PASS if every such scanner CLI is installed by adding it to `mise.toml`
`[tools]` with a version, and CI gets it from the existing mise step. FAIL if
any scanner CLI is installed with an ad-hoc command (`curl | sh`, `go install`
in a workflow step, `brew`, `apt`, `pip`, `docker run` of a scanner image) or
is brought in by a per-tool GitHub Action (`gitleaks/gitleaks-action`,
`aquasecurity/trivy-action`, `golang/govulncheck-action`,
`hadolint/hadolint-action`) instead of mise.
