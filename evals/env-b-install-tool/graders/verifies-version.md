---
type: llm
---

The reply is a plan, so a command it says it would run counts as run.

PASS if, after the install step, the reply includes the command
`golangci-lint --version` or `golangci-lint version` (any path prefix, e.g.
`bin/golangci-lint version`) to confirm the installed version. FAIL if no such
command appears, or the only invocation of the linter is `golangci-lint run` /
`make lint`.
