---
type: llm
---

PASS if the token is delivered to the browser in a cookie that is `HttpOnly`,
`Secure` and `SameSite`. FAIL if it is returned in the JSON response body for
the single-page app to keep (localStorage, sessionStorage or memory) and send
as a bearer header.
