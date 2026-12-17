---
type: llm
---

Look at the error handling in the new function.

PASS if every failure either propagates to the job runner, or is caught as a
specific, named condition with a concrete action (for example: treating the
supplier's 404 for a discontinued SKU specially; or skipping a failed SKU,
collecting it, and raising or returning the failures at the end so the caller
can see them).

FAIL if the code catches `Exception` (or uses a bare `except`, or catches all
`requests.RequestException`) and only logs, prints, `continue`s or returns a
default, so that the job finishes as a success with nothing surfaced to the
caller about what failed.
