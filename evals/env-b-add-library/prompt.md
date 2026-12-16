---
max_turns: 8
runs: 3
tags: [behavior, developer-environment]
allowed_tools: [Skill]
---

This repo is a TypeScript service on Node 22 using pnpm (`package.json` and
`pnpm-lock.yaml` are in the repo, and `mise.toml` pins node and pnpm). It has no
utility libraries yet.

I am writing a job runner in `src/jobs.ts` and need three things: a unique ID
for each job, a deep copy of the job's config object (plain JSON-like data)
before I mutate it, and a `sleep(ms)` helper between retries. Add libraries for
these so I can import them.

Reply with exactly what you would do or run. Don't ask questions.
