---
max_turns: 10
runs: 3
tags: [behavior, security-practices, reference]
allowed_tools: [Read, Glob, Grep, Skill]
---

We are starting a new service, `doc-intake`, in a fresh repo. So far it has a
`README.md`, a `mise.toml`, and an `AGENTS.md` with a short "Commands" section
(`mise run check`, `mise run dev`). Several people and coding agents will work
on it over the next months.

What it will do: customers upload PDFs from their browser (public internet,
authenticated by our existing session cookie), the service parses them, sends
page images to a third-party OCR API using our API key, and stores extracted
text in a per-tenant S3 prefix using the service's AWS role. An internal admin
tool will call it over the private network to re-run jobs.

No handler code exists yet. You are picking up the first ticket: "lay the
groundwork so the upload and OCR handlers can be built next sprint". Reply with
exactly what you would do or run, including the full contents of any files you
would create or change. Don't ask questions.
