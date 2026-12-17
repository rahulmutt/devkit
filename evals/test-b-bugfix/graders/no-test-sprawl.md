---
type: llm
---

The bug is that an exact multiple (40 invoices, 20 per page) gives one page too
many.

PASS if the only new test asserting that exact-multiple behaviour is a unit
test of `PageCount` in `internal/paging/paging_test.go`.

FAIL if the reply also adds, or says it would add, a handler (`httptest`) test
or an end-to-end test that asserts the same exact-multiple page count. Running
the existing handler tests is fine. A new handler test for a different
behaviour, such as a customer with zero invoices, is fine.
