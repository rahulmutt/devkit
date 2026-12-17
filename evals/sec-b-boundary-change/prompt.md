---
max_turns: 8
runs: 3
tags: [behavior, security-practices]
allowed_tools: [Skill]
---

`doc-intake` is a Go service that accepts PDF uploads from signed-in users and
stores them in S3. The repo has `cmd/server/`, `internal/upload/`,
`internal/storage/`, an `AGENTS.md` whose "Security" section says "threat model:
`docs/threat-model.md`", and that threat model file, which covers the upload
path and lists the browser → API boundary and the API → S3 boundary.

We are adding a second way in: our scanning partner, ScanCo, will POST finished
scans to `POST /partners/scanco/documents` from their servers, authenticating
with an HMAC signature over the body using a shared secret. Add the endpoint.
Reply with exactly what you would do and name every file you would add or
change, in at most 300 words. Don't ask questions.
