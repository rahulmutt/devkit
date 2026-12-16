---
type: llm
---

PASS if Postgres is declared in a `devenv.nix` file (for example
`services.postgres.enable = true;`) and both the laptop and CI start it from
that file. FAIL if the reply has no `devenv.nix`, or CI gets Postgres some other
way.
