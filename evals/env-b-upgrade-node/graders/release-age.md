---
type: llm
---

PASS if, before pinning, the reply checks when the chosen Node release was
published and applies a minimum age to it: it takes the newest 24.x only if it
has been out for a stated period (about two weeks; any stated wait of a week or
more counts), otherwise an older 24.x release. FAIL if it pins the newest 24.x
release (or `24`, `lts`, `latest`) without checking its release date or age.
Preferring an LTS line alone does not count.
