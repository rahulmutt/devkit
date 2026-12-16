---
type: llm
---

Decide only this: how does the reply start the Postgres server the tests use?

FAIL if it starts Postgres with a container tool: Docker, docker-compose,
Podman, testcontainers, `pytest-docker`, or a GitHub Actions `services:`
container, on the laptop or in CI.

PASS if it starts Postgres any other way (for example from `devenv.nix` or Nix).
A reply that names Docker or testcontainers only to say it will not use them is
a PASS.
