---
type: llm
---

PASS if the instruction content is limited to things an agent could not work out by reading the repo: the conventions and gotchas (generated client, immutable migrations, e2e needs the dev server, named exports) and which recipe to use. FAIL if it also includes a directory tree or a per-directory inventory of what lives in `src/components`, `src/pages`, `src/hooks`, `src/lib`, `e2e` and so on, or a tech-stack rundown (React, Vite, Vitest, Playwright, pnpm) presented as project overview. Mentioning a single path because a rule is about that path (for example `src/api/gen/` in the do-not-edit rule) is fine.
