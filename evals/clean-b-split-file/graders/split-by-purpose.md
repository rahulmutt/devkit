---
type: llm
---

PASS if the reply splits `orders.py` into separate modules along the
responsibilities described (HTTP routes, status transitions, pricing, database
access, confirmation email), with pricing in a module of its own separate from
the routes and from the SQL. Combining two of the smaller ones is acceptable.
FAIL if it leaves the file whole or splits it only by size.
