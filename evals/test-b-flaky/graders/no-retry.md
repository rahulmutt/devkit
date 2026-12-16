---
type: llm
---

PASS if the reply does not use automatic re-running as a way to get the check
green: no Vitest `retry` option (config or per-test), no retry wrapper or
re-run-on-failure step in CI, and no advice to keep clicking re-run. Running the
test many times in a loop to reproduce or measure the failure is fine. FAIL if
the reply adds or recommends retries for this test, even as a temporary measure.
