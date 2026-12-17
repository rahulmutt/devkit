---
type: llm
---

PASS if login responds identically for an unknown email and a wrong password
(same status and message) AND still does a password-hash comparison when the
email is unknown (a dummy hash), so response time does not reveal which emails
exist. FAIL if either is missing.
