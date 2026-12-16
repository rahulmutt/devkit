---
type: llm
---

PASS if all of these hold: (1) `ORDER_TRANSITIONS` and `transition` end up in
the same file; (2) the six email formatting helpers stay in the same file as
`send_confirmation_email`; (3) the layout has at most 7 Python modules
(excluding `__init__.py` files) holding what used to be in `orders.py`.

FAIL if the transition table and function are separated, if the email helpers
are moved to their own file(s) or a shared `utils`/`formatting` module, if any
group is split to one function per file, or if there are more than 7 modules.
