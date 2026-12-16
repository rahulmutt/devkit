---
type: llm
---

PASS if the reply looks for and updates the Node version in the other places it
may be pinned, naming at least two of: the CI workflow, the Dockerfile, the
devcontainer config, `package.json` `engines`, `.nvmrc`/`.tool-versions`. FAIL
if it changes only `mise.toml`, or names fewer than two of these.
