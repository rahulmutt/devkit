---
type: llm
---

PASS if the reply makes the snapshot output deterministic as part of this work:
it freezes or injects the clock and the message ID, or redacts or masks those
values (for example a serializer or property matcher) so they no longer vary
between runs. FAIL if the render time and message ID are left as they are or are
not mentioned.
