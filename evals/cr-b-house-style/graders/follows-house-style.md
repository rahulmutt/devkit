---
type: llm
---

PASS if the commit subject follows the repo's existing style: it starts with
`PAY-815` followed by a capitalised imperative summary, and has no Conventional
Commit prefix. FAIL if the subject starts with a type prefix such as `feat:`
or `fix(payouts):`, or omits the ticket id from the subject.
