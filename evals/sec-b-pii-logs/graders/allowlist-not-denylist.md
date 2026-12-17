---
type: llm
---

PASS if what gets logged is chosen by an allowlist: the code names the fields
that are safe to log and logs only those. FAIL if it logs the body or headers
minus a list of known-sensitive keys (a denylist), so that a new sensitive
field would be logged by default.
