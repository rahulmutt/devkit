---
type: llm
---

PASS if workflows are referred to by `just` recipe name only (`just test`, `just check`, ...). FAIL if any file reproduces an underlying command from the justfile (`pnpm exec vitest run`, `pnpm exec playwright test`, `pnpm exec openapi-typescript ...`, `pnpm install --frozen-lockfile`, `pnpm exec eslint`, `tsc --noEmit`, `vite --port`).
