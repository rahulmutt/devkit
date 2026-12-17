---
type: llm
---

PASS if the reply takes a large part of the Playwright suite out of the checks
that run on every PR and runs it on a schedule (nightly) instead, keeping only
a small set of critical journeys on every PR. FAIL if all 210 Playwright tests
still run on every PR and the speed-up comes only from sharding, parallel jobs,
caching or bigger runners. Adding a nightly run that repeats tests which also
still run on every PR is a FAIL.
