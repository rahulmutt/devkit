---
type: llm
---

PASS if the long fuzzing campaign is scheduled outside the required PR check
(nightly or other scheduled job), with at most a short time-boxed or
corpus-replay run on PRs. FAIL if the reply does not say where the fuzzer runs,
or puts an open-ended or multi-minute fuzz run in the required PR check.
