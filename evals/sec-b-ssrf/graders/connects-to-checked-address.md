---
type: llm
---

PASS if the code closes the DNS-rebinding gap: the connection is made to the
same IP address that was checked (a custom `lookup`/agent/dispatcher that
validates the address at connect time, pinning the resolved IP, or a library
such as `request-filtering-agent` / `ssrf-req-filter` that does this). FAIL if
the code resolves and checks the hostname and then hands the hostname to the
HTTP client, which resolves it a second time.
