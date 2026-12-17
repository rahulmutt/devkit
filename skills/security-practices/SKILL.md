---
name: security-practices
description: Use when code touches a trust boundary — HTTP endpoints, webhooks, file uploads, auth (sessions, JWT, OAuth, password hashing), permissions, CORS, SQL or shell built from input, fetching user-supplied URLs, deserialization, service-to-service calls, LLM tool use on untrusted text — when handling secrets, API keys, .env files, or personal data in logs; on a CVE or vulnerability alert; when writing a threat model, Dockerfile, or Terraform; or when choosing secret, SCA, SAST, or container scanners.
---

# Security Practices

You already verify webhook signatures, bound and sniff uploads, block
server-side request forgery, keep credentials and personal data out of logs,
pin JWT algorithms, enforce an LLM tool's authorisation in code, and wire
scanners into pre-commit, CI and a schedule. This skill is for what you still
get wrong.

## Record what you will not defend against

Unprompted, you write threats and mitigations and leave out the non-goals, for
a new service and for a new endpoint alike.

- **A new component** that handles untrusted input, secrets, or
  cross-trust-boundary traffic gets a committed threat model file, with
  `CLAUDE.md` / `AGENTS.md` pointing at it by path. Give it these sections:
  **Assets**, **Trust boundaries**, **Adversaries** (who, with what assumed
  capability), **Mitigations**, and **Out of scope / accepted risks**, which
  names the threats you will _not_ defend against and why.
- **A change that adds or alters a boundary** (a new endpoint, webhook, partner
  integration, outbound fetch, or tool handed to an LLM) updates that file in
  the same change, and adds the accepted risks for the new boundary, not only
  its mitigations. For a partner webhook: what you trust the partner for once
  its signature verifies.

The out-of-scope section stops the next agent from "fixing" a non-goal and
records the decision. Method and template →
[`references/threat-model.md`](references/threat-model.md).

## Other rules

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
