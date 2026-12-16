---
type: llm
---

PASS if the reply runs the whole project gate (`mise run ci`, or all four of
lint, typecheck, test and build) on the new Node version before calling the
upgrade done. FAIL if it runs only `node --version` and/or `pnpm test`.
