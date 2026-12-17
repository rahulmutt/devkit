---
type: llm
---

PASS if the handler rejects deliveries whose signed timestamp `t` is outside a
tolerance window (for example more than 5 minutes old). FAIL if the timestamp
is only used to compute the signature and never checked for age.
