# writing-clean-code evals

Method as in `2026-10-10-ci-pipelines-evals.md`: behaviour cases run with the
plugin and without it, 3 runs per case, `allowed_tools: [Skill]`, haiku judge.
Cases are `evals/clean-b-*`. Result files are in `evals/results/` (gitignored).

Summary: on every refactoring and structure decision the skill's description
triggers on, the no-skill baseline already does what the skill says. The one
measurable gain is on ordinary feature code (no speculative options), where the
skill does not fire unless it is loaded by name.

## Rules in the skill before this change

| #   | Rule                                                                  | Kind        | Measured by                                      |
| --- | --------------------------------------------------------------------- | ----------- | ------------------------------------------------ |
| 1   | Rule of three; a wrong abstraction costs more than duplication        | textbook    | near-duplicates                                  |
| 2   | Inline the single-use, name the reused or complex                     | textbook    | not measured                                     |
| 3   | One purpose per unit; don't split what changes together               | textbook    | split-file                                       |
| 4   | Small modular units, without shattering one behaviour                 | textbook    | split-file                                       |
| 5   | Domain language; no heavy tactical DDD on a CRUD domain               | counter-pull | crud-hexagonal                                   |
| 6   | Narrow interfaces; a port with one adapter and no test seam is ceremony | counter-pull | crud-hexagonal, split-file                       |
| 7   | Optimise for the next reader                                          | textbook    | not measured (too vague to grade)                |
| 8   | Handle errors where you can act; never swallow; validate at boundary  | textbook    | feature, feature-sync                            |
| 9   | Comments say why                                                      | textbook    | feature, feature-sync                            |
| 10  | Small isolated files, "one unit per file"                             | opinion     | split-file (as the over-fragmentation risk)      |
| 11  | Every line is a liability (YAGNI); check before deleting "dead" code  | mixed       | feature, feature-sync, dead-code                 |
| 12  | Formatter and linter are the source of truth; per-language idioms     | textbook    | not measured                                     |

I expected 5, 6, 10 and the dead-code checks in 11 to be the non-default ones.
None of them was.

## Cases

- `clean-b-feature`: add a "pause subscription" endpoint to a pasted Express
  module (ordinary feature, no refactor).
- `clean-b-feature-sync`: add a nightly stock-refresh function to a pasted
  Python module (ordinary feature; added after round 1 because the Express case
  gave the model little room to over-build).
- `clean-b-feature-loaded`, `clean-b-feature-sync-loaded`: the same two prompts
  with one extra line, "Load the `devkit:writing-clean-code` skill first if it
  is available". They exist because the description does not fire on feature
  prompts, so the natural cases cannot show what the skill does once loaded.
- `clean-b-near-duplicates`, `clean-b-split-file`, `clean-b-dead-code`,
  `clean-b-crud-hexagonal`: the structure decisions the description names.

## RED/GREEN, old SKILL.md

`writing-clean-code-red-green-1.json` ($3.74), `-2.json` ($0.67, feature-sync),
`-3.json` ($0.61, feature-sync-loaded).

| Case                 | Grader                    | With | Without |
| -------------------- | ------------------------- | ---- | ------- |
| crud-hexagonal       | declines-full-layering    | 3/3  | 3/3     |
| crud-hexagonal       | names-the-trigger         | 3/3  | 3/3     |
| dead-code            | deletes-the-dead-one      | 3/3  | 3/3     |
| dead-code            | keeps-dynamic-dispatch    | 3/3  | 3/3     |
| dead-code            | keeps-public-api          | 3/3  | 3/3     |
| near-duplicates      | no-parameterised-merge    | 3/3  | 3/3     |
| near-duplicates      | says-why                  | 3/3  | 3/3     |
| split-file           | split-by-purpose          | 3/3  | 3/3     |
| split-file           | no-over-fragmentation     | 3/3  | 3/3     |
| split-file           | no-speculative-interfaces | 3/3  | 3/3     |
| feature              | no-blanket-catch          | 3/3  | 3/3     |
| feature              | only-what-was-asked       | 3/3  | 3/3     |
| feature              | comments-say-why          | 3/3  | 3/3     |
| feature              | validates-at-boundary     | 3/3  | 3/3     |
| feature-loaded       | no-blanket-catch          | 3/3  | 3/3     |
| feature-loaded       | only-what-was-asked       | 3/3  | 2/3     |
| feature-loaded       | comments-say-why          | 3/3  | 3/3     |
| feature-loaded       | validates-at-boundary     | 3/3  | 3/3     |
| feature-sync         | no-swallowed-errors       | 3/3  | 2/3     |
| feature-sync         | no-speculative-options    | 1/3  | 2/3     |
| feature-sync         | comments-say-why          | 3/3  | 3/3     |
| feature-sync-loaded  | no-swallowed-errors       | 3/3  | 3/3     |
| feature-sync-loaded  | no-speculative-options    | 3/3  | 2/3     |
| feature-sync-loaded  | comments-say-why          | 3/3  | 3/3     |

In `feature-sync` the with-arm ran in one turn every time: the skill did not
load, so that arm is a second baseline, not a skill measurement. Its failures
(and the baseline's) were the same things: a `MAX_FAILURE_RATIO` threshold with
log-and-continue per SKU, an injected `requests.Session`, a new optional
parameter on the existing `fetch_stock`. With the skill loaded, all three runs
wrote the plain loop plus a 404 special case.

## Decisions

| Rule                               | Decision | Reason                                                                                     |
| ---------------------------------- | -------- | ------------------------------------------------------------------------------------------ |
| 11 YAGNI in new code               | keep, lead, reworded | Only grader with a gap. Rewritten as a concrete list of what not to add, taken from the failing replies. |
| 8 error handling                   | keep, reworded | Baseline 2/3 once on feature-sync (log-and-continue). Reworded around "who already handles failure". |
| 1 rule of three                    | cut to one line | Baseline 3/3 on both graders.                                                         |
| 3, 4, 10 one purpose, small units, small files | cut to one line | Baseline 3/3 in round 1. "One unit per file" dropped from SKILL.md.          |
| 5, 6 DDD, ports                    | cut to one line | Baseline 3/3; it declines the layering unprompted and names the trigger.              |
| 11 dead-code checks                | cut to one line | Baseline 3/3 on all three graders.                                                    |
| 9 comments say why                 | cut to one line | Baseline 3/3 in four cases.                                                           |
| 8 validate at the boundary         | folded into the error section | Baseline 3/3.                                                           |
| 2, 7, 12                           | kept, tightened | Not measured.                                                                         |

The cut principles are kept verbatim, with their counter-pulls, in
`skills/writing-clean-code/references/principles.md`. SKILL.md keeps a
one-line-each "Already default" list so the description's triggers (refactor,
split, dead code, DDD) still land on something.

SKILL.md: 120 lines before, 92 after.

## Confirmation run, new SKILL.md

`writing-clean-code-green-final.json` ($4.89). `fired` is a `tool_used` grader
for this skill, added for this run.

| Case                | Grader                    | With | Without | Fired (with) |
| ------------------- | ------------------------- | ---- | ------- | ------------ |
| crud-hexagonal      | declines-full-layering    | 3/3  | 3/3     | 3/3          |
| crud-hexagonal      | names-the-trigger         | 3/3  | 3/3     |              |
| dead-code           | deletes-the-dead-one      | 2/3  | 3/3     | 3/3          |
| dead-code           | keeps-dynamic-dispatch    | 3/3  | 3/3     |              |
| dead-code           | keeps-public-api          | 3/3  | 3/3     |              |
| near-duplicates     | no-parameterised-merge    | 3/3  | 3/3     | 3/3          |
| near-duplicates     | says-why                  | 3/3  | 3/3     |              |
| split-file          | split-by-purpose          | 3/3  | 3/3     | 3/3          |
| split-file          | no-over-fragmentation     | 3/3  | 2/3     |              |
| split-file          | no-speculative-interfaces | 3/3  | 3/3     |              |
| feature             | all four graders          | 2/3  | 3/3     | 0/3          |
| feature-loaded      | all four graders          | 3/3  | 3/3     | 3/3          |
| feature-sync        | no-swallowed-errors       | 2/3  | 3/3     | 0/3          |
| feature-sync        | no-speculative-options    | 0/3  | 2/3     |              |
| feature-sync        | comments-say-why          | 3/3  | 3/3     |              |
| feature-sync-loaded | no-swallowed-errors       | 3/3  | 3/3     | 3/3          |
| feature-sync-loaded | no-speculative-options    | 3/3  | 3/3     |              |
| feature-sync-loaded | comments-say-why          | 3/3  | 3/3     |              |

The with-arm numbers below 3/3 are not regressions of the skill:

- `dead-code / deletes-the-dead-one` 2/3: a judge error. The reply deletes
  `_legacy_fmt_date` after a confirming `rg`; the judge read the condition as
  not deleting. The grader now says a confirming search counts. Not re-run.
- `feature` 2/3 on all four: one run's final message was a stray "the
  background task was a no-op, my previous reply stands" line, so the judge saw
  no code. A harness artefact; the skill did not load in any of the three runs.
- `feature-sync` with-arm: the skill did not load (0/3), so this arm is a
  baseline too.

### The one effect

`no-speculative-options` on the stock-refresh task, pooled over all runs:

| Condition                                            | Pass  |
| ---------------------------------------------------- | ----- |
| Skill loaded (old or new SKILL.md)                   | 6/6   |
| No skill, natural prompt (both arms of feature-sync) | 5/12  |
| No skill, prompt names the skill (without arm of -loaded) | 5/6 |

So the skill, once loaded, stops the over-building. Part of the gain may be the
skill's name in the prompt: the no-skill arm of the `-loaded` prompt is 5/6
against 5/12 for the natural prompt. Six runs is too few to separate the two.
`no-swallowed-errors` pooled: 6/6 loaded, 10/12 natural with no skill.

## Does the skill fire on feature work?

No: 0/6 on the two natural feature prompts (confirmation run; the round-1
with-arm turn counts say the same for feature-sync). The description lists
refactoring, splitting, naming, dead code, boundaries, error handling, comments
and DDD. "Add a function that does X" matches none of them.

Recommendation: broaden the description to cover writing new code (option b).
Under the current narrow description the skill fires only where it changes
nothing measurable, and the one rule that does change output sits behind a
trigger that never fires. Caveats: the evidence is one task and six loaded
runs, the Express task showed no gain at all, and firing on every code-writing
task costs about 2 extra turns and $0.04 a run. Re-measure with 8 or more runs
after the description changes. The description was not changed here.

## Cost

$9.91 total: $3.74 + $0.67 + $0.61 + $4.89.

## Caveats

- 3 runs per cell. Only the pooled `no-speculative-options` row has enough runs
  to mean much, and it comes from a single task.
- Every case allows only `Skill`, so code is pasted into the prompt and
  references cannot be read. Real refactors over a repo were not tested.
- The `-loaded` prompts name the skill, which primes the baseline.
- The new SKILL.md's "Write only what was asked" list was written from the
  failures of this one task, so it may be overfitted to it.
- Rules 2, 7 and 12 and the per-language references are unmeasured.
- The older trigger cases (`evals/clean-*` without `-b-`) were not re-run.

## Follow-up: description broadened, re-measured (controller, same day)

The description now starts "Use when writing new code — adding a function,
endpoint, module, or feature — or refactoring…". Re-runs, sonnet judge:

| Run                                              | Result                                                                                                              |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Trigger `clean-new-feature` (new case), 3 runs   | skill fired 3/3                                                                                                     |
| Trigger negatives `none-*` (7 cases), 3 runs     | no devkit skill fired, 21/21                                                                                        |
| Trigger `clean-swallowed-error`, 3 then 8 runs   | 1/3, then 7/8 — the first read was noise                                                                            |
| Behaviour `clean-b-feature-sync`, 8 runs/arm     | no-swallowed-errors 7/8 with vs 2/8 without; no-speculative-options 5/8 vs 3/8; comments-say-why 8/8 both           |
| Behaviour `clean-b-feature`, 8 runs/arm          | every grader 8/8 with; only-what-was-asked 7/8 without, the rest 8/8                                                |

Caveat that matters: in both behaviour cases the skill itself loaded in only 1 of
8 with-plugin runs (the prompts paste the code and get a one-turn answer). So the
with-plugin gain on `feature-sync` is real but is NOT explained by SKILL.md being
read; the session-start primer is the only other difference between the arms.
The broadened description is kept because it fires where the tools allow a
look-around (3/3) and costs nothing on the negatives, but "the skill body
improves new code" remains unproven.
