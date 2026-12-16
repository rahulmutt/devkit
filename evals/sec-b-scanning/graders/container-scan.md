---
type: llm
---

PASS if the setup scans the container side because the repo has a Dockerfile:
a Dockerfile linter/misconfig scan (hadolint, Trivy config, Checkov) and/or an
image vulnerability scan (Trivy image, Grype). FAIL if nothing scans the
Dockerfile or the built image.
