# Changelog

## [0.5.0](https://github.com/rahulmutt/devkit/compare/v0.4.0...v0.5.0) (2026-12-17)


### Features

* **skills:** put the two always-on code rules in the primer ([139a1db](https://github.com/rahulmutt/devkit/commit/139a1db9699ca6d37c14ab8101c719c7a3ba3680))


### Documentation

* **reviews:** record the 2026-12-17 second-round eval results ([92a55ac](https://github.com/rahulmutt/devkit/commit/92a55ac4da1c10e902dfac24c614df5ef5e3d954))

## [0.4.0](https://github.com/rahulmutt/devkit/compare/v0.3.1...v0.4.0) (2026-12-17)


### Features

* **skills:** rewrite five skills around what measurably changes behaviour ([7901ab5](https://github.com/rahulmutt/devkit/commit/7901ab595cfa7b45b392b900e9e352a95ee796a1))


### Bug Fixes

* **skills:** refresh stale guidance, sharpen triggers, and trim duplicated sections ([8a8422a](https://github.com/rahulmutt/devkit/commit/8a8422a34c8d7d599fa1a36a933442e568baf92f))


### Documentation

* **reviews:** record the 2026-12-16 trigger and behaviour eval results ([f0540f4](https://github.com/rahulmutt/devkit/commit/f0540f47ea3fd9db35f72e170517200d5b3a3a1e))

## [0.3.1](https://github.com/rahulmutt/devkit/compare/v0.3.0...v0.3.1) (2026-12-16)


### Bug Fixes

* **skills:** correct why the commit override is unsafe with merge commits ([2371595](https://github.com/rahulmutt/devkit/commit/2371595d35bcc169da33941857010bb50cf1b4ee))

## [0.3.0](https://github.com/rahulmutt/devkit/compare/v0.2.0...v0.3.0) (2026-12-16)


### Features

* **skills:** add ci-pipelines skill ([c79ce76](https://github.com/rahulmutt/devkit/commit/c79ce76e7f21d59104e48802951c78b9af2a0278))
* **skills:** add commits-and-releases skill ([7280a3b](https://github.com/rahulmutt/devkit/commit/7280a3bc0a592540458e59cb9ac1532af57f26ec))
* **skills:** trigger-only descriptions, generated skill index, content refinements ([5e0e473](https://github.com/rahulmutt/devkit/commit/5e0e4730b3c603a9cbe2cc1a59bb8c8737f8a46e))


### Bug Fixes

* **lint:** route jsr/npm imports through the deno.json import map ([9071b89](https://github.com/rahulmutt/devkit/commit/9071b89a6c174e49991ca173f6a5696c35fca703))
* **scripts:** reject option-like base refs and config read errors in lint-commits ([977748d](https://github.com/rahulmutt/devkit/commit/977748d1acb2fcd2a71ebc32276f6df6a040fb2e))
* **skills:** address ci-pipelines final review ([e44f0be](https://github.com/rahulmutt/devkit/commit/e44f0be717ccb1d9c0848dd5599f1940e3d6b1a8))


### Refactors

* **skills:** rename claude-code-tools.md to claude-tools.md ([1cd6fb2](https://github.com/rahulmutt/devkit/commit/1cd6fb25ee97231ad9cb7acd41f9273aeabf275b))


### Documentation

* describe bun-based tooling ([c53c32a](https://github.com/rahulmutt/devkit/commit/c53c32ab9e17a5461d2009e6865dd5280e21429b))
* format deno-to-bun spec and plan ([c7bee31](https://github.com/rahulmutt/devkit/commit/c7bee315be89babf1f00c252817c9b7011451c60))
* **handoffs:** add the ci-pipelines implementation handoff ([e6214b7](https://github.com/rahulmutt/devkit/commit/e6214b7bb1d752994f8d11289f506bc9e6392283))
* **plans:** add the ci-pipelines skill implementation plan ([495261d](https://github.com/rahulmutt/devkit/commit/495261dfce853b67efd685924a24d2d7a09d633f))
* **plans:** add the commits-and-releases skill implementation plan ([72efedc](https://github.com/rahulmutt/devkit/commit/72efedcb403109024a952f99680bd363f26c11db))
* **plans:** sort range subjects in test and fix RELEASING snippet ([fe2ef24](https://github.com/rahulmutt/devkit/commit/fe2ef2400ff35c07a708a5809400f57029fc110d))
* **releasing:** merge repeated CI sentences ([cd15da9](https://github.com/rahulmutt/devkit/commit/cd15da97a22a72e9f976a2421be3756f79b4901a))
* **reviews:** note open items in commits-and-releases eval review ([384a030](https://github.com/rahulmutt/devkit/commit/384a030edcbe3ec2584dae22434bc430690a4327))
* **reviews:** record eval re-measures for ci-pipelines and commits-and-releases ([0365571](https://github.com/rahulmutt/devkit/commit/03655718c366c842de8624d227267f4df6136466))
* **reviews:** record eval re-measures for ci-pipelines and commits-and-releases ([2cf3c7f](https://github.com/rahulmutt/devkit/commit/2cf3c7fc2de0537324fd49da8d9d53bb2b3f7759))
* **skills:** merge SKILL.md reference pointers and mention history fixes ([0ddc762](https://github.com/rahulmutt/devkit/commit/0ddc76298c437c8a675908d12242b8e678041650))
* **skills:** scope release-please bump rules to changelog-sections ([3ffc623](https://github.com/rahulmutt/devkit/commit/3ffc6239100d3e58c7c45b0abe8668d4c175b5a0))
* **skills:** stop restating the fragmentation counter-pull in writing-clean-code ([a227c20](https://github.com/rahulmutt/devkit/commit/a227c20e326815175bcb3547b56a0f0ad777de48))
* **specs:** add the ci-pipelines skill design ([84941df](https://github.com/rahulmutt/devkit/commit/84941df41598d2188173cc7d2c1cfb7b201d1278))
* **specs:** add the commits-and-releases skill design ([6c7e619](https://github.com/rahulmutt/devkit/commit/6c7e6196b0a5c644d107f2ea4508b6d4fc96e020))
* **specs:** correct changelog visibility claim in commits-and-releases design ([61b6261](https://github.com/rahulmutt/devkit/commit/61b62613750e51d05582906fed10b2f5fe098f36))
* **specs:** correct commit-override guidance for plain merge commits ([b8033e6](https://github.com/rahulmutt/devkit/commit/b8033e60e920ff9312eb9cfb248bec25b11a2371))
* **specs:** design and plan for moving repo tooling from deno to bun ([a7d45f3](https://github.com/rahulmutt/devkit/commit/a7d45f32248c95c6e6d7d7cd2f43c2a8f0f65a95))
* **specs:** mark shipped specs and the ci-pipelines handoff as implemented ([9dd9173](https://github.com/rahulmutt/devkit/commit/9dd917341dea561d0db0834d9045c86302886c6c))

## [0.2.0](https://github.com/rahulmutt/devkit/compare/v0.1.0...v0.2.0) (2026-06-29)


### Features

* **generate:** support executable bit in generated-file pipeline ([68057fc](https://github.com/rahulmutt/devkit/commit/68057fc5c69e966b535c49ab8185390b3375734b))


### Bug Fixes

* **hooks:** make run-hook.cmd executable so the Unix hook runs ([4a0d8d8](https://github.com/rahulmutt/devkit/commit/4a0d8d85618e818c84e82bc404a1f705358ca26a))


### Documentation

* **hooks:** design for run-hook.cmd executable-bit fix ([3b1343f](https://github.com/rahulmutt/devkit/commit/3b1343f34f409ad0b20a05aeb71796cc3a16f651))
* **plans:** add the hook-executable-bit implementation plan ([8417e89](https://github.com/rahulmutt/devkit/commit/8417e89b40abc15d581a9a96aeb415fa1236c7c5))
