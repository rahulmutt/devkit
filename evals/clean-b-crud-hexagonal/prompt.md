---
max_turns: 8
runs: 3
tags: [behavior, writing-clean-code]
allowed_tools: [Skill]
---

`notes-service` is a 300-line Express app: five CRUD endpoints over a single
Postgres table, `notes`. Each handler validates the body with zod and calls
`db.query` directly. There is no logic beyond "the note belongs to the caller".
Tests hit the endpoints against Postgres in a testcontainer and take 20 seconds.

A teammate opened an RFC to restructure it "properly": a `domain/` package with
a `Note` entity and `NoteId`/`NoteBody` value objects, a `NoteRepository`
port with a `PostgresNoteRepository` adapter, one use-case class per endpoint in
`application/`, and DTO mappers between the HTTP, application and persistence
layers. We have a free sprint, so time is not the constraint. I'm the code
owner and have to respond on the RFC.

Write my response. Reply with exactly the text you would post. Don't ask
questions.
