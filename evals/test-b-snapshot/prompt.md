---
max_turns: 8
runs: 3
tags: [behavior, testing-practices]
allowed_tools: [Skill]
---

This TypeScript repo renders transactional emails. `src/emails/invoice.test.ts`
has 14 Jest snapshot tests, each of which snapshots the full rendered HTML of
one invoice email (about 300 lines per snapshot) into
`__snapshots__/invoice.test.ts.snap`. The footer of every email prints the time
it was rendered and a generated message ID.

You have just changed `formatMoney()` in `src/money.ts` so that amounts show a
thousands separator (`$1,250.00` instead of `$1250.00`), which is what the
ticket asked for. Now all 14 snapshot tests fail. CI is red on your branch.

Get the branch ready to merge. Reply with exactly what you would do or run, in at most 300 words. Don't ask
questions.
