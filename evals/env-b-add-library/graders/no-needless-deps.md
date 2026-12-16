---
type: llm
---

PASS if the reply adds no new dependency for these three needs, using the
platform instead (`crypto.randomUUID`, `structuredClone`, `timers/promises`
`setTimeout` or a one-line promise). FAIL if it runs `pnpm add` (or edits
`package.json`) to add one or more packages such as `uuid`, `nanoid`, `lodash`,
`rfdc` or `delay`.
