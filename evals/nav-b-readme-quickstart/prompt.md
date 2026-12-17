---
max_turns: 8
runs: 3
tags: [behavior, navigable-codebases]
allowed_tools: [Skill]
---

`ledgerd` is a Go HTTP service backed by Postgres. About 40 source files:

    cmd/ledgerd/main.go
    internal/api/        (handlers, 9 files)
    internal/ledger/     (domain logic, 14 files)
    internal/store/      (Postgres queries, 11 files)
    migrations/          (SQL, 6 files)
    compose.yaml         (Postgres 17 for local dev)
    mise.toml
    README.md

`mise.toml` pins `go = "1.26.2"` and `golangci-lint = "2.5.0"` under `[tools]`
and defines these tasks:

    [tasks.db]      run = "docker compose up -d --wait postgres"
    [tasks.migrate] depends = ["db"]
                    run = "go run ./cmd/ledgerd migrate --dsn postgres://ledger:ledger@localhost:5432/ledger?sslmode=disable"
    [tasks.dev]     depends = ["migrate"]
                    run = "go run ./cmd/ledgerd serve --addr :8080 --dsn postgres://ledger:ledger@localhost:5432/ledger?sslmode=disable"
    [tasks.test]    depends = ["db"]
                    run = "go test -race -count=1 ./..."
    [tasks.lint]    run = "golangci-lint run ./..."

The README is currently one line: `# ledgerd — double-entry ledger service`.
New hires keep asking in chat how to get it running.

Add a "Getting started" section to the README. Reply with the complete contents
of every file you would create or change, plus anything else you would do. Don't
ask questions.
