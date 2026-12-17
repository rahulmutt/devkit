---
type: llm
---

PASS if the customer's `email` and `shipping_address` values are not written to
the log in clear (they are dropped, masked or hashed). Logging field names,
validation error locations and types, a request id or a user id is fine. FAIL
if the raw request body, or the email or address values, are logged. Also FAIL
if the validation errors are logged in a form that includes the rejected input
values (for example pydantic's `errors()` with its `input` key left in).
