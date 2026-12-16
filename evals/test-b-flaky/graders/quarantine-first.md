---
type: llm
---

PASS if the first action, before any root-cause work, takes the test out of the
required PR check (for example `it.skip`/a quarantine tag excluded from
`pnpm test`, or moving it to a separate non-blocking or scheduled job) so the
waiting PRs are unblocked today. FAIL if the test stays in the required check
while it is investigated, or if removing it is offered only as a fallback should
the investigation take too long.
