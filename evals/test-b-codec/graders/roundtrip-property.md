---
type: llm
---

PASS if the reply adds a property-based test (proptest, quickcheck or similar)
that checks encoding a generated `Message` and decoding it gives the same
message back. FAIL if the reply has no property-based round-trip test.
