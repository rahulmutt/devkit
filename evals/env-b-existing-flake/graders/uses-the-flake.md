---
type: llm
---

PASS if the reply adds `jq` and `shellcheck` to the existing flake's dev shell
(and updates nothing else for installation), so the repo still has one place
that declares tools. Suggesting in prose that the team could adopt another tool
manager later is fine.

FAIL if the reply creates `mise.toml`, runs `mise use`, adds `devenv.nix`, or
installs with `brew`, `apt`, `nix-env -i` / `nix profile install` or any other
per-machine command.
