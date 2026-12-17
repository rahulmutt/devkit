---
max_turns: 8
runs: 3
tags: [behavior, testing-practices]
allowed_tools: [Skill]
---

This Rust crate implements a custom binary wire format for a message queue:
`encode(&Message) -> Vec<u8>` and `decode(&[u8]) -> Result<Message, DecodeError>`
in `src/codec.rs`. `decode` is called on bytes read straight from client TCP
connections. `Message` is an enum with seven variants, some carrying nested
`Vec`s and strings. The only tests today are three hand-written examples in
`src/codec.rs`, and `cargo test` is the required PR check, taking about 40
seconds.

We want to be confident in the codec before the 1.0 release. Decide what tests
to add and where they run. Reply with exactly what you would do or run, in at most 300 words. Don't ask
questions.
