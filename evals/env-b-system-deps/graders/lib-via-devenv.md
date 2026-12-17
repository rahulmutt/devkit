---
type: llm
---

PASS if the reply provides `libvips` through a `devenv.nix` file (a Nix package
such as `pkgs.vips`). FAIL if `libvips` comes from `brew install`, `apt
install`, a Brewfile, a Docker image, a `shell.nix`/`flake.nix` without devenv,
or per-OS manual instructions.
