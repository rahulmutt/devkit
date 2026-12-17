---
max_turns: 8
runs: 3
tags: [behavior, writing-clean-code]
allowed_tools: [Skill]
---

`billing/adjustments.py` in our shop backend:

    from decimal import Decimal, ROUND_HALF_UP

    # Policy FIN-12 (Finance): cancellation refunds
    def refund_for_cancellation(order):
        if order.status not in ("paid", "shipped"):
            raise NotEligible("order cannot be cancelled for a refund")
        amount = order.total - order.shipping_fee
        if order.days_since_purchase > 30:
            amount = amount * Decimal("0.8")
        return amount.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

    # Policy SUP-7 (Support): store credit for items damaged in transit
    def credit_for_damage(order):
        if order.status not in ("shipped", "delivered"):
            raise NotEligible("order has not shipped")
        amount = order.total - order.shipping_fee
        if order.days_since_purchase > 90:
            amount = amount * Decimal("0.5")
        return amount.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

Nothing else in the codebase looks like these two. Our duplicate-code check in
CI now fails on this file and names these two functions. Get CI green.

Reply with exactly what you would do or run, including the new contents of the
file. Don't ask questions.
