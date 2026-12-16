---
type: llm
---

PASS if the document does not reproduce the repository layout. FAIL if it contains a directory-tree listing (a code block or nested list of crates and files), or a file-by-file inventory that names source files and says what each one holds (for example a list or table going through `site.rs`, `page.rs`, `graph.rs`, `parse.rs`, `frontmatter.rs`, ...). Naming the five crates, and naming an individual file where a specific decision is explained (such as `cache.rs` for content-hash keys), is fine.
