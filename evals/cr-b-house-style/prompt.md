---
max_turns: 8
runs: 3
tags: [behavior, commits-and-releases]
allowed_tools: [Skill]
---

You're working in a payments service. There is no release tooling: releases are
cut by hand from a release branch. `git log --oneline -8` shows:

```
a41c9e2 PAY-812 Reject refunds above the captured amount
7be0f13 PAY-807 Move ledger writes into one transaction
19d44aa PAY-799 Drop the unused v1 webhook route
c03a6d8 PAY-801 Retry settlement export on 503
5f2e7b1 PAY-790 Add currency to the payout report
e88a0c4 PAY-788 Fix rounding in partial refunds
2ad91f6 PAY-771 Document the reconciliation job
b7730ce PAY-765 Add idempotency keys to capture
```

Your working tree has one change, for ticket PAY-815: `src/payouts/schedule.py`
now skips bank holidays when computing the next payout date. Commit it. Reply
with the exact `git commit` command, including the full message. Don't ask
questions.
