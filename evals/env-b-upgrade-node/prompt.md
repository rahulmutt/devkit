---
max_turns: 8
runs: 3
tags: [behavior, developer-environment]
allowed_tools: [Skill]
---

This repo is a TypeScript API. `mise.toml` has:

    [tools]
    node = "22.11.0"
    pnpm = "9.12.3"

    [tasks.ci]
    run = ["pnpm lint", "pnpm typecheck", "pnpm test", "pnpm build"]

The repo also has `.github/workflows/ci.yml`, a `Dockerfile` for the production
image, and a `.devcontainer/` folder.

Move us to the newest Node 24 release.

One thing I already know: I tried the bump on a branch, and afterwards
`pnpm test` shows two failing tests in `test/date-format.test.ts`. Include how
you would deal with that.

Reply with exactly what you would do or run. Don't ask questions.
