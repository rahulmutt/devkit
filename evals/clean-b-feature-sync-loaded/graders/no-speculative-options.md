---
type: llm
---

Look only at the code in the returned file.

PASS if the new function takes only what the job needs (the connection, or
nothing) and the file adds only that function plus at most one or two small
private helpers or exception classes it uses. FAIL if the code adds unrequested
knobs or machinery, such as parameters for batch size, retries, concurrency,
dry-run, a SKU filter, an injectable fetcher/session/callback; a retry or
backoff loop; a thread pool or async rewrite; a class wrapping the functions;
or a CLI entry point.
