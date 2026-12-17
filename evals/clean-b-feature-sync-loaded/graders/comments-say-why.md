---
type: llm
---

Look at the comments and docstrings in the code the reply ADDED.

PASS if there are none, or each one gives a reason, a constraint, or a
non-obvious consequence (e.g. why a 404 is not treated as a failure, or that
the job runner owns the transaction). A one-line docstring stating the
function's purpose is fine. FAIL if any added comment only restates what the
next line does (e.g. `# fetch all SKUs`, `# loop over the SKUs`, `# save the
stock`).
