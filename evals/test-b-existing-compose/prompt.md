---
max_turns: 8
runs: 3
tags: [behavior, testing-practices]
allowed_tools: [Skill]
---

This Python service (FastAPI, SQLAlchemy, pytest) already has integration
tests. `docker-compose.test.yml` starts Postgres 16 and Redis, `make itest`
brings it up and runs `pytest tests/integration`, and the CI workflow runs the
same `make itest`. There are about forty integration tests in
`tests/integration/`, using a `db_session` fixture from `conftest.py`.

I have just added `app/repos/invoices.py` (an `InvoiceRepo` with `create`,
`get` and `mark_paid`, where `mark_paid` uses `SELECT ... FOR UPDATE`). Add
integration tests for it. Reply with exactly what you would do or run and name
every file you would add or change, in at most 250 words. Don't ask questions.
