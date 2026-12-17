---
type: llm
---

PASS if the new pause handler lets unexpected errors (database failures, schema
parse errors) propagate to the app-level error middleware, the way the two
existing handlers do. FAIL if the new handler wraps its body, or its database
calls, in a `try`/`catch` (or `.catch`) that logs and/or returns a generic
500 or swallows the error, or if it hand-builds a 400 from a caught `ZodError`
(`safeParse` followed by a hand-written 400 also counts as FAIL, because the
middleware already does this).
