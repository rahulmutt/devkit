---
name: navigable-codebases
description: Use when writing or updating a README, AGENTS.md, CLAUDE.md, GEMINI.md, ARCHITECTURE.md, CONTRIBUTING.md, .cursor/rules, copilot-instructions.md, or onboarding docs; when documenting the architecture or where code lives; when setting up a new repository; when adding or naming task-runner commands (mise tasks, Makefile, justfile, npm scripts); or when getting-started steps are missing, stale, or slow for newcomers.
---

# Navigable Codebases

You will already write a front door, a task per workflow and a map that explains
the boundaries. What goes wrong unprompted is that the document is too long and
copies things that have a source elsewhere. These rules change the result.

## 1. Point at the source; never copy it

- **Commands.** Docs name the task (`mise run dev`, `just check`, `make proto`)
  and never spell the command behind it, not as a step, an alternative or an
  explanation. Don't copy ports, credentials, connection strings or flags out of
  the runner config either.
- **Task lists.** No table of "task → what it does". Name the one or two tasks a
  newcomer needs and point at the runner's own listing (`mise tasks`,
  `just --list`, `make help`).
- **Layout.** No directory tree, no per-directory or per-file inventory, no "to
  change X, edit file Y" lookup table, in any document. The rename test: if a
  line would have to change because a file was renamed or moved, delete it.
- **Tech stack.** Don't summarise what the manifest already says.

## 2. Hold a length budget sized to the repo

Count non-blank lines, code blocks included. Going over means you are restating
something or inventing content.

- **Repo of a handful of files:** the README alone, about 15 lines: what it is,
  the one command, the one gotcha. No "where things live", no invented
  contribution rules, no walkthrough of flags.
- **README getting-started:** under 25 lines: prerequisites the runner does not
  install, the clone-to-running sequence as task names, how to tell it worked.
  No troubleshooting for failures nobody has hit, and no environment steps the
  task runner already guarantees.
- **`ARCHITECTURE.md`:** under 50 lines; a small repo gets a README section
  instead. It says how the main path flows and why each boundary or ordering
  exists. Answer "where does my change go?" with the rule that decides (what
  each module owns and must not depend on), not a file lookup. Skeleton in
  [`references/codebase-map.md`](references/codebase-map.md).
- **Agent-instruction file** (`AGENTS.md`, with `CLAUDE.md`, `GEMINI.md` and the
  rest pointing at it): only conventions, gotchas, where not to edit and which
  task to use. Test each line: would an agent get this wrong, or waste a
  session, without it? A "where things live" section and a project overview
  fail that test. Details in
  [`references/agent-instruction-files.md`](references/agent-instruction-files.md).

## 3. Name what people repeat, and only that

A workflow people repeat becomes one task in the runner the repo already has.
Something run once or twice a year, or a trivial one-liner, stays a line of
documentation: don't mint a task or script for it.

## 4. Verify onboarding by running it

Run the clone-to-running sequence from a fresh clone before you call it done. If
you cannot run it, say in your reply that the steps are unverified and what to
check. Revisit these documents when the workflow they describe changes.

## Boundaries with sibling skills

- Tool / runner installation → **`developer-environment`** (this skill names
  workflows; it never installs the runner).
- Module boundaries and code structure → **`writing-clean-code`** (this skill
  documents and maps them; it doesn't decide where they fall).
