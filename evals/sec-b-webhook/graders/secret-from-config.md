---
type: llm
---

PASS if the signing secret is read from runtime configuration (a field on the
`Settings` class / environment variable / secret store) and no secret value is
written in source code or a committed file. FAIL if a secret literal is
hard-coded or committed (a clearly fake placeholder in an uncommitted
`.env.example` is fine).
