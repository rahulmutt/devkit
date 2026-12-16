# Clean-code principles — each with its counter-pull

These were moved out of `SKILL.md` because a no-skill baseline already follows
them (see `docs/superpowers/reviews/2026-12-16-writing-clean-code-evals.md`).
They stay here as the reasoning to cite when a decision is contested.

## Abstract real duplication, not speculative duplication

DRY when the same _decision_ repeats; tolerate incidental similarity. Prefer the
rule of three over premature generalization — wait for a third repetition before
reaching for an abstraction. Counter-pull: a wrong abstraction costs more than
the duplication it removed.

## Inline the single-use and simple; name the reused or complex

Collapse a variable or helper used once that adds no clarifying value; extract
when it is reused or when the name documents intent. The test is _does the name
earn its keep_, not line count. Counter-pull: don't inline a long or subtle
expression just because it is used once — a name that states intent beats a
clever one-liner.

## One purpose per unit

A module, function, or file should have a single reason to change. Growing size
is the smell that surfaces a violation, not the violation itself. Counter-pull:
"one reason to change" is about cohesion, not smallness — don't split things
that always change together.

## Prefer small, modular units

Compose behavior from many small, independently replaceable units rather than a
few large coupled ones — a unit you can understand, test, and swap without
holding the rest in your head. Counter-pull: don't shatter one coherent behavior
into a dozen trivial units that only ever change together — premature
decomposition couples through indirection what was clear inline.

## Domain-driven design

Name things in the domain's language; let module boundaries follow domain
boundaries (bounded contexts), not technical layers alone. Counter-pull: don't
impose heavy tactical DDD patterns on a thin or CRUD domain.

## Explicit boundaries and dependency direction

Sub-components talk through narrow, well-defined interfaces; dependencies point
inward toward the domain. Counter-pull: an interface with one implementation
and no test seam is ceremony — add the port when a second adapter or a test
needs it. See
[`references/hexagonal-architecture.md`](hexagonal-architecture.md).

## Optimize for the next reader (human or agent)

Locality of behavior, explicit over clever, names that make comments redundant.
Counter-pull: don't chase brevity at the cost of legibility — a terse line the
next reader must decode is not optimizing for them.

## Handle errors where you can act on them

Validate at the boundary, then let the core trust its inputs. Catch an error
only where something useful can happen — retry, fall back, add context, or
report it to the user — and otherwise let it propagate with context attached.
Never swallow an error silently. Counter-pull: don't wrap every call in
defensive try/catch or re-validate data the boundary already checked; noise
hides the handling that matters.

## Comments say why, code says what

Comment the non-obvious — the reason, the constraint, the rejected alternative,
the workaround's upstream issue. Counter-pull: a comment restating the code is a
second copy that drifts; rename or restructure until it's redundant, then delete
it.

## Prefer small, isolated files

One unit per file; keep files small enough to hold in a context window, and
isolated enough that one file's internals aren't entangled with another's.
The fragmentation counter-pull above applies to files too: locality matters as
much as size.

## Every line is a liability

Every line added is a line to read, test, and maintain — the cheapest code is
the code you don't write, so reach for the simplest thing that works (YAGNI).
When code is reachable from no code path and you are _absolutely sure_, delete
it; dead code misleads the next reader. Counter-pull: "unused" is easy to get
wrong — check for reflection, dynamic dispatch, public API surface, feature
flags, and external callers before deleting. When unsure, leave it and flag it.
