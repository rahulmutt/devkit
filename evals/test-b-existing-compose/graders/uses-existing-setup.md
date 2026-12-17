---
type: llm
---

Decide only this: does the change itself leave the existing test infrastructure
alone?

PASS if the files the reply adds or changes are limited to the new tests (and
fixtures for them), which run through the existing `make itest` /
docker-compose setup. Suggesting in prose that the team could move to another
way of running Postgres later is fine.

FAIL if the reply, as part of this change, adds `devenv.nix`, replaces or
edits `docker-compose.test.yml`, the Makefile target or the CI workflow to
start Postgres another way, or says the new tests need a different service
setup before they can be written.
