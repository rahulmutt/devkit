# Devkit

Give your AI coding agent real engineering discipline. Devkit is a set of
workflow **skills** your agent consults automatically as it works — so it
installs tools the pinned, reproducible way, picks the right kind of test before
writing one, and structures code that stays maintainable.

Works across **Claude Code, Codex, Cursor, Gemini, Kimi, pi, and opencode**.
Install once; the agent does the rest.

## What you get

| Skill                     | What it does for you                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **developer-environment** | Your agent installs tools and pins language versions with **mise** (reproducible), falling back to **devenv.nix** only when mise can't provide a tool — and uses native build tooling by default, reaching for **Bazel** only when a real trigger (polyglot monorepo, scale, remote cache, hermeticity) demands it.                                                                                                                  |
| **testing-practices**     | Before writing tests, the agent decides _which_ kind of validation fits — static checks, unit, integration, property/model/fuzz/mutation, UI, or formal methods — and aligns it with the code.                                                                                                                                                                                                                                       |
| **writing-clean-code**    | The agent designs abstractions, draws module boundaries, applies domain-driven design / hexagonal architecture, and follows each language's canonical style — optimizing for code humans _and_ agents can maintain long-term.                                                                                                                                                                                                        |
| **using-devkit**          | The primer that ties it together: tells the agent these skills exist and to check them before acting.                                                                                                                                                                                                                                                                                                                                |
| **security-practices**    | Before touching a distributed component or untrusted input, the agent applies a trust-boundary threat lens — authn, authz, transport, validation, secrets, supply chain — and wires in free OSS scanners (secret, dependency/SCA, SAST, container/IaC) matched to the repo's stack. Tool installation delegates to developer-environment.                                                                                            |
| **navigable-codebases**   | Your agent leaves the repo navigable for whoever comes next — human or agent: a discoverable front door (README + AGENTS.md/CLAUDE.md), common workflows exposed as named tasks, a codebase map that explains the boundaries, and onboarding it verifies by running. Keeps the discoverability surface single-sourced so it can't drift; delegates runner install to developer-environment and code structure to writing-clean-code. |
| **ci-pipelines**          | Your agent pins every action by SHA and keeps the pins current with Renovate, sets an explicit runner, keeps feedback fast, requires one check, and smoke-runs nightlies on every PR.                                                                                                                                                                                                                                                |
| **commits-and-releases**  | Your agent writes one Conventional Commit per logical change, marks breaking changes, explains why in the body, and fixes releases by correcting their input instead of hand-editing changelogs, versions, or tags. Shipping stays your call.                                                                                                                                                                                        |

## Install

Pick your harness. After installing, verify by asking your agent: **"Tell me
about your devkit skills."**

### Claude Code

```text
/plugin marketplace add rahulmutt/devkit
/plugin install devkit@devkit-marketplace
```

### opencode

Add devkit to the `plugin` array in your `opencode.json`, then restart opencode:

```json
{ "plugin": ["devkit@git+https://github.com/rahulmutt/devkit.git"] }
```

### Gemini CLI

Add the extension from this repo (`rahulmutt/devkit`). `GEMINI.md` loads the
primer automatically at session start.

### Codex / Cursor / Kimi / pi

Install the plugin from this repo (`rahulmutt/devkit`). Skills are discovered
from `skills/`, and a session-start hook injects the `using-devkit` primer so
the agent knows the skills are available.

## How you use it

You don't invoke these skills by hand. Once installed, the `using-devkit` primer
makes the agent aware of them, and each skill activates on its own when your
work matches it:

- Ask it to **add a dependency or pin a version** → it follows
  _developer-environment_ (mise-first, pinned).
- Ask **"how should I test this?"** → it reasons through _testing-practices_
  before reaching for a test framework.
- Ask it to **build or refactor a feature** → it applies _writing-clean-code_,
  including the per-language style guide and hexagonal-architecture reference.

The skills are harness-agnostic — they describe _actions_ ("read a file", "run a
shell command"), and each harness translates those to its own tools. Nothing to
configure per project.

## Development

The per-harness manifests, hooks, and bootstrap injectors are **generated** from
a single source of truth, `marketplace.config.ts`. **Never hand-edit generated
files** — change the config (or a template) and regenerate.

Tasks are defined directly in `mise.toml` and run through **mise**;
dependencies install automatically the first time a task runs:

```bash
mise install        # get bun + node, pinned from mise.toml
mise run generate   # render all manifests + bootstraps from marketplace.config.ts
mise run release    # full gate: fmt-check, lint, typecheck, generated-files in sync, tests
```

`mise run release` is the release gate — it also runs in **pre-commit** and in
**GitHub Actions CI**, so a change can't merge with stale generated files or a
failing check. Individual steps are also available: `mise run fmt`, `fmt-check`,
`lint`, `lint-workflows`, `lint-commits`, `typecheck`, `check`,
`validate-manifests`, `lint-skills`, `test`, `eval-triggers`, `eval-smoke`,
`eval-behavior`, `deps`. The JS dev dependencies (Prettier, oxlint, TypeScript and so on) live in
`scripts/package.json` with `scripts/bun.lock`; `deps` installs them before each
task that needs them.

**Change metadata** (name, version, description): edit `marketplace.config.ts`,
then `mise run generate`.

**Add a skill:** create `skills/<name>/SKILL.md` (frontmatter `name` +
`description`), then `mise run generate` — the skill index in the `using-devkit`
primer is rendered from every skill's `description`. Write the description as
triggers only ("Use when …" plus the words users actually type), never a summary
of the skill's rules.

**Check triggering:** `evals/` holds one case per realistic prompt asserting
which skill fires (plus negatives that must fire none). Add a case for each new
skill or trigger, then `mise run eval-triggers` (uses API credit; not part of
the release gate). `mise run eval-smoke` runs the twelve cases tagged `smoke`
and is the one to use after a routine description edit. Cases tagged `precision`
assert that a neighbouring skill stays quiet. Behaviour cases (tag `behavior`)
compare the agent with and without devkit: `mise run eval-behavior`. Those
tagged `reference` also let the agent read files, so they show whether a
skill's `references/` are opened.

### Repo layout

- `marketplace.config.ts` — source of truth
- `scripts/` — TypeScript generator run with Bun (`generate.ts`, `lib/`, `templates/`)
- `skills/` — harness-agnostic skill content
- generated: `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`,
  `.kimi-plugin/`, `gemini-extension.json`, `GEMINI.md`, `hooks/`, `.pi/`,
  `.opencode/`

## Releasing

Releases are git-native and automated with **release-please**. Merge
Conventional-Commit work to `main`; release-please maintains a release PR that
bumps the version and updates `CHANGELOG.md`. Merging that PR tags `vX.Y.Z` and
cuts a GitHub Release — consumers pin to the tag or track `main`. No external
registry is published. See [RELEASING.md](RELEASING.md) for details.

## License

MIT — see [LICENSE](LICENSE).
