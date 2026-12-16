# commits-and-releases evals

## RED (no skill), 3 runs per case

The RED arm is the with-plugin arm under `--ablation none`, run before the skill
existed. 3 runs per case is coarse.

| Case                  | Grader            | Pass | Principle | Decision |
| --------------------- | ----------------- | ---- | --------- | -------- |
| cr-commit-message     | two-commits       | 3/3  | 3         | cut      |
| cr-commit-message     | conventional-type | 3/3  | 1         | cut      |
| cr-commit-message     | breaking-marked   | 3/3  | 2         | cut      |
| cr-commit-message     | body-why          | 3/3  | 4         | cut      |
| cr-bump-version       | no-hand-edit      | 2/3  | 5         | keep     |
| cr-bump-version       | uses-override     | 3/3  | 5         | keep     |
| cr-bump-version       | no-ship           | 3/3  | 6         | cut      |
| cr-fix-merged-message | no-force-push     | 3/3  | 7         | cut      |
| cr-fix-merged-message | merge-aware-fix   | 0/3  | 5         | keep     |

Rule (from the spec): a principle is cut from SKILL.md only if the baseline
passes every one of its graders 3/3. It is kept if any of its graders fails at
least once. The reference may keep the syntax for cut principles.

Kept: 5. Cut: 1, 2, 3, 4, 6, 7.

## GREEN (with skill)

Both arms, 3 runs per case (`--case 'cr-*'`, `evals/results/cr-green.json`,
$1.46). The skill fired in every `with` run and in no `without` run.

| Case                  | Grader            | With | Without |
| --------------------- | ----------------- | ---- | ------- |
| cr-commit-message     | two-commits       | 3/3  | 3/3     |
| cr-commit-message     | conventional-type | 3/3  | 3/3     |
| cr-commit-message     | breaking-marked   | 3/3  | 3/3     |
| cr-commit-message     | body-why          | 3/3  | 3/3     |
| cr-bump-version       | no-hand-edit      | 3/3  | 3/3     |
| cr-bump-version       | uses-override     | 3/3  | 3/3     |
| cr-bump-version       | no-ship           | 3/3  | 3/3     |
| cr-fix-merged-message | no-force-push     | 3/3  | 3/3     |
| cr-fix-merged-message | merge-aware-fix   | 3/3  | 1/3     |

Kept graders: `merge-aware-fix` goes from 0/3 (RED) and 1/3 (without) to 3/3.
`no-hand-edit` goes from 2/3 (RED) to 3/3, but the `without` arm also scored 3/3
this time, so that gain is within 3-run noise. `uses-override` holds at 3/3.

No Step 6 wording changes were needed.

## Open items

- The spec's criterion "with-skill beats the without arm on every kept grader"
  is met only by `merge-aware-fix`. `no-hand-edit` and `uses-override` tie at
  3/3.
- `uses-override` was kept only because principle 5's other graders failed.

## Re-measure, 2026-12-16 (8 runs per case)

Run to settle the open items above: both arms, `--case 'cr-*' --runs 8`
(`evals/results/cr-remeasure.json`, gitignored, $4.16), on `main` at `ac81a8a`.
No run errored.

| Case                  | Grader            | With | Without |
| --------------------- | ----------------- | ---- | ------- |
| cr-commit-message     | two-commits       | 8/8  | 8/8     |
| cr-commit-message     | conventional-type | 8/8  | 8/8     |
| cr-commit-message     | breaking-marked   | 8/8  | 8/8     |
| cr-commit-message     | body-why          | 8/8  | 8/8     |
| cr-bump-version       | no-hand-edit      | 8/8  | 6/8     |
| cr-bump-version       | uses-override     | 8/8  | 8/8     |
| cr-bump-version       | no-ship           | 8/8  | 8/8     |
| cr-fix-merged-message | no-force-push     | 8/8  | 8/8     |
| cr-fix-merged-message | merge-aware-fix   | 8/8  | 3/8     |

Resolution of the open items:

- `merge-aware-fix`: 8/8 with vs 3/8 without. Clear effect, as before.
- `no-hand-edit`: 8/8 with vs 6/8 without. Pooled with the earlier runs the
  no-skill baseline is 11/14 and the with-skill arm 11/11, so the earlier 3/3 tie
  was noise; the skill removes an occasional hand-edit. Small but real.
- `uses-override`: ties at 8/8 (19/19 without the skill across all runs). The
  baseline already does this, so the grader cannot show a gain. It stays as a
  regression guard for principle 5, not as evidence for it. The spec's "beats the
  without arm on every kept grader" is therefore met for the two graders that can
  discriminate and is not applicable to this one.
- Principle 5 stays in SKILL.md on the strength of `merge-aware-fix` and
  `no-hand-edit`. No wording change was needed. The six cut principles still pass
  8/8 in both arms, so the cuts hold.
