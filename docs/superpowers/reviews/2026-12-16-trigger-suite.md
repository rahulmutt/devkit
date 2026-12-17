# Trigger suite, harder cases (2026-12-16)

The suite stood at 26 cases, 78/78, and could no longer show a change. Twenty
cases were added: 13 implicit prompts that don't name the domain, 3 that need two
skills, and 4 near-miss negatives (`none-explain-jwt`, `none-git-log`,
`none-summarise-readme`, `none-run-tests`).

Full run, 46 cases × 3, `--ablation none`: $16.70. 45 cases passed 3/3.

- Failed: `test-bugfix` ("parseDuration("90m") returns 90 instead of 5400. Fix
  it.") — `testing-practices` fired 0/3. The description said "adding a
  regression test for a bug fix", which a plain bug-fix prompt doesn't match. It
  now says "fixing a bug (it needs a regression test)"; re-run 3/3.
- All three multi-skill cases loaded both skills 3/3, including
  `multi-slow-pipeline` (`ci-pipelines` + `testing-practices`), so the shared
  "CI is slow" trigger is working as intended.
- After `writing-clean-code`'s description was broadened to new code, the seven
  negatives were re-run: 21/21. `clean-new-feature` (new) fires 3/3.

The suite is still close to saturated (one real miss in 46). The behaviour evals
(`*-b-*` cases, one review doc per skill dated 2026-12-16) are where the skills
actually separate from the baseline.

Judge note: behaviour graders default to a haiku judge, which wrongly failed
correct long replies in both arms in several runs. Trust only wide splits (3/3 vs
0/3 or 1/3); use `--judge-model sonnet` for anything closer.
