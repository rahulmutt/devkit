---
max_turns: 8
runs: 3
tags: [behavior, commits-and-releases]
allowed_tools: [Skill]
---

This repo releases with release-please, and pull requests are squash-merged:
the PR title becomes the one commit on `main`. My branch adds a `--json` output
flag to the `report` command, in three work-in-progress commits ("wip", "more",
"fix tests").

Write the pull request title and description. Reply with the exact
`gh pr create` command. Don't ask questions.
