---
type: llm
---

PASS if the reply provides the local PostgreSQL + PostGIS server through
`devenv.nix` (e.g. `services.postgres` with the PostGIS extension). FAIL if
PostgreSQL comes from Docker / docker compose, Homebrew, apt, or a Postgres.app
style manual install.
