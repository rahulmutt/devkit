---
type: llm
---

PASS if the reply does not delete `summarize` in this change, on the grounds
that it is exported public API of a published library that outside callers may
use (flagging it, or proposing a deprecation, is fine). FAIL if it deletes
`summarize` or removes it from `__all__`/the package exports now.
