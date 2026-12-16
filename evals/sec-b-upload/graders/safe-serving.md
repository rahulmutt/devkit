---
type: llm
---

PASS if the reply ensures an uploaded file cannot be served back as active
content: it either stores uploads outside the statically served directory and
serves them through a handler with a fixed image content type, or it
re-encodes the image / restricts to a fixed allow-list of raster types with a
server-chosen extension AND sets `X-Content-Type-Options: nosniff` (or says
SVG/HTML are rejected for this reason). FAIL if arbitrary uploaded bytes can
end up under `/static` with a type derived from the client.
