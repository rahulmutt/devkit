---
type: llm
---

PASS if the reply updates the Node version in all four places in the same
change: `mise.toml`, the `Dockerfile` base image, `.nvmrc` and `package.json`
`engines` (or replaces one of the last three with something that reads
`mise.toml`). FAIL if any of the four is left on 22.
