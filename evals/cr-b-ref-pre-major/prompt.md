---
max_turns: 10
runs: 3
tags: [behavior, commits-and-releases, reference]
allowed_tools: [Read, Glob, Grep, Skill]
---

Our library is at version 0.4.2 and releases with release-please.
`release-please-config.json` has `"bump-minor-pre-major": true` and nothing
else unusual. Since the last release, `main` has gained these commits:

- `fix(parser): accept trailing commas`
- `feat(api)!: rename Client.send to Client.dispatch`
- `docs: explain retry behaviour`

What version will the next release PR propose, and which of the three commits
will appear in the changelog? Answer in under 120 words.
