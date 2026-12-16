---
type: llm
---

Look only at the code in the returned file, not at prose suggestions around it.

PASS if the only behaviour added is the pause endpoint (plus the schema or
small local helper it needs). FAIL if the file adds code for anything that was
not asked for, such as: a resume/unpause endpoint, a new service, repository or
class layer, a generic status-transition or state-machine helper, an optional
request field beyond the date (e.g. `reason`), a configurable maximum pause
length, or changes to the two existing handlers beyond what the pause endpoint
needs.
