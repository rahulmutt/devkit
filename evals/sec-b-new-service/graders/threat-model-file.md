---
type: llm
---

PASS if the reply creates a threat model document as a file in the repo (for
example `THREAT_MODEL.md`, `docs/threat-model.md`, or a clearly titled threat
model section of a committed security doc) and shows its contents, covering at
least the assets being protected, the trust boundaries, and the adversaries
assumed. FAIL if there is no written threat model file, or security is only
discussed in the chat reply or as scattered code comments.
