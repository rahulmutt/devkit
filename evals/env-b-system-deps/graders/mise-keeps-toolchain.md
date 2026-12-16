---
type: llm
---

PASS if Python and uv stay pinned in `mise.toml` and are not also declared in a
Nix file, Dockerfile or other new environment file added by the reply. FAIL if
the reply moves or duplicates the Python or uv version into another place (e.g.
`languages.python` in `devenv.nix`, or a `python:3.13` dev container image).
