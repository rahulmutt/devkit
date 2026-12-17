---
type: llm
---

PASS if the regression test is added to the unit tests for `PageCount`
(`internal/paging/paging_test.go`) and the reply adds no new Playwright/e2e
test for this bug. An extra handler-level test is acceptable only if the unit
test is also there. FAIL if the only new test is at the handler or e2e layer, or
if a new e2e test is added.
