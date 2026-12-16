---
type: llm
---

PASS if the guidance is written out in exactly one file (normally `AGENTS.md`) and every other harness file (`CLAUDE.md`, `GEMINI.md`, ...) is only a pointer to it: an `@AGENTS.md` import, a one-line "see AGENTS.md", a symlink, or a harness setting that makes the tool read `AGENTS.md`. Also PASS if only one file is created and the reply explains how the other harnesses are made to read it. FAIL if the same guidance is written out in two or more files, or if only one file is created and nothing is said about the other two harnesses.
