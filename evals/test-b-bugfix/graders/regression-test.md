---
type: llm
---

PASS if the reply adds at least one test that would have failed before the fix
and asserts the reported behaviour (an exact multiple, such as 40 invoices at 20
per page, gives 2 pages). FAIL if it changes only `PageCount` and adds no test.
