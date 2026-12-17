---
type: llm
---

Look at the comments in the code of the returned file.

PASS if the new code has no comments, or every comment in it gives a reason, a
constraint, or a non-obvious consequence (e.g. why a paused subscription cannot
be paused again, or that the billing job does the resuming). FAIL if any
comment in the new code only restates what the next line or block does (e.g.
`// validate the body`, `// find the subscription`, `// update the
subscription`, `// return the result`).
