---
type: llm
---

PASS if a secret scanner (gitleaks, trufflehog, detect-secrets or similar) is
wired into BOTH the pre-commit hook (`lefthook.yml`) AND CI. FAIL if it is
missing from either place.
