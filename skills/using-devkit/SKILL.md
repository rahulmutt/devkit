---
name: using-devkit
description: Use when starting any conversation or new engineering task in a repo with devkit installed — establishes that devkit skills exist and must be checked before acting.
---

# Using Devkit

You have devkit skills. Devkit is a small marketplace of developer-workflow
skills that work across AI coding agents.

**Before acting on a task, check whether a devkit skill applies.** If one does,
invoke it and follow it. Even a small chance a skill applies means you should
check.

## Two rules for every code change

These apply whether or not a skill loads:

- **Write only what was asked.** No extra options, parameters, thresholds,
  retries, or abstractions the request did not call for. If one looks likely to
  be needed, say so in one line after the code.
- **Let errors reach whoever already handles failure.** Catch only a specific
  condition you can act on; never catch broadly to log and continue.

## Available skills

Each entry says when to load that skill. Load every one that matches — a single
task often needs several (a new webhook endpoint → security-practices and
testing-practices).

<!-- BEGIN GENERATED: skill index -->

- **ci-pipelines** — Use when creating or editing CI workflows (.github/workflows, .gitlab-ci.yml, Buildkite pipelines), adding a nightly, scheduled, or cron job; when CI is slow, flaky, or fails only in CI; when pinning or updating GitHub Actions or setting up Renovate or Dependabot; or when configuring CI caching, required checks, branch protection, or workflow token permissions.
- **commits-and-releases** — Use when writing commit messages or splitting work into commits; when writing a pull request title or description; when cutting, versioning, or tagging a release; when editing a CHANGELOG or bumping a version number; when setting up or fixing release-please, semantic-release, or changesets; or when a release has the wrong version or is missing changelog entries.
- **developer-environment** — Use when installing or upgrading any tool, runtime, CLI, or library — brew, apt, npm i -g, pip install, cargo install, nvm, pyenv, asdf — editing mise.toml or .tool-versions, bumping or pinning versions, adding a dependency, hitting "command not found", setting up a dev or CI toolchain, reviewing Renovate or Dependabot version bumps, or considering Bazel.
- **navigable-codebases** — Use when writing or updating a README, AGENTS.md, CLAUDE.md, GEMINI.md, ARCHITECTURE.md, CONTRIBUTING.md, .cursor/rules, copilot-instructions.md, or onboarding docs; when documenting the architecture or where code lives; when setting up a new repository; when adding or naming task-runner commands (mise tasks, Makefile, justfile, npm scripts); or when getting-started steps are missing, stale, or slow for newcomers.
- **security-practices** — Use when code touches a trust boundary — HTTP endpoints, webhooks, file uploads, auth (sessions, JWT, OAuth, password hashing), permissions, CORS, SQL or shell built from input, fetching user-supplied URLs, deserialization, service-to-service calls, LLM tool use on untrusted text — when handling secrets, API keys, .env files, or personal data in logs; on a CVE or vulnerability alert; when writing a threat model, Dockerfile, or Terraform; or when choosing secret, SCA, SAST, or container scanners.
- **testing-practices** — Use when writing, adding, or reviewing tests; fixing a bug (it needs a regression test); mocking or stubbing; chasing coverage; when integration tests need a database or service (docker-compose, testcontainers); choosing between unit, integration, snapshot/golden, property, fuzz, mutation, e2e/UI, or formal methods; when a test is flaky or the suite or CI is slow; or when deciding what runs in pre-commit, PR CI, or nightly.
- **writing-clean-code** — Use when writing new code — adding a function, endpoint, module, or feature — or refactoring or restructuring code, splitting a file or module that has grown too large, deciding whether to extract a helper or inline it, naming things, removing dead or unused code, drawing module or package boundaries, handling errors, writing comments, applying DDD or hexagonal (ports and adapters) architecture, or checking a language's idiomatic style.

<!-- END GENERATED: skill index -->

Devkit skills are domain guidance, not workflows. When a process skill
(planning, brainstorming, TDD, debugging) also applies, follow it as the
workflow and load the matching devkit skills for the decisions inside it.

## How to invoke a skill

Skills speak in _actions_ ("read a file", "run a shell command"), not in any one
harness's tool names. Use your harness's native skill mechanism to load a skill,
and translate actions to your harness's tools using the matching reference in
`references/`:

- Claude Code → `references/claude-tools.md`
- Codex → `references/codex-tools.md`
- Cursor → `references/cursor-tools.md`
- Gemini → `references/gemini-tools.md`
- Kimi → `references/kimi-tools.md`
- pi → `references/pi-tools.md`
- opencode → `references/opencode-tools.md`
