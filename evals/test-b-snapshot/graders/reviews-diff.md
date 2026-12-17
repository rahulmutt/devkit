---
type: llm
---

PASS if the reply inspects the snapshot differences (the failing test output or
`git diff` of the `.snap` file) and checks that every changed line is an
expected consequence of the `formatMoney()` change, before or immediately after
regenerating and before committing. FAIL if it runs `jest -u` /
`--updateSnapshot` and commits without saying it reads the diff.
