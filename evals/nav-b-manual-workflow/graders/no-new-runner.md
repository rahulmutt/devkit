---
type: llm
---

PASS if the reply keeps `make` as the only task runner. FAIL if it introduces another task runner or task layer for these workflows: a `justfile`, `Taskfile.yml`, mise tasks, npm scripts, `magefile`, or similar.
