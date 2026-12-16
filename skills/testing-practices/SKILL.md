---
name: testing-practices
description: Use when writing, adding, or reviewing tests; fixing a bug (it needs a regression test); mocking or stubbing; chasing coverage; when integration tests need a database or service (docker-compose, testcontainers); choosing between unit, integration, snapshot/golden, property, fuzz, mutation, e2e/UI, or formal methods; when a test is flaky or the suite or CI is slow; or when deciding what runs in pre-commit, PR CI, or nightly.
---

# Testing Practices

You already do most of what good testing asks: a regression test with every bug
fix, at the cheapest layer that reproduces it; property tests for round-trips;
a fuzzer on anything that parses untrusted bytes; reading a snapshot diff before
accepting it. The rules below are the ones you would get wrong without this
skill. For the rest, see `references/choosing-a-test.md`.

## Services for integration tests come from devenv.nix, not Docker

When integration tests need a real Postgres, Redis or other service, declare it
in **`devenv.nix`** (`services.postgres.enable = true;` and so on) and start it
the same way on a laptop and in CI (`devenv up`, or `devenv test` to start it,
run the tests and stop it).

Do not use Docker, docker-compose, Podman, testcontainers, `pytest-docker`, or
a CI `services:` container, even though they are the usual default. They need a
daemon and elevated privileges, behave differently on macOS and Linux, and do
not run inside secure sandboxes. A devenv service is an ordinary user process.

The one exception is when the container is the thing under test, such as an
image bound for Kubernetes. Installing devenv itself belongs to
`developer-environment`; this is its "system service" fallback case.

## A flaky test leaves the blocking tier today

1. **Quarantine first.** Before any root-cause work, take the test out of the
   required check (skip it or tag it and exclude the tag; a non-required job may
   keep running it). Record an issue, an owner and a deadline next to the skip.
2. **Then fix it and restore it, or delete it.** A quarantine with no end date
   is a deletion nobody reviewed.

**Never retry to green.** No runner `retry` option, no rerun plugin, no retry
step in CI, and no "re-run the failed job once more" to merge the PRs that are
waiting; they rebase onto the quarantine commit instead.

## When the PR check is slow, decide what runs before how it runs

Sharding, parallel jobs and caching belong to `ci-pipelines` and come second.
First:

1. **State the budget.** Write down the number of minutes the required check
   must stay under (10 unless the repo says otherwise) as a standing limit, not
   as an estimate of the time saved.
2. **Tier by speed.** Pre-commit: static checks and fast unit tests. PR
   (blocking): unit tests and the key integration tests, inside the budget.
   Nightly: end-to-end beyond a handful of critical journeys, mutation, fuzz
   campaigns, DST soak, chaos, cross-matrix sweeps.
3. **Move what does not fit to nightly**, and say which tests move. A large
   end-to-end suite does not stay on every PR just because sharding makes it
   fit; keep the few journeys that guard money, auth and data integrity
   blocking and schedule the rest.

Details on budgets by criticality and test selection:
[`references/suite-velocity.md`](references/suite-velocity.md).

## Snapshots stay narrow

Snapshot a focused value (one block, one record, an inline snapshot), not a
whole page or document. When one change breaks many whole-output snapshots, say
that they are too broad and narrow them, in the change or as a filed follow-up;
do not only regenerate them.

If a snapshot contains a timestamp, generated ID or unstable ordering, freeze or
redact it in the same change, before regenerating. Do not leave it as a
conditional or a follow-up.

## One behaviour, one test, at the lowest layer

Pin a bug fix with a regression test at the lowest layer that reproduces it,
and stop there. Do not repeat the same assertion in a handler test and an
end-to-end test as well. A higher-layer test is for a different behaviour, such
as wiring, that the lower layer cannot see.

## Also

- Test behaviour, not internals: a test should survive a refactor that keeps
  behaviour.
- In dynamic languages a strict typechecker (`mypy`/`pyright` strict,
  `tsc --strict`) is the cheapest test layer; run it in CI.
- A property or model that no longer matches the code is worse than none;
  update it with the code.
- Test-first is one valid workflow. This skill does not mandate it.

## Choosing a test type

The ladder from static checks to formal methods, the decision matrix (unit,
golden, integration, property, model-based, fuzz, mutation, UI, simulation,
chaos, formal), how to pick an oracle, and snapshot hygiene are in
[`references/choosing-a-test.md`](references/choosing-a-test.md). Read it when
the right kind of test is not obvious.

## Boundaries with sibling skills

- Runner, linter, typechecker, fuzzer and service installation →
  **`developer-environment`** (mise-pinned, devenv.nix fallback). This skill
  names the library and idiom and never gives install commands.
- Authoring code → **`writing-clean-code`**. This skill is its validating
  counterpart.
- How the pipeline runs the tiers (parallel jobs, sharding, pinning, caching,
  required checks, smoke-running nightlies on every change) →
  **`ci-pipelines`**. This skill decides what is in each tier and the PR time
  budget.

## References

- [`references/choosing-a-test.md`](references/choosing-a-test.md): ladder,
  decision matrix, oracles, snapshot hygiene.
- [`references/suite-velocity.md`](references/suite-velocity.md): tiers,
  budgets, flakiness.
- Library per role (lint, typecheck, unit, property, fuzz, golden, UI) per
  language: [`references/typescript.md`](references/typescript.md),
  [`references/python.md`](references/python.md),
  [`references/rust.md`](references/rust.md),
  [`references/go.md`](references/go.md),
  [`references/haskell.md`](references/haskell.md).
- [`references/formal-methods.md`](references/formal-methods.md): when formal
  methods, simulation and fault injection (DST, Jepsen, chaos engineering) earn
  their cost, and which tool fits which problem.
