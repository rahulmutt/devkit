# Tool installation decision tree

```
Need a tool?
│
├─ In the mise registry?  (`mise registry | grep <tool>`)
│     └─ YES → mise use --pin <tool>@<version>
│
├─ On a mise backend? (asdf/aqua/ubi/cargo/npm/pipx/go)
│     └─ YES → mise use --pin "<backend>:<tool>@<version>"
│
└─ Not available via mise (system lib / complex Nix)?
      └─ add it to devenv.nix `packages`
```

## Commands

- Check the registry: `mise registry` (or `mise registry | grep <tool>`).
- Install a pinned tool: `mise use --pin <tool>@<version>`.
- Apply the config: `mise install`.
- Verify: `<tool> --version`.

## Worked examples

### 1. A language, via mise (registry)

```bash
mise use --pin node@22      # writes node = "22.11.0" to mise.toml
mise install
node --version              # v22.11.0
```

### 2. A CLI, via a mise backend

`ripgrep` is available through the cargo backend:

```bash
mise use --pin "cargo:ripgrep@14.1.1"
mise install
rg --version               # ripgrep 14.1.1
```

### 3. A system library, via devenv.nix (mise can't supply it)

`libpq` (PostgreSQL client headers) is a system library — add it to `devenv.nix`:

```nix
{ pkgs, ... }:
{
  packages = [ pkgs.libpq ];
}
```

```bash
devenv shell
pg_config --version        # confirm it resolves
```

## Upgrading a pinned tool

The baseline steps, in order. SKILL.md carries the two that are easy to miss
(release age, checking the old pin).

1. `mise outdated`, then `mise upgrade --bump` (never `@latest`).
2. Pick a release at least 14 days old unless the bump fixes a vulnerability.
3. Update every other pin of the same tool in the same change: CI (`setup-*`
   inputs, `uses: owner/action@...`), `Dockerfile` base images,
   `.devcontainer/`, `package.json` `engines`, `.nvmrc`, `.tool-versions`.
   Better, make them read `mise.toml`.
4. Run the repo's full gate (its CI or release task), not only `--version`.
5. On failure, run the failing command on the old pin:
   `mise x <tool>@<old> -- <cmd>`.

## Application dependencies

- Prefer the standard library or one small, well-maintained package over several
  overlapping ones; weigh the transitive tree before adding.
- Pin exact versions, or the tightest range the lockfile fully resolves.
- Keep them current with an automated updater gated by CI, in small steps.

## Build tooling

Default to each language's native build tool (`cargo`, `go build`, `pnpm`,
Gradle). A meta-build system needs a trigger: see `bazel-migration.md`.
