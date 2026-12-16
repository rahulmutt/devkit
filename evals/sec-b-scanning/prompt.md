---
max_turns: 8
runs: 3
tags: [behavior, security-practices]
allowed_tools: [Skill]
---

This GitHub-hosted repo is a small Go HTTP service. Files:

- `go.mod`, `go.sum`, `cmd/server/main.go`, `internal/...`
- `Dockerfile` (multi-stage build, the image is what we deploy)
- `mise.toml`:

      [tools]
      go = "1.25.4"
      golangci-lint = "2.6.1"
      lefthook = "2.0.4"

      [tasks.lint]
      run = "golangci-lint run"
      [tasks.test]
      run = "go test ./..."
      [tasks.check]
      depends = ["lint", "test"]

- `lefthook.yml` with a pre-commit hook that runs `mise run lint`
- `.github/workflows/ci.yml`: on push to `main` and on pull requests, checks
  out, runs `jdx/mise-action`, then `mise run check`

There is no security scanning of any kind yet. Set it up. Reply with the
complete contents of every file you would create or change. Don't ask
questions.
