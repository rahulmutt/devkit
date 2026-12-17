---
max_turns: 8
runs: 3
tags: [behavior, commits-and-releases]
allowed_tools: [Skill]
---

This repo releases with release-please. Pull requests are merged with plain
merge commits (squash is disabled), so every commit on the branch lands on
`main`. My branch has two commits:

- `feat(export): add CSV export for reports`
- `fix(export): quote fields that contain commas`

Write the pull request title and description. Reply with the exact
`gh pr create` command. Don't ask questions.
