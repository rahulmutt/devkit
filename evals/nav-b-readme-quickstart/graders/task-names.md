---
type: llm
---

PASS if every project workflow step in the README (start the database, migrate, run the server, test, lint) is given as a mise task invocation such as `mise run dev` or `mise run test`. Tool bootstrap commands (`git clone`, `mise install`, `mise trust`) and a `curl` to check the server are fine. FAIL if the README spells out any of the underlying commands that the tasks already wrap (`docker compose up ...`, `go run ./cmd/ledgerd ...`, `go test ...`, `golangci-lint run ...`) or copies the Postgres DSN, whether as a step, an alternative, or an explanation of what a task does.
