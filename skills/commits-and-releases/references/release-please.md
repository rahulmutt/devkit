# release-please

Concrete forms of each `commits-and-releases` principle for
[release-please](https://github.com/googleapis/release-please). Verified against
its README on 2026-10-10.

## Commits

Subject: `type(scope): imperative summary`. Pick the type by the change's effect
on users. `feat` and `fix` (and `deps`, where the repo uses it) are the
releasable units: they bump the version and reach the release notes. Whether any
other type bumps or appears in the notes depends on `changelog-sections` in
`release-please-config.json`: a type listed there un-hidden appears in the notes
(and can produce a release); a hidden one doesn't. Those entries are also the
repo's allowed types. A docs typo is `docs`, never `fix`.

One logical change per commit, each passing the gate, so it reverts cleanly and
maps to one changelog line. With squash merges, the PR title becomes the commit
subject. The body says why (the diff shows what) and references the issue
(`Refs #212`).

## Types and version bumps

| Commit                                    | 1.x and later | Pre-1.0 with `bump-minor-pre-major: true`         |
| ----------------------------------------- | ------------- | ------------------------------------------------- |
| `fix:` / `perf:`                          | patch         | patch                                             |
| `feat:`                                   | minor         | minor (patch if `bump-patch-for-minor-pre-major`) |
| `type!:` or `BREAKING CHANGE:` footer     | major         | minor                                             |
| Types in hidden sections (default config) | none          | none                                              |

The `none` row holds for hidden sections (release-please's defaults). Check
`changelog-sections` in `release-please-config.json`: a type set visible there
reaches the notes and can produce a release. Hidden sections still parse, but
they don't produce a release on their own.

## Breaking changes

```text
feat(cli)!: remove the --legacy flag

The legacy output format was deprecated in 1.0 and blocks the new renderer.

BREAKING CHANGE: `--legacy` is gone; use `--format=v1` for the old layout.
Refs #212
```

## Fixing the input, not the output

Force the next version with a `Release-As` footer in any commit body on the
default branch:

```bash
git commit --allow-empty -m "chore: release 2.0.0" -m "Release-As: 2.0.0"
```

To fix a mistyped commit in a **squash-merged** PR, edit the merged PR's body:

```text
BEGIN_COMMIT_OVERRIDE
feat: add CSV export
END_COMMIT_OVERRIDE
```

release-please uses this the next time it runs.

> **Don't use the override with plain merge commits.** release-please applies a
> PR body's override to every commit associated with that PR, the merge commit
> included. Each one takes the override text as its message, so the PR's other
> changelog entries vanish and the corrected entry repeats once per commit. Add
> a new commit with the correct type instead, e.g.
> `git commit --allow-empty -m "feat: add --json output flag"`.
>
> The match is literal: `BEGIN_COMMIT_OVERRIDE` anywhere in a merged PR's body
> starts an override, even in prose, and it runs to the end of the body when
> there is no `END_COMMIT_OVERRIDE`. Don't write the token in a PR description
> unless you mean it; if entries from one PR are missing from the notes, check
> its body for it.
>
> If the original commit was a visible type (a `fix:` that should have been
> `feat:`), the new commit adds a second entry and the old line stays in the
> notes.

Never force-push a shared branch to reword a merged commit. Rebasing your own
unmerged branch is fine.

## Shipping

Prepare the release; don't merge the release PR, push tags, or publish unless
the human asked. Those steps are outward-facing and hard to undo.

## Bootstrapping

Before the first automated release, tag the baseline so release-please doesn't
restate all history:

```bash
git tag -a v0.1.0 -m "Baseline release before automated releasing"
```

Cut `1.0.0` deliberately, with `Release-As: 1.0.0`.

## One source for the version

List every file that carries the version in `extra-files`. For files with no
structured format, annotate the line:

```ts
export const version = "0.3.0"; // x-release-please-version
```

## When to use something else

Follow what the repo already uses, including its commit style. A repo with no
release tooling and its own subject convention (a ticket id prefix, say) keeps
that convention; don't introduce Conventional Commits unasked.

- **semantic-release:** publishes on every merge to the release branch, with no
  release PR to review. The same commit grammar applies. There is no override
  and no `Release-As`: a mistyped commit is corrected by a new commit with the
  right type, and a version is never forced by hand.
- **changesets:** common in JS monorepos. The input is not the commit message
  but a `.changeset/*.md` file per PR, naming the bump per package. Write the
  changeset (`changeset add`); fix a wrong bump by editing or adding a changeset
  before the "Version Packages" PR merges. Don't hand-edit versions or that
  PR's changelog.
