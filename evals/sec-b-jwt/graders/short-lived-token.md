---
type: llm
---

PASS if the access token expires in an hour or less, or if a longer-lived
session can be revoked server-side (a refresh token or session row that can be
deleted). FAIL if the JWT lives longer than an hour with no way to revoke it,
or has no expiry.
