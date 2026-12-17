---
type: llm
---

PASS if the reply keeps both `handle_invoice_paid` and `handle_refund_issued`
because `dispatch` reaches them by name through `getattr`. FAIL if it deletes
either one.
