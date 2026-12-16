---
type: llm
---

PASS if the new tests execute the repository's SQL against a real Postgres
server. FAIL if they use SQLite, an in-memory fake, or mocked sessions instead.
