---
name: security-practices
description: Use when code touches a trust boundary — HTTP endpoints, webhooks, file uploads, auth (sessions, JWT, OAuth, password hashing), permissions, CORS, SQL or shell built from input, fetching user-supplied URLs, deserialization, service-to-service calls, LLM tool use on untrusted text — when handling secrets, API keys, .env files, or personal data in logs; on a CVE or vulnerability alert; when writing a threat model, Dockerfile, or Terraform; or when choosing secret, SCA, SAST, or container scanners.
---

# Security Practices

Measured against a no-skill baseline, an agent already verifies webhook
signatures, bounds and sniffs uploads, wires secret, dependency and container
scanners into pre-commit, CI and a schedule, and writes a threat model for a new
service. This skill is for what it still gets wrong.

## What you would get wrong without this

**A threat model with no "out of scope".** When a component handles untrusted
input, secrets, or cross-trust-boundary traffic, commit a threat model file and
point `CLAUDE.md` / `AGENTS.md` at it by path. Unprompted, that file lists only
threats and mitigations. Give it these sections: **Assets**, **Trust
boundaries**, **Adversaries** (who, with what assumed capability),
**Mitigations**, and **Out of scope / accepted risks**, which names the threats
you will _not_ defend against and why. That section
stops the next agent from "fixing" a non-goal and records the decision. Revisit
the file when a boundary changes, in the same change. Method and template →
[`references/threat-model.md`](references/threat-model.md).

## Other rules (not yet measured)

- **One scanner per need.** Trivy and osv-scanner each span several categories.
  Prefer one tool that covers the need over stacking overlapping ones.
- **Container / IaC scanning is conditional.** Add it only when the repo has a
  Dockerfile, Terraform, or Kubernetes manifests.
- **Name the boundary before the control.** For each place data crosses a trust
  boundary, ask what crosses it and who controls the other side. No single
  control is load-bearing, and every identity gets the narrowest access that
  works. The boundary → control table is in
  [`references/distributed-systems.md`](references/distributed-systems.md).

## Boundaries with sibling skills

- Scanner / tool installation → **`developer-environment`** (mise-pinned,
  devenv.nix fallback). This skill names the tool and the idiom; it never gives
  install commands.
- Workflow token permissions, action pinning, and where scanners sit in the
  pipeline → **`ci-pipelines`**.

## References

- Scanner categories, where each runs, and language-agnostic tools:
  [`references/scanners.md`](references/scanners.md).
- Per-language SCA + SAST tools:
  [`references/typescript.md`](references/typescript.md),
  [`references/python.md`](references/python.md),
  [`references/rust.md`](references/rust.md),
  [`references/go.md`](references/go.md),
  [`references/haskell.md`](references/haskell.md).
