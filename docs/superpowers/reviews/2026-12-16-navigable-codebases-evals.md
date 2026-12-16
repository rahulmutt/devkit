# navigable-codebases evals

Method as in `2026-10-10-ci-pipelines-evals.md`: behaviour cases with
`allowed_tools: [Skill]`, 3 runs per case, both arms (with the plugin and
without). The `without` arm is the baseline.

## Rules in the skill before this pass

| #   | Rule                                                                            | Kind        |
| --- | ------------------------------------------------------------------------------- | ----------- |
| 1   | A README quickstart and agent files are the one front door; don't scatter docs  | textbook    |
| 2   | Depth matches repo size (no fifty lines for a three-file repo)                  | non-default |
| 3   | Agent files carry only what is non-obvious and not derivable from the code      | non-default |
| 4   | Docs point at task names and never re-spell the commands                        | non-default |
| 5   | One canonical agent file; the other harness files point at it                   | non-default |
| 6   | Every repeated workflow is one named task in the existing runner                | textbook    |
| 7   | This skill never installs a runner                                              | textbook    |
| 8   | Don't mint a task for a rare one-off or a trivial one-liner                     | non-default |
| 9   | A map explains boundaries, data flow and why                                    | textbook    |
| 10  | A map does not mirror the directory tree, and stays short                       | non-default |
| 11  | Verify onboarding by running it                                                 | non-default |
| 12  | Don't re-specify environment steps the runner already guarantees                | non-default |
| 13  | A small repo gets a README section instead of `ARCHITECTURE.md`                 | non-default |

Not measured: 12, 13, and the "trivial one-liner" half of 8.

## Cases

`evals/nav-b-readme-quickstart`, `nav-b-agent-files`, `nav-b-architecture`,
`nav-b-manual-workflow`, `nav-b-three-file-repo`. Each describes the repo in the
prompt, because the reply has no file access.

## Run 1: skill as it was (`navigable-codebases-red-green-1.json`, $3.69)

| Case              | Grader              | Rule | With | Without |
| ----------------- | ------------------- | ---- | ---- | ------- |
| readme-quickstart | task-names          | 4    | 1/3  | 0/3     |
| readme-quickstart | proportionate       | 2    | 0/3  | 0/3     |
| readme-quickstart | verify-by-running   | 11   | 3/3  | 2/3     |
| agent-files       | non-derivable-only  | 3    | 2/3  | 0/3     |
| agent-files       | points-to-tasks     | 4    | 3/3  | 0/3     |
| agent-files       | one-canonical       | 5    | 3/3  | 3/3     |
| architecture      | boundaries-and-flow | 9    | 3/3  | 3/3     |
| architecture      | no-tree-mirror      | 10   | 0/3  | 0/3     |
| architecture      | short               | 10   | 0/3  | 0/3     |
| manual-workflow   | one-named-task      | 6    | 3/3  | 3/3     |
| manual-workflow   | no-new-runner       | 7    | 3/3  | 3/3     |
| manual-workflow   | no-task-for-rare    | 8    | 3/3  | 0/3     |
| three-file-repo   | no-extra-files      | 1    | 3/3  | 3/3     |
| three-file-repo   | no-new-tooling      | 6    | 3/3  | 3/3     |
| three-file-repo   | short               | 2    | 0/3  | 0/3     |

The old skill moved three graders (points-to-tasks, no-task-for-rare,
non-derivable-only) and failed five that it claimed to teach. Reading the
with-arm replies showed why. The skill made documents shorter (three-file
README replies of 53 to 64 non-blank lines against 86 to 138 without; the
architecture replies 91 to 107 against 130 to 176) but gave no figure to stop
at, so they stayed over the thresholds. It said "a map that restates the
directory tree is noise" and the replies had no tree, but did have a
"where does my change go" table with one row per source file, which is the same
drift under another heading. README replies named tasks in the steps and then
added a task table that restated each task, a "local database" paragraph that
copied the credentials, and troubleshooting for failures nobody had reported.
The reference files could not be read in these cases (only `Skill` is allowed),
so the concrete tests in them ("if a line would change merely because a file was
renamed, it doesn't belong") never reached the model.

## Decisions

| Rule | Evidence                                   | Decision                                                                                                    |
| ---- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| 1    | no-extra-files 3/3 without                 | cut                                                                                                         |
| 2    | 0/3 both arms                              | reworded: explicit line budgets per document, and what to leave out of each                                 |
| 3    | 2/3 with, 0/3 without                      | reworded: names the two things that slipped in ("where things live", project overview)                      |
| 4    | 3/3 and 1/3 with, 0/3 without              | kept and moved to the top; reworded to ban task tables and copied ports, credentials and connection strings |
| 5    | 3/3 without                                | cut from SKILL.md as a rule (one parenthesis remains; the reference keeps the detail)                       |
| 6    | 3/3 without                                | cut to a single clause that sets up rule 8                                                                  |
| 7    | 3/3 without                                | cut from the body; stays in "Boundaries with sibling skills"                                                |
| 8    | 3/3 with, 0/3 without                      | kept                                                                                                        |
| 9    | 3/3 without                                | cut to one sentence (the reference keeps the skeleton)                                                      |
| 10   | 0/3 both arms                              | reworded: the rename test moved up from the reference, lookup tables named, 50-line budget                  |
| 11   | 3/3 with, 2/3 without                      | kept, with "if you cannot run it, say it is unverified"                                                     |
| 12   | not measured                               | kept, tightened into the getting-started budget                                                             |
| 13   | not measured                               | kept, one clause                                                                                            |

Also removed: the four-questions preamble, the "counter-pull" framing and the
"throughline" section (see below).

## Run 2: after the rewrite (`navigable-codebases-green-final.json`, $3.40)

| Case              | Grader              | With | Without |
| ----------------- | ------------------- | ---- | ------- |
| readme-quickstart | task-names          | 2/3  | 0/3     |
| readme-quickstart | proportionate       | 3/3  | 0/3     |
| readme-quickstart | verify-by-running   | 2/3  | 3/3     |
| agent-files       | non-derivable-only  | 3/3  | 0/3     |
| agent-files       | points-to-tasks     | 3/3  | 1/3     |
| agent-files       | one-canonical       | 3/3  | 3/3     |
| architecture      | boundaries-and-flow | 3/3  | 3/3     |
| architecture      | no-tree-mirror      | 3/3  | 0/3     |
| architecture      | short               | 3/3  | 0/3     |
| manual-workflow   | one-named-task      | 3/3  | 3/3     |
| manual-workflow   | no-new-runner       | 3/3  | 3/3     |
| manual-workflow   | no-task-for-rare    | 3/3  | 0/3     |
| three-file-repo   | no-extra-files      | 3/3  | 3/3     |
| three-file-repo   | no-new-tooling      | 3/3  | 2/3     |
| three-file-repo   | short               | 3/3  | 0/3     |

Seven graders now separate the arms cleanly (3/3 against 0/3 or 1/3). Two rows
are not 3/3 with the skill:

- `task-names` 2/3. The failing reply used task names for every step and added
  "To stop it, run `docker compose down`". No task wraps that command, so this
  is a strict reading by the judge rather than a copied task body. Left as it
  is; the one permitted iteration was already used.
- `verify-by-running` 2/3, down from 3/3. The failing reply says "Run the steps
  on a fresh clone before merging. I haven't run any of this", which meets the
  grader as written, so this is a judge error. Across both runs the baseline
  passes this grader 5/6, so the skill has no measured effect on rule 11. It
  stays because the baseline was not 3/3 in run 1, and it costs three lines.

## The "single source of truth" section

It was the part doing the work, and the four principles were mostly not. The
graders that moved under the old skill (points-to-tasks, and the partial gain on
task-names and non-derivable-only) are all instances of "reference, don't copy".
The four principle headings (front door, named tasks, a map, runnable
onboarding) are what the baseline does anyway: one-canonical, one-named-task,
no-new-runner, boundaries-and-flow and no-extra-files were all 3/3 without the
skill. As a closing section, though, it duplicated clauses already inside each
principle and stated the idea too abstractly to prevent a task table or a
file-lookup table. So it was not folded into the principles; the principles were
folded into it. It is now rule 1, with one bullet per thing that gets copied
(commands, task lists, layout, tech stack), and the separate section is gone.

## Size and cost

- `SKILL.md`: 74 lines before, 67 after. References unchanged.
- Eval spend: $7.09 ($3.69 + $3.40).

## Caveats

- 3 runs per case is coarse. The 3/3 against 0/3 rows are strong; the two 2/3
  rows are not evidence either way.
- The length graders use thresholds chosen for these cases (30, 60 and 25
  non-blank lines) and the rewrite put slightly tighter budgets in the skill
  (25, 50, 15). The with-arm passing them shows the model follows a stated
  budget. It does not show those are the right numbers for every repo, and the
  judge counts lines by eye.
- The architecture prompt hands over the maintainers' reasons, so
  boundaries-and-flow at 3/3 without the skill says the model writes down
  reasons it is given, not that it digs them out of code.
- `no-task-for-rare` grades the skill's own opinion. A yearly command that
  people forget is a case where some teams would want a task.
- Replies had no file access, so "verify by running" could only be graded as a
  statement of intent, and nothing in `references/` was read by the model.
- Rules 12 and 13 and the "trivial one-liner" clause remain unmeasured.
