---
name: developer-environment
description: Use when installing or upgrading any tool, runtime, CLI, or library — brew, apt, npm i -g, pip install, cargo install, nvm, pyenv, asdf — editing mise.toml or .tool-versions, bumping or pinning versions, adding a dependency, hitting "command not found", setting up a dev or CI toolchain, reviewing Renovate or Dependabot version bumps, or considering Bazel.
---

# Developer Environment

Tools come from **mise**, pinned exactly, in the repo's `mise.toml`. What mise
cannot supply comes from **devenv.nix**. Nothing is installed per machine.

## What you would get wrong without this

### Install through mise, not the machine's package manager

Not `brew`, `apt`, `npm i -g`, `pip install`, `cargo install`, `go install`, a
`curl | sh` script, or a Makefile target that downloads a binary. This holds
even when the repo has no `mise.toml` yet: create it.

```bash
mise registry | grep <tool>            # in the registry?
mise use --pin <tool>@<version>        # writes the exact version, e.g. node = "22.11.0"
mise install
<tool> --version                       # must print the pinned version (real binary name: rg for ripgrep)
```

- Always pass `--pin`. Bare `mise use` writes a fuzzy version (`node = "22"`).
- Not in the registry? Use a backend, still pinned:
  `mise use --pin "cargo:ripgrep@14.1.1"` (also aqua, ubi, npm, pipx, go, asdf).
- Run the version check every time. If the output doesn't match the pin, the
  install is not done; don't report it as installed.
- Commit `mise.toml`. Teammates and CI then only run `mise install`.

### System libraries and local services go in devenv.nix

For anything mise cannot provide (a shared library such as `libvips` or `libpq`,
a local Postgres or Redis server, a niche Nix package), add it to `devenv.nix`:
`packages = [ pkgs.vips ];`, `services.postgres.enable = true;`. Don't use
per-OS `brew`/`apt` instructions, a Brewfile, or docker compose for the dev
environment. Languages and CLIs stay in `mise.toml`; each tool is declared in
one place only. Template: [`references/devenv.nix`](references/devenv.nix).

### Upgrades: aged releases, and check the old pin when the gate fails

1. **Take a release only once it is 14 days old**, unless it fixes a
   vulnerability. A broken or compromised release is usually pulled inside that
   window. Look up the publish date before pinning; if the newest is younger,
   pin the newest that is old enough. In Renovate:
   `"minimumReleaseAge": "14 days"`.
2. `mise outdated`, then `mise upgrade --bump` rewrites the pins and keeps them
   exact. Don't pass `@latest`: it writes a floating `latest` into the file.
3. **When a check fails after the bump, run it on the old pin first:**
   `mise x <tool>@<old> -- <cmd>`. If it fails there too, the failure predates
   the bump. Fix it separately and say so; don't blame or revert the bump.

The rest of the upgrade routine (other places the version is pinned, the full
gate) is in [`references/decision-tree.md`](references/decision-tree.md), with
worked install examples.

## Application dependencies

Libraries belong to the language's package manager (`pnpm`, `cargo`, `go mod`,
`uv`), which mise installs. Commit the lockfile. When you add or decline a
dependency, say what it costs: each one is code to update, audit, and trust,
with its transitive tree. Scanning dependencies for CVEs belongs to
`security-practices`.

## Bazel

Only on a real trigger, and installed as `mise use --pin bazelisk@<version>`
plus `.bazelversion`. Triggers and the phased path:
[`references/bazel-migration.md`](references/bazel-migration.md).

## Boundaries with sibling skills

- `ci-pipelines` owns the CI workflow: pinning actions, caching, the updater
  (Renovate or Dependabot) that keeps these pins current.
- `security-practices` owns dependency scanning (SCA) and secrets.
- `navigable-codebases` owns task names and the getting-started docs that tell
  a newcomer to run `mise install`.

Starter file: [`references/mise.toml`](references/mise.toml).
