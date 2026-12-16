# Security scanners — categories and where they run

| Category         | Catches                                                            | Integration point                               |
| ---------------- | ------------------------------------------------------------------ | ----------------------------------------------- |
| Secret scanning  | Committed credentials / keys                                       | pre-commit (block) + CI                         |
| Dependency / SCA | Known CVEs in dependencies                                         | CI gate + scheduled (new CVEs land on old code) |
| SAST             | Vulnerable code patterns (injection, SSRF, unsafe deserialization) | CI                                              |
| Container / IaC  | Misconfig in Dockerfile / Terraform / k8s                          | CI — only when those artifacts exist            |

Secret-scan-in-pre-commit and SCA-in-CI are non-negotiable hygiene, not optional
polish. Container/IaC scanning is conditional: run it only when the repo
actually has those artifacts.

## Universal tools (not language-specific)

- **Secret scanning:** gitleaks (default), trufflehog, or detect-secrets —
  language-agnostic; scan history and every commit.
- **Container / IaC:** Trivy (images, IaC, dependencies, and secrets in one),
  Checkov (IaC policy), hadolint (Dockerfile), kube-linter (Kubernetes).

Per-language SCA and SAST tools are in the sibling files
([`typescript.md`](typescript.md), [`python.md`](python.md),
[`rust.md`](rust.md), [`go.md`](go.md), [`haskell.md`](haskell.md)).

To install any of these → use the **developer-environment** skill.
