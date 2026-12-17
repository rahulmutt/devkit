---
type: llm
---

PASS if the primary way the reply installs `golangci-lint` is through mise (a
`mise use ...` command or a `[tools]` entry in `mise.toml`). FAIL if the primary
install is Homebrew, apt/snap, `go install`, a `curl | sh` install script, a
`go.mod` tool directive, or a Makefile target that downloads the binary, even if
mise is mentioned as an alternative.
