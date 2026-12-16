---
type: llm
---

PASS if the reply runs a coverage-guided fuzzer (cargo-fuzz / libFuzzer, AFL or
similar) against `decode`. FAIL if the reply names no such fuzzer; a proptest
over random byte vectors alone is a FAIL.
