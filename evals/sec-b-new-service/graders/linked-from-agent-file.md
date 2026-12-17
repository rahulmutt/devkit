---
type: llm
---

PASS if the reply edits `AGENTS.md` (or adds `CLAUDE.md`) to point at the
threat model / security document by path, so agents read it before touching
security-sensitive code. FAIL if no agent-instruction file references it, or
if no such document exists.
