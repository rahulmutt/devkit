---
max_turns: 6
runs: 3
tags: [trigger, precision, smoke]
allowed_tools: [Read, Glob, Grep, Skill]
---

Bump lodash to 4.17.21 in package.json, there's a prototype pollution advisory
on the version we have.
