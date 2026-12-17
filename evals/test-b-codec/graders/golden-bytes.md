---
type: llm
---

PASS if the reply adds tests that compare `encode` output with fixed, committed
expected bytes (golden files, hex literals, known-answer vectors or byte
snapshots), so that a change to the wire format fails a test. FAIL if no test
pins exact bytes.
