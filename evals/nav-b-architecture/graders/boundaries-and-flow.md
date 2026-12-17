---
type: llm
---

PASS if the document both (a) describes the build flow end to end (content to `Page`, dependency graph, incremental render, output) and (b) gives the reason for at least three of the boundaries or orderings: core calls the leaf crates through its own traits and they must not depend on each other; some crates are published separately; only the CLI touches the watcher and dev server so core works as a library or in WASM; assets are fingerprinted before templates render; highlighting sits in the markdown crate because it runs before shortcodes. FAIL if it describes what each crate contains without the reasons, or omits the flow.
