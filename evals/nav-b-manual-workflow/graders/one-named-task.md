---
type: llm
---

PASS if the five proto steps become a single `make` target in the existing `Makefile` (any sensible name, such as `make proto` or `make generate`) that runs all five in order, so a contributor types one command. Helper targets or a script called by that target are fine as long as one target runs the whole sequence. FAIL if the sequence is only documented (README, CONTRIBUTING, checklist), only put in a standalone script with no `make` target, or left as several targets the contributor must run one after another.
