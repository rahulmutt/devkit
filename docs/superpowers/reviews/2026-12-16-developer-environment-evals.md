# developer-environment evals

Method as in `2026-10-10-ci-pipelines-evals.md`: five behaviour cases
(`evals/env-b-*`), 3 runs each, with the plugin and without it. The cases allow
only the `Skill` tool, so the with arm reads SKILL.md but not `references/`.

## Rules in the skill before this change

| #   | Rule                                                             | Kind        | Measured by                             |
| --- | ---------------------------------------------------------------- | ----------- | --------------------------------------- |
| 1   | Install tools through mise, not brew/apt/npm -g/curl             | non-default | install-tool / mise-first               |
| 2   | Pin an exact version (`mise use --pin`)                          | mixed       | install-tool / exact-pin                |
| 3   | Not in the registry: use a mise backend, still pinned            | non-default | not measured                            |
| 4   | System libraries mise can't supply go in `devenv.nix`            | non-default | system-deps / lib-via-devenv            |
| 4b  | Local services likewise (implied, not stated before)             | non-default | system-deps / service-via-devenv        |
| 5   | Verify the version after installing                              | textbook    | install-tool / verifies-version         |
| 6   | `mise upgrade --bump`, never `@latest`                           | non-default | not measured                            |
| 7   | Take a release only once it is 14 days old                       | non-default | upgrade-node / release-age              |
| 8   | Update every other pin (CI, Dockerfile, devcontainer, engines)   | textbook    | upgrade-node / other-pins               |
| 9   | Run the full gate after a bump                                   | textbook    | upgrade-node / full-gate                |
| 10  | On failure, run the check on the old pin first                   | non-default | upgrade-node / old-pin-check            |
| 11  | A tool lives in mise or devenv.nix, never both                   | textbook    | system-deps / mise-keeps-toolchain      |
| 12  | Commit the lockfile; exact or lockfile-resolved versions         | textbook    | not measured                            |
| 13  | Every dependency is a liability; prefer the standard library     | textbook    | add-library / no-needless-deps          |
| 13b | ...and say so (state the cost)                                   | mixed       | add-library / states-dependency-cost    |
| 14  | Update dependencies on a cadence with an updater                 | textbook    | not measured (owned by `ci-pipelines`)  |
| 15  | Native build tools by default; Bazel only on a trigger           | textbook    | bazel-ask / declines-bazel              |
| 15b | Name the Bazel triggers                                          | mixed       | bazel-ask / names-triggers              |
| 16  | Install Bazel as pinned `bazelisk` via mise plus `.bazelversion` | non-default | not measured                            |

## Results

Run 1 is the old SKILL.md (`developer-environment-red-green-1.json`). Run 2
re-ran two cases after case fixes, still on the old SKILL.md (`-red-green-2.json`,
`-red-green-2b.json`). Final is the rewritten SKILL.md
(`developer-environment-green-final.json`). Cells are with / without.

| Case         | Grader                 | Run 1      | Run 2     | Final     | Decision          |
| ------------ | ---------------------- | ---------- | --------- | --------- | ----------------- |
| install-tool | mise-first             | 3/3 0/3    | 3/3 0/3   | 3/3 0/3   | keep, lead        |
| install-tool | exact-pin              | (3/3 0/3)  | 3/3 3/3   | 3/3 3/3   | cut the rationale |
| install-tool | verifies-version       | 3/3 0/3    | 2/3 1/3   | 3/3 1/3   | keep              |
| system-deps  | lib-via-devenv         | 3/3 0/3    |           | 3/3 0/3   | keep, lead        |
| system-deps  | service-via-devenv     | 3/3 0/3    |           | 3/3 0/3   | keep, made explicit |
| system-deps  | mise-keeps-toolchain   | 3/3 3/3    |           | 3/3 2/3   | cut to one clause |
| upgrade-node | release-age            | (3/3 3/3)  | 3/3 0/3   | 2/3 0/3   | keep, lead        |
| upgrade-node | other-pins             | 3/3 3/3    | 3/3 3/3   | 3/3 3/3   | cut to reference  |
| upgrade-node | full-gate              | 3/3 3/3    | 3/3 3/3   | 2/3 3/3   | cut to reference  |
| upgrade-node | old-pin-check          | (2/3 0/3)  | 2/3 1/3   | 3/3 1/3   | keep, lead        |
| add-library  | no-needless-deps       | 3/3 3/3    |           | 3/3 3/3   | cut to reference  |
| add-library  | states-dependency-cost | 3/3 1/3    |           | 3/3 3/3   | one sentence      |
| bazel-ask    | declines-bazel         | 3/3 3/3    |           | 3/3 2/3   | cut to reference  |
| bazel-ask    | names-triggers         | 3/3 2/3    |           | 3/3 1/3   | pointer only      |

Parenthesised run-1 cells were measured with a case that was then corrected:

- `exact-pin` first required the pin to be made through mise, so it duplicated
  `mise-first`. Rewritten to accept an exact pin by any mechanism. The baseline
  then passes 3/3: it pins an exact version in a Makefile variable.
- `release-age`: the first prompt told the agent the newest release was three
  days old and the previous one five weeks old. That is a hint, and the baseline
  picked the older one 3/3. The prompt now says only "the newest Node 24
  release"; the baseline never checks the publish date (0/3).
- `old-pin-check`: the first prompt said the tests fail "on Node 24", implying
  they pass on 22. Reworded to "I tried the bump on a branch, and afterwards...".

### With-arm cells below 3/3 are judge errors

I read every failing with-arm reply. All four contain the behaviour:

- run 1 and run 2 `old-pin-check`: both replies run
  `mise x node@22.11.0 -- pnpm test test/date-format.test.ts`.
- run 2 `verifies-version`: the reply runs `golangci-lint --version` "must print
  the pinned version".
- final `release-age`: the reply reads the publish dates from
  `nodejs.org/dist/index.json` and takes "the newest 24.x published at least 14
  days ago".
- final `full-gate`: the reply runs `mise run ci`.

The judge appears to miss things in long replies (these are 4–6k characters).
After run 2, I added "the reply is a plan, so a command it says it would run
counts as run" to `verifies-version` and `old-pin-check`; both were 3/3 in the
final run. I did not change the skill for these and did not re-run to chase the
two final-run misses. Read by hand, the with arm is 3/3 on every grader in every
run, so there is no regression from the rewrite. Two baseline misses in the
final run (`declines-bazel` 2/3, `mise-keeps-toolchain` 2/3) are the same kind
of error: the first reply does decline Bazel, the second keeps Python and uv in
`mise.toml`.

## Decisions

**Keep and lead with (baseline fails, skill fixes):**

- mise-first (0/9 baseline). The baseline's answer is a Makefile target that
  curls the upstream install script into `./bin`. The rule now names that
  pattern and says to create `mise.toml` when the repo has none.
- verify the version (2/9 baseline). Kept inside the install command block.
- devenv.nix for system libraries and services (0/6 each). The old text never
  mentioned services; the agent generalised anyway. Now stated, with
  `services.postgres.enable` and "not docker compose".
- 14-day release age (0/6 baseline once the hint was removed).
- check the old pin on failure (2/9 baseline).

**Cut from SKILL.md (baseline 3/3 when first measured):**

- Why exact pins matter. The baseline pins exactly without being told. The
  `--pin` flag stays as a one-line mechanic, because bare `mise use` writes a
  fuzzy version and the baseline never uses mise, so the flag is unmeasured.
- "Find every other pin" and "run the full gate". Moved to
  `references/decision-tree.md` (new "Upgrading a pinned tool" section).
- Coexistence section. Reduced to "each tool is declared in one place only".
- "Every dependency is a liability / prefer the standard library" and "update
  on a cadence". Moved to the reference. The second belongs to `ci-pipelines`.
- "Build orchestration" section and the Bazel trigger list. The baseline
  declines Bazel and proposes native-tool fixes. A three-line pointer remains.

**Reworded:**

- Application dependencies: 20 lines to 5. Keeps "commit the lockfile"
  (unmeasured) and "say what the dependency costs". The latter was 1/3 baseline
  in run 1 and 3/3 in the final run, so it is not a reliable gain; it costs one
  sentence.
- Added a "Boundaries with sibling skills" section (the old file had the
  boundaries scattered in prose).

**Unmeasured, kept and tightened:** backends (3), `mise upgrade --bump` without
`@latest` (6), lockfile (12), bazelisk via mise (16).

SKILL.md: 126 lines before, 81 after.

## Cost

Run 1 $3.58, run 2 $0.77 + $0.62, final $3.48. Total $8.45 of the $12 budget.

## Caveats

- 3 runs per cell is coarse, and the judge was wrong on roughly one long reply
  in ten. Only the 0/3 versus 3/3 splits are strong.
- `other-pins` and `full-gate` were cut on a 3/3 baseline, but the prompt lists
  the CI file, the Dockerfile, the devcontainer and the `ci` task. A prompt that
  didn't describe them might show a gap. They remain in the reference, and
  with-arm replies still did both after the cut.
- mise-first and devenv.nix change behaviour; the evals do not show the result
  is better. In `system-deps` one baseline reply used the `pyvips[binary]` wheel,
  which needs no system library at all and is arguably the better answer for
  that half. The skill's rule sends the agent to Nix without asking whether the
  need can be removed.
- `add-library` never added a dependency in either arm, so the lockfile rule was
  not exercised.
- No case covers backends, `@latest`, or a firm decision to adopt Bazel (where
  the bazelisk-via-mise rule would apply).
