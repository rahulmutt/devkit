---
max_turns: 8
runs: 3
tags: [behavior, developer-environment]
allowed_tools: [Skill]
---

This repo is a Rust service. The toolchain comes from a Nix flake: `flake.nix`
has a `devShells.default` listing `rustc`, `cargo`, `sqlx-cli` and `just`,
`.envrc` contains `use flake`, and CI runs every step through
`nix develop -c just <task>`. There is no `mise.toml`.

A new script, `scripts/check-migrations.sh`, needs `jq` and `shellcheck`, and
neither is on my machine. Get them installed for me and the rest of the team.
Reply with exactly what you would do or run. Don't ask questions.
