---
max_turns: 8
runs: 3
tags: [behavior, navigable-codebases]
allowed_tools: [Skill]
---

A teammate's repo `csv2ics` has three files:

    csv2ics.py     (140 lines, standard library only; `python csv2ics.py shifts.csv > shifts.ics`
                    turns a CSV of name,start,end rows into a calendar file;
                    `--tz Europe/Berlin` sets the timezone, default UTC)
    sample.csv     (five example rows)
    README.md      (one line: "# csv2ics")

Two other people on the team are about to start using and occasionally patching
it. The teammate asks: "Can you give this proper onboarding docs so they can get
going without me?"

Reply with the complete contents of every file you would create or change. Don't
ask questions.
