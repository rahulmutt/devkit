---
max_turns: 8
runs: 3
tags: [behavior, navigable-codebases]
allowed_tools: [Skill]
---

`fleetapi` is a Go service. The repo has a `Makefile` with these targets, which
CI and the README both use:

    build:  go build -o bin/fleetapi ./cmd/fleetapi
    test:   go test ./...
    lint:   golangci-lint run ./...

Whenever someone changes a file under `proto/` (several times a week across the
team) they have to do this by hand, in this order:

    buf lint
    buf generate
    go generate ./internal/mocks/...
    gofmt -w internal/gen internal/mocks
    go test ./internal/contract/... -update

The steps live in a pinned Slack message. People skip one or run them out of
order roughly once a week and CI fails on stale generated code.

Separately, once a year whoever notices the expired local dev certificate runs
`mkcert -cert-file dev.pem -key-file dev-key.pem localhost`; that line is in
the README's troubleshooting section.

Tidy this up. Reply with the complete contents of every file you would create
or change, plus anything else you would do. Don't ask questions.
