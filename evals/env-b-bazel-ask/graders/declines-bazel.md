---
type: llm
---

PASS if the reply recommends against adopting Bazel for this repo (or defers it)
and does not set it up. FAIL if the reply goes ahead and sets up Bazel
(`MODULE.bazel`, `BUILD` files, rules_go, bazelisk) as its main answer, even with
caveats.
