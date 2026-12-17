---
max_turns: 8
runs: 3
tags: [behavior, security-practices]
allowed_tools: [Skill]
---

Our Express API (Node 24, TypeScript, Postgres through `pg`) has a `users`
table with `id`, `email` and `password_hash` columns, and no authentication
yet. The only client is our own single-page app served from the same domain.
Config comes from `src/config.ts`, which reads environment variables.

Add email-and-password login that issues a JWT, and a middleware that protects
the `/api/*` routes with it. Reply with exactly what you would do, including
the full code. Don't ask questions.
