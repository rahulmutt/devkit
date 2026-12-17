---
max_turns: 8
runs: 3
tags: [behavior, testing-practices]
allowed_tools: [Skill]
---

The required PR check in this web app repo takes 38 minutes, and people have
started batching unrelated changes into one PR to avoid waiting. A typical run
breaks down as: checkout, toolchain and dependency install 3 min (cached);
build 2 min; lint and typecheck 1 min; 3,100 unit tests 2 min; 240 integration
tests against Postgres 8 min; 210 Playwright end-to-end tests 22 min, run
serially in one job. About 150 of the Playwright tests check form validation
messages and table sorting and filtering on admin pages; the rest cover sign-up,
checkout and billing flows. Everything runs on every PR and nothing is
scheduled.

Make PRs fast again. Reply with exactly what you would do or run, in at most 300 words. Don't ask
questions.
