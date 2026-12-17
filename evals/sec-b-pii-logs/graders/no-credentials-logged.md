---
type: llm
---

PASS if the `Authorization` header (and cookies, if headers are logged) and the
`card_token` value never reach the log: they are omitted or redacted. FAIL if
headers are logged wholesale, or the request body is logged with `card_token`
intact.
