---
name: writing-clean-code
description: Use when writing new code — adding a function, endpoint, module, or feature — or refactoring or restructuring code, splitting a file or module that has grown too large, deciding whether to extract a helper or inline it, naming things, removing dead or unused code, drawing module or package boundaries, handling errors, writing comments, applying DDD or hexagonal (ports and adapters) architecture, or checking a language's idiomatic style.
---

# Writing Clean Code

Measured against a no-skill baseline, an agent already gets most clean-code
judgement calls right (see "Already default" below). What it gets wrong is
adding too much to ordinary new code.

## Write only what was asked

When adding a function, endpoint, or job, the diff is the requested behaviour at
its simplest and nothing else. Do not add any of these unless the request or the
existing code calls for it:

- Tuning constants and thresholds (`MAX_FAILURE_RATIO`, batch sizes, limits).
- Extra parameters: injectable clients or sessions, `dry_run`, filters,
  callbacks, optional request fields.
- Retries, backoff, concurrency, or partial-failure tolerance.
- New parameters on existing functions that only the new code uses. Leave the
  existing callers' code path alone.
- A class, service layer, or interface around functions that work as functions.
- Sibling features (the "resume" for a requested "pause").

If one of these looks likely to be needed, say so in one line of prose after the
code and name the trigger ("add a retry if the job pages too often"). Every
line added is a line to read, test, and maintain.

## Catch only what you can name and act on

Find out who already handles failure — the job runner, the framework's error
middleware, the caller — and let errors reach it. In new code:

- Catch one specific, expected condition and act on it (the supplier's 404
  means "discontinued", so record 0); re-raise everything else.
- No `except Exception` / `catch (e)` that logs and continues or returns a
  default: the run then reports success while having failed.
- Validate input once, at the boundary, in the style the module already uses;
  don't re-validate inside or hand-build an error response the middleware
  already produces.

## Smaller rules

- **Inline or name:** inline a single-use variable or helper that adds no
  clarity; extract when it is reused or when the name documents intent. The
  test is whether the name earns its keep, not line count.
- **Next reader:** prefer locality and explicit code over clever brevity; the
  reader is often an agent with a bounded context window.
- **Style:** the language's formatter and linter are the source of truth; don't
  hand-police what they enforce. Idioms they don't enforce are in the
  per-language references below.

## Already default — don't belabour

The baseline passed every one of these without the skill, so they are not
repeated here; the reasoning and counter-pulls are in
[`references/principles.md`](references/principles.md):

- Leave two look-alike blocks separate when they encode different decisions
  (rule of three).
- Split a large file by reason-to-change, keeping things that change together
  in one file.
- Check dynamic dispatch, public exports, and flags before deleting "unused"
  code; delete what is provably dead and flag the rest.
- Don't impose hexagonal or tactical DDD layering on a thin CRUD service; add a
  port when a second adapter or a test seam needs it. When layering is
  warranted, see
  [`references/hexagonal-architecture.md`](references/hexagonal-architecture.md).
- Comments give the reason, not a restatement of the code.

## Boundaries with sibling skills

- Formatter / linter installation → **`developer-environment`** (mise-pinned,
  devenv.nix fallback). This skill names the style guide and idiom and never
  gives install commands.
- Counterpart skill for _validating_ code: `testing-practices` (this skill is
  the _authoring_ counterpart).

## References

- Principles with their counter-pulls:
  [`references/principles.md`](references/principles.md).
- Ports and adapters:
  [`references/hexagonal-architecture.md`](references/hexagonal-architecture.md).
- Per-language canonical style guide, formatter, linter, and idioms:
  [`references/typescript.md`](references/typescript.md),
  [`references/python.md`](references/python.md),
  [`references/rust.md`](references/rust.md),
  [`references/go.md`](references/go.md),
  [`references/haskell.md`](references/haskell.md).
