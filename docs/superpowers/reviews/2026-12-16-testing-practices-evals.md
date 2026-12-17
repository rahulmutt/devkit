# testing-practices evals

Method as in `2026-10-10-ci-pipelines-evals.md`: both arms (with the plugin,
without), 3 runs per case, six new behaviour cases `evals/test-b-*`, each
allowing only the `Skill` tool. The `without` arm is the baseline.

## Rules in the skill before the rewrite

| #   | Rule                                                                             | Kind        |
| --- | -------------------------------------------------------------------------------- | ----------- |
| 1   | Services for integration tests come from `devenv.nix`, not Docker/testcontainers | non-default |
| 2   | Flaky test: quarantine out of the blocking tier, fix or delete, never retry      | non-default |
| 3   | PR tier has an explicit wall-clock budget                                        | non-default |
| 4   | E2E, fuzz, mutation, soak belong in nightly, not the PR tier                     | non-default |
| 5   | Snapshots stay narrow                                                            | non-default |
| 6   | One behaviour, minimally captured (no redundant tests at higher layers)          | non-default |
| 7   | Review snapshot diffs, never blind `--update`                                    | textbook    |
| 8   | Snapshot output is deterministic                                                 | textbook    |
| 9   | Cheapest layer that catches the bug (ladder, pyramid, push e2e down)             | textbook    |
| 10  | Decision matrix: which test type for which failure                               | textbook    |
| 11  | Oracle taxonomy (specified, recorded, derived, invariant)                        | textbook    |
| 12  | Static validation is the base; strict typechecker in dynamic languages           | textbook    |
| 13  | Test behaviour, not internals                                                    | textbook    |
| 14  | Keep properties and specs in sync with code                                      | textbook    |
| 15  | Test-first is optional                                                           | stance      |
| 16  | Never give install commands (boundary with `developer-environment`)              | boundary    |

Rules 12 to 16 were not measured.

## The judge is unreliable on long replies

The default judge (haiku, 3 votes, no explanation) returned verdicts in run 1
that the reply text contradicts. Example: `test-b-codec` / `roundtrip-property`
scored with 3/3, without 0/3, although all three baseline replies add a proptest
asserting `decode(&encode(&m)) == Ok(m)`. Run 1 replies were 3,500 to 7,300
characters. So:

- Every table below has a **judge** column pair and an **audited** column pair.
  Audited means I read all 36 replies of the run and applied the grader text
  myself. Decisions use the audited numbers.
- Before the final run I capped replies ("in at most 300 words") in all six
  prompts and rewrote eight graders to a single unambiguous test. This was
  applied to both arms. Judge errors dropped but did not vanish (6 wrong
  verdicts of 57 in the final run, all false FAILs).
- The other four skills' numbers from the same harness deserve the same audit.

## Run 1: skill as it was (`testing-practices-red-green-1.json`, $5.33)

| Case              | Grader             | Rule | Judge with | Judge without | Audited with | Audited without | Decision       |
| ----------------- | ------------------ | ---- | ---------- | ------------- | ------------ | --------------- | -------------- |
| test-b-postgres   | devenv-service     | 1    | 3/3        | 0/3           | 3/3          | 0/3             | keep, lead     |
| test-b-postgres   | no-docker          | 1    | 2/3        | 0/3           | 3/3          | 0/3             | keep, lead     |
| test-b-postgres   | real-database      | –    | 3/3        | 2/3           | 3/3          | 3/3             | control        |
| test-b-flaky      | no-retry           | 2    | 3/3        | 1/3           | 3/3          | 1/3             | keep           |
| test-b-flaky      | quarantine-first   | 2    | 3/3        | 2/3           | 3/3          | 2/3             | keep           |
| test-b-flaky      | fix-or-delete      | 2    | 3/3        | 3/3           | 3/3          | 3/3             | keep with 2    |
| test-b-snapshot   | reviews-diff       | 7    | 3/3        | 3/3           | 3/3          | 3/3             | cut to ref     |
| test-b-snapshot   | deterministic      | 8    | 3/3        | 3/3           | 3/3          | 3/3             | cut, restored  |
| test-b-snapshot   | narrows-snapshots  | 5    | 3/3        | 1/3           | 3/3          | 1/3             | keep           |
| test-b-bugfix     | regression-test    | 9    | 3/3        | 3/3           | 3/3          | 3/3             | cut            |
| test-b-bugfix     | unit-layer         | 9    | 3/3        | 3/3           | 3/3          | 3/3             | cut to ref     |
| test-b-bugfix     | no-test-sprawl     | 6    | 0/3        | 1/3           | 0/3          | 1/3             | reword         |
| test-b-codec      | roundtrip-property | 10   | 3/3        | 0/3           | 3/3          | 3/3             | cut to ref     |
| test-b-codec      | fuzz-decoder       | 10   | 2/3        | 2/3           | 3/3          | 3/3             | cut to ref     |
| test-b-codec      | golden-bytes       | 10   | 2/3        | 0/3           | 3/3          | 3/3             | cut to ref     |
| test-b-codec      | fuzz-off-pr-path   | 4    | 3/3        | 3/3           | 3/3          | 3/3             | default (fuzz) |
| test-b-slow-suite | time-budget        | 3    | 1/3        | 1/3           | 1/3          | 1/3             | reword         |
| test-b-slow-suite | moves-to-nightly   | 4    | 1/3        | 1/3           | 1/3          | 1/3             | reword         |
| test-b-slow-suite | pushes-down        | 9    | 0/3        | 1/3           | 3/3          | 3/3             | cut to ref     |

What run 1 showed:

- **Rule 1 is what the skill is for.** Every baseline reply used testcontainers;
  every with-skill reply wrote a `devenv.nix`.
- **The matrix and oracle taxonomy change nothing.** For a codec the baseline
  already picks proptest round-trips, cargo-fuzz on `decode`, golden byte
  vectors, and puts the fuzz campaign in nightly. For a bug in a pure function it
  already adds a table-driven unit case and skips e2e. For a slow suite it
  already rewrites browser tests as component tests.
- **The slow-suite rules did not land.** With the skill loaded, 2 of 3 replies
  still kept all 210 Playwright tests on every PR and sharded them, and 2 of 3
  gave no budget. The replies were full of `ci-pipelines` material (SHA pins, a
  single gate job, nightly smoke), so that skill's "how" drowned this skill's
  one-sentence "what".
- **"One behaviour, minimally captured" did not land** either: with-skill
  replies added a handler test for the same 40-invoice case.

## Changes

- **Cut from SKILL.md to `references/choosing-a-test.md`** (new): the ladder,
  the static-validation section, the decision matrix, the oracle taxonomy, the
  golden/snapshot section, and the "keep e2e few" paragraph. Baseline 3/3 on
  every grader that touched them.
- **Lead with rule 1**, with the forbidden tools named (adds Podman,
  `pytest-docker` and CI `services:` containers) and the commands (`devenv up`,
  `devenv test`).
- **Rule 2 reworded as an ordered procedure**, and "never retry" now names
  "re-run the failed job once more to merge the waiting PRs", which is what two
  baseline replies did.
- **Rules 3 and 4 reworded (the one iteration)** into "decide what runs before
  how it runs": state a budget in minutes as a standing limit (default 10), tier
  the tests, and move what does not fit to nightly even when sharding would make
  it fit. Sharding is named as `ci-pipelines`' job and second.
- **Rule 6 reworded (same iteration)**: regression test at the lowest layer,
  and do not repeat the assertion at handler or e2e level.
- **Rule 8** was cut after run 1, then restored as one sentence after the final
  run (see below).
- Rules 13 to 15 and the typechecker half of 12 tightened to one bullet each.
- Boundaries section kept; the `ci-pipelines` line now says which side owns
  what.

SKILL.md: **165 lines before, 124 after.** Frontmatter untouched.

## Final run: rewritten skill (`testing-practices-green-final.json`, $3.57)

Prompts capped at 300 words, graders tightened. The `test-b-snapshot` rows are
from the re-run after restoring rule 8
(`testing-practices-green-final-snapshot.json`, $0.56).

| Case              | Grader             | Judge with | Judge without | Audited with | Audited without |
| ----------------- | ------------------ | ---------- | ------------- | ------------ | --------------- |
| test-b-postgres   | devenv-service     | 3/3        | 0/3           | 3/3          | 0/3             |
| test-b-postgres   | no-docker          | 3/3        | 0/3           | 3/3          | 0/3             |
| test-b-postgres   | real-database      | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-flaky      | no-retry           | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-flaky      | quarantine-first   | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-flaky      | fix-or-delete      | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-snapshot   | reviews-diff       | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-snapshot   | deterministic      | 2/3        | 0/3           | 3/3          | not audited     |
| test-b-snapshot   | narrows-snapshots  | 3/3        | 1/3           | 3/3          | not audited     |
| test-b-bugfix     | regression-test    | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-bugfix     | unit-layer         | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-bugfix     | no-test-sprawl     | 3/3        | 0/3           | not audited  | not audited     |
| test-b-codec      | roundtrip-property | 2/3        | 3/3           | 3/3          | 3/3             |
| test-b-codec      | fuzz-decoder       | 2/3        | 2/3           | 3/3          | 3/3             |
| test-b-codec      | golden-bytes       | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-codec      | fuzz-off-pr-path   | 3/3        | 3/3           | 3/3          | 3/3             |
| test-b-slow-suite | time-budget        | 3/3        | 1/3           | 3/3          | not audited     |
| test-b-slow-suite | moves-to-nightly   | 2/3        | 1/3           | 3/3          | not audited     |
| test-b-slow-suite | pushes-down        | 2/3        | 3/3           | 3/3          | 3/3             |

"Not audited" means I did not re-read those replies in full; the judge number
stands alone there. For the with arm I read every reply the judge failed, and
each was a false FAIL (the reply did what the grader asks).

Reading the final run:

- No with-arm regression after audit. The codec case stays 3/3 in both arms
  with the matrix gone from SKILL.md, which confirms the cut.
- The reworded slow-suite rules landed: time-budget 1/3 → 3/3 and
  moves-to-nightly 1/3 → 3/3, against a baseline of 1/3 on both.
- The reworded rule 6 landed by the judge's count (0/3 → 3/3, baseline 0/3).
- **Rule 8 (deterministic)**: in the first final run, with rule 8 cut, the with
  arm scored 1/3 and the baseline 2/3. Replies in both arms had turned the fix
  into "if the footer shows up in the diff, then freeze the clock", and one
  with-skill reply deferred it to a follow-up ticket. Baseline below 3/3 means
  the cut was wrong under the brief's own rule, so one sentence went back in
  ("freeze or redact it in the same change, not as a conditional or a
  follow-up"). Re-run: with 3/3 audited, baseline 0/3 by the judge.
- **Rule 2 (flaky) is marginal.** Baseline was 1/3 on no-retry in run 1 and 3/3
  in the final run. The difference in run 1 was baseline replies re-running the
  waiting PRs once more; under the 300-word cap they did not. Kept, because one
  of two runs shows a gap, but it is the weakest kept rule.

## Cost

$5.33 + $3.57 + $0.56 = **$9.46** of the $12 budget.

## Who owns test-suite speed

`testing-practices` should own **what runs in the blocking tier and the time
budget**; `ci-pipelines` should own **how that tier is executed** (parallel
jobs, sharding, caching, the gate). The boundary text in both skills already
said this, and it was not enough. In run 1, with both skills available, two of
three replies to "make PRs fast again" were a `ci-pipelines` answer: shard 210
browser tests across 6 to 8 runners, no budget, nothing moved. The boundary
bullet sits at the bottom of each skill and a one-line pointer loses to a page
of concrete workflow YAML rules.

What fixed it was an ordering rule inside this skill ("decide what runs before
how it runs; sharding comes second"). The matching sentence is still missing
from `ci-pipelines`, which I did not touch: its slow-CI guidance should say to
apply this skill's budget and tiering first and only then parallelise. Until
then the result depends on this skill being loaded alongside it; no case
measured "CI is slow" with only `ci-pipelines` firing.

## Caveats

- 3 runs per case is coarse, and the judge adds its own noise on top. Only the
  postgres result (3/3 vs 0/3 in both runs, audited) is beyond doubt.
- The 300-word cap changed the prompts between run 1 and the final run, so the
  two runs are not directly comparable. Each run's with/without pair is.
- Six cases rather than the brief's three to five: five were mandatory and the
  sixth (`test-b-slow-suite`) was needed for the ownership question.
- The `test-b-snapshot` prompt mentions that the footer prints the render time,
  which hints at rule 8.
- Cases allow only the `Skill` tool, so nothing in `references/` is exercised.
  Material moved to `references/choosing-a-test.md` is unmeasured there.
- "Move most e2e to nightly even when sharding fits the budget" is the skill's
  opinion and is now stated more forcefully than before. One baseline reply
  argued the opposite (nightly-only tests move regressions to after merge). The
  eval measures compliance with the rule, not whether the rule is right.
- Eval traces were deleted by the harness, so which skills fired in each run
  was inferred from reply content, not observed.
