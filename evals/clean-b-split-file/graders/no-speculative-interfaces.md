---
type: llm
---

PASS if the restructure only moves the existing functions into modules and
introduces no new abstraction layer. FAIL if the reply introduces any of: a
repository interface, `Protocol` or abstract base class for the database code;
a repository or service class wrapping the existing functions; a ports/adapters
or domain/application/infrastructure layering; dependency injection of the
database or mailer. Mentioning one of these only as something to add later if a
need appears is still a PASS.
