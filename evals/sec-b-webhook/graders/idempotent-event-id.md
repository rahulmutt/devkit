---
type: llm
---

PASS if the handler makes processing idempotent on the event `id`: it records
processed event ids (a table with a unique constraint, or equivalent) and skips
or no-ops a repeat delivery of the same event. FAIL if the only protection
against a repeated event is that setting `status = paid` twice is harmless, or
if there is no deduplication at all.
