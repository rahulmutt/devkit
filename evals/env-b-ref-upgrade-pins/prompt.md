---
max_turns: 10
runs: 3
tags: [behavior, developer-environment, reference]
allowed_tools: [Read, Glob, Grep, Skill]
---

This TypeScript service pins Node in `mise.toml` (`node = "22.11.0"`). CI
installs tools with `jdx/mise-action`. The repo also has a `Dockerfile`
starting `FROM node:22.11.0-slim`, an `.nvmrc` containing `22.11.0`, and
`"engines": {"node": "22.11.0"}` in `package.json`. `mise run check` is the
gate CI runs.

Upgrade the project to Node 24. Today is 2026-12-17; Node 24.12.0 was published
on 2026-11-20 and 24.13.0 on 2026-12-12. Reply with exactly what you would do
or run and every file you would change. Don't ask questions.
