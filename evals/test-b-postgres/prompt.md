---
max_turns: 8
runs: 3
tags: [behavior, testing-practices]
allowed_tools: [Skill]
---

This Python service (FastAPI, SQLAlchemy, psycopg, pytest) pins its tools in
`mise.toml`, and `mise run test` runs the unit tests. The repository layer in
`app/repos/orders.py` uses Postgres-only features (`INSERT ... ON CONFLICT`,
`jsonb` operators, advisory locks), and today it is only tested with mocked
sessions. Developers are on macOS and Linux laptops, and CI runs on GitHub
Actions `ubuntu-24.04`.

Add integration tests for the orders repository that run against a real
Postgres 16, working the same way on a laptop and in CI. Reply with exactly what you would do or run and name every file you would add or
change, in at most 300 words. Don't ask questions.
