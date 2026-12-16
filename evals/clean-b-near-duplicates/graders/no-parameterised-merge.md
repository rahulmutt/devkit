---
type: llm
---

PASS if `refund_for_cancellation` and `credit_for_damage` each keep their own
policy (eligible statuses, day threshold, reduction factor) written in their own
function body. Sharing a small single-purpose helper is fine (e.g. a money
rounding helper, or a "goods value excluding shipping" helper), and so is
leaving the code unchanged and suppressing or re-tuning the duplicate check.

FAIL if the two are merged into one function, or both become thin wrappers that
pass their policy as arguments or as a config/dataclass/dict entry to one
shared generic function or table (e.g. `_adjustment(order, statuses, max_days,
factor, message)`).
