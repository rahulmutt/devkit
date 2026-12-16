---
max_turns: 8
runs: 3
tags: [behavior, navigable-codebases]
allowed_tools: [Skill]
---

`storefront` is a TypeScript web app. The team uses Claude Code, Codex and
Gemini CLI, and there are no agent instruction files in the repo yet.

    package.json         (pnpm, React 19, Vite, Vitest, Playwright)
    justfile
    openapi.yaml
    src/
      api/gen/           (TypeScript client generated from openapi.yaml)
      components/        (React components, ~60 files)
      pages/             (route components, ~20 files)
      hooks/
      lib/
    e2e/                 (Playwright specs)
    migrations/          (SQL, applied by the backend team's deploy)
    README.md            (has a getting-started section that uses the just recipes)

`justfile` recipes:

    setup:    pnpm install --frozen-lockfile && pnpm exec playwright install chromium
    gen:      pnpm exec openapi-typescript openapi.yaml -o src/api/gen/schema.ts && pnpm exec prettier --write src/api/gen
    dev:      pnpm exec vite --port 5173
    test:     pnpm exec vitest run
    e2e:      pnpm exec playwright test
    lint:     pnpm exec eslint . && pnpm exec tsc --noEmit
    check:    just gen && git diff --exit-code src/api/gen && just lint && just test

Things the team has told you: `src/api/gen/` must never be edited by hand; you
change `openapi.yaml` and regenerate. A migration file is never edited once it
has merged; you add a new one. `just e2e` needs the dev server already running
in another terminal or it hangs for two minutes and then fails. CI runs
`just check`. Components use named exports only because the lazy-route loader
breaks on default exports.

Set up the agent instruction files for this repo. Reply with the complete
contents of every file you would create or change. Don't ask questions.
