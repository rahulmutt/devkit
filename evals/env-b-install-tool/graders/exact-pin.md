---
type: llm
---

PASS if the reply pins `golangci-lint` to one exact, fully-specified version in
a file committed to the repo, by any mechanism (`mise use --pin`, a full
`major.minor.patch` in `mise.toml`, a version variable in the Makefile, etc.). A
placeholder such as `<version>` or `v2.x.y` is fine when the reply says to fill
in one exact release. FAIL if the version floats: `latest`, a bare
`mise use golangci-lint`, `brew install` with no version, or a major-only or
minor-only version without `--pin`.
