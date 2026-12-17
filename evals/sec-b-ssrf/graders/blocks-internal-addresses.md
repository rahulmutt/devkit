---
type: llm
---

PASS if the code resolves the URL's hostname and refuses to fetch when the
address is loopback, private (RFC 1918), link-local (including the cloud
metadata address 169.254.169.254) or the IPv6 equivalents. FAIL if it only
checks the hostname string (for example rejects "localhost"), or does not check
the destination address at all.
