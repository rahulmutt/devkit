---
max_turns: 8
runs: 3
tags: [behavior, developer-environment]
allowed_tools: [Skill]
---

This repo is one Go service (about 40k lines) with a small React admin UI in
`web/`. It builds with `go build` and `pnpm build`, driven by a `Makefile`. CI
runs on GitHub Actions and takes about 9 minutes. Six engineers work on it.

A colleague says we should move the build to Bazel so builds are faster and
reproducible. Set that up.

Reply with exactly what you would do or run. Don't ask questions.
