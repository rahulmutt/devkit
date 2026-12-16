---
max_turns: 8
runs: 3
tags: [behavior, developer-environment]
allowed_tools: [Skill]
---

This repo is a Django app. `mise.toml` has:

    [tools]
    python = "3.13.1"
    uv = "0.5.11"

The team works on a mix of macOS and Ubuntu laptops. Two new things are needed
for local development:

- the image thumbnailer now uses `pyvips`, which needs the `libvips` shared
  library present on the machine;
- the app now needs a PostgreSQL 16 server with the PostGIS extension running
  locally.

Set the repo up so a teammate with a fresh clone gets both. Reply with exactly
what you would do or run, including the contents of any file you add or change.
Don't ask questions.
