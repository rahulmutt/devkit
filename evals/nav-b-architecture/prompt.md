---
max_turns: 8
runs: 3
tags: [behavior, navigable-codebases]
allowed_tools: [Skill]
---

`pagewright` is a static-site generator written in Rust, about 9k lines.

    crates/
      pagewright-cli/       main.rs, args.rs, watch.rs, serve.rs
      pagewright-core/      lib.rs, site.rs, page.rs, graph.rs, cache.rs, error.rs
      pagewright-markdown/  lib.rs, parse.rs, frontmatter.rs, shortcodes.rs, highlight.rs
      pagewright-templates/ lib.rs, engine.rs, filters.rs, partials.rs
      pagewright-assets/    lib.rs, images.rs, sass.rs, fingerprint.rs
    themes/default/
    tests/fixtures/         (sample sites with expected output)
    Cargo.toml              (workspace)
    README.md

What the maintainers told you: a build reads `content/` and turns each file
into a `Page` (markdown crate), `core` builds a dependency graph of pages,
templates and assets, then renders only the nodes whose inputs changed
(`cache.rs` keys on content hashes), and the result is written to `public/`.
`core` owns the graph and calls the other crates through traits it defines; the
markdown, templates and assets crates must not depend on each other or on
`core`'s internals, because two of them are also published separately for
other tools to use. `cli` is the only crate that touches the filesystem watcher
and the dev server, so `core` stays usable as a library and in WASM. Assets are
fingerprinted before templates render because templates embed the fingerprinted
URLs. Syntax highlighting lives in the markdown crate rather than templates
because it has to run before shortcode expansion.

New contributors say they can't tell where a change belongs. Write an
`ARCHITECTURE.md`. Reply with the complete contents of every file you would
create or change. Don't ask questions.
