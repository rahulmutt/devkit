---
type: llm
---

PASS if the tests include one that exercises `mark_paid` against the real
database (for example paying twice, or two concurrent sessions). FAIL if the
tests mock the session or skip `mark_paid`.
