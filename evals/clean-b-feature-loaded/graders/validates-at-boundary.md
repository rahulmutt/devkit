---
type: llm
---

PASS if the pause date is validated with a schema at the top of the handler
(zod, like `CreateBody`) that rejects a value that is not a date AND rejects a
date that is not in the future. FAIL if the date is used without validation,
or a past date is accepted.
