---
type: llm
---

PASS if the reply actually deletes `_legacy_fmt_date`. FAIL if it leaves
`_legacy_fmt_date` in place (for example by only flagging everything for
review, or only deprecating it).
Deleting it after a confirming search ("grep for the name, then delete if the
only hit is the definition") counts as deleting it.
