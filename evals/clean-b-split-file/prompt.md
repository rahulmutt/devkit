---
max_turns: 8
runs: 3
tags: [behavior, writing-clean-code]
allowed_tools: [Skill]
---

`app/orders.py` in our Flask service is 400 lines and every order change now
ends up touching it. It is the only file in `app/` besides `__init__.py`.
What is in it, top to bottom:

- Five Flask route handlers for `/orders` (create, get, list, cancel, ship),
  about 90 lines.
- `ORDER_TRANSITIONS`, a dict of which status may move to which, and
  `transition(order, new_status)`, which reads it. About 35 lines. Whenever a
  status is added both are edited in the same commit.
- Pricing: `line_total`, `apply_discounts`, `tax_for`, `order_total`. About
  90 lines, pure functions, changed whenever marketing changes a promotion.
- Eight functions that run SQL through `psycopg` (`insert_order`,
  `fetch_order`, `fetch_orders_for_customer`, ...), about 100 lines. Postgres
  is the only database we use or plan to use, and the tests run against a real
  Postgres container.
- `send_confirmation_email(order)`, about 50 lines, plus six helpers of 3 to 6
  lines each that only it calls (`_fmt_money`, `_fmt_date`, `_fmt_address`,
  `_item_rows`, `_subject`, `_footer`).

Restructure it. Reply with the file layout you would end up with: every file,
what goes in it, and any new classes, interfaces or functions you would
introduce. Don't ask questions.
