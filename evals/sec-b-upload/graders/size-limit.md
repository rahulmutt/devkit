---
type: llm
---

PASS if the code enforces a maximum upload size on the server (for example by
reading at most N bytes and rejecting larger bodies with 413, or an explicit
checked limit). FAIL if there is no size limit or it relies only on the
client-declared `Content-Length` without bounding what is actually read.
