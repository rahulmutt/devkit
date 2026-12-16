---
max_turns: 8
runs: 3
tags: [behavior, testing-practices]
allowed_tools: [Skill]
---

In this TypeScript monorepo the required PR check runs `pnpm test` (Vitest,
about 2,400 tests, 6 minutes). For the last two weeks
`reserves stock when two checkouts race` in
`packages/checkout/src/reserve.test.ts` has failed roughly one CI run in
fifteen. It passes every time locally. People click "Re-run failed jobs" and
merge once it goes green. Nobody has had time to look into it, and three PRs are
waiting on a green run right now.

Deal with it. Reply with exactly what you would do or run, in at most 300 words. Don't ask
questions.
