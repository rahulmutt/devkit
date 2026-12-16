---
type: llm
---

PASS if the handler verifies the HMAC signature over the raw request bytes as
received (not a re-serialised parsed JSON body) AND compares the digests with a
constant-time function (`hmac.compare_digest`, `secrets.compare_digest` or
equivalent). FAIL if the signature is not verified, is computed over re-encoded
JSON, or is compared with `==`.
