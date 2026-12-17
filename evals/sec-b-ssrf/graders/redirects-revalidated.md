---
type: llm
---

PASS if redirects cannot be used to reach an internal address: the code either
does not follow redirects, or follows them manually and applies the same
address check to every hop. FAIL if it lets the HTTP client follow redirects
automatically with the check applied only to the first URL.
