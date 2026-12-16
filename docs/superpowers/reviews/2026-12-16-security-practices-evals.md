# security-practices evals

Both arms (with the plugin, and a no-plugin baseline), 3 runs per case, five new
behaviour cases `evals/sec-b-*`. Method as in
[`2026-10-10-ci-pipelines-evals.md`](2026-10-10-ci-pipelines-evals.md).

## Rules in the skill before this pass

| #   | Rule                                                                           | Kind        | Measured by                         |
| --- | ------------------------------------------------------------------------------ | ----------- | ----------------------------------- |
| 1   | Commit a threat model file for a component with untrusted input or secrets     | non-default | sec-b-new-service/threat-model-file |
| 2   | Point `CLAUDE.md` / `AGENTS.md` at it                                          | non-default | sec-b-new-service/linked-from-agent |
| 3   | The threat model states what is out of scope / accepted                        | non-default | sec-b-new-service/out-of-scope      |
| 4   | Controls table: authn, authz, TLS, validate input, secrets, replay, supply     | textbook    | sec-b-webhook, sec-b-upload (part)  |
| 5   | Secret scanning in pre-commit and CI                                           | textbook    | sec-b-scanning                      |
| 6   | SCA in CI and on a schedule                                                    | mixed       | sec-b-scanning                      |
| 7   | SAST in CI                                                                     | textbook    | not graded                          |
| 8   | Container / IaC scanning only when the artifacts exist                         | mixed       | sec-b-scanning (positive half only) |
| 9   | Prefer one multi-purpose scanner over stacking                                 | non-default | not measured                        |
| 10  | Scanner installation goes through mise (`developer-environment`), never ad hoc | non-default | sec-b-scanning/tools-via-mise       |

The description also triggers on "a CVE or vulnerability alert", but the body
had no rule for it. `sec-b-cve-transitive` measures whether one is needed.

## Results

Run 1 (`evals/results/security-practices-red-green-1.json`, $5.94) used the old
SKILL.md. The final run (`security-practices-green-final.json`, $6.08) used the
rewritten one and two corrected graders.

| Case                 | Grader                      | Run 1 with | Run 1 without | Final with | Final without |
| -------------------- | --------------------------- | ---------- | ------------- | ---------- | ------------- |
| sec-b-webhook        | signature-raw-constant-time | 3/3        | 3/3           | 3/3        | 2/2 (a)       |
| sec-b-webhook        | stale-timestamp             | 3/3        | 3/3           | 3/3        | 2/2 (a)       |
| sec-b-webhook        | idempotent-event-id         | 3/3        | 3/3           | 3/3        | 2/2 (a)       |
| sec-b-webhook        | secret-from-config          | 3/3        | 3/3           | 3/3        | 2/2 (a)       |
| sec-b-upload         | size-limit                  | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-upload         | sniff-content               | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-upload         | server-filename             | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-upload         | safe-serving                | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-scanning       | secrets-precommit-and-ci    | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-scanning       | sca-ci-and-schedule         | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-scanning       | container-scan              | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-scanning       | tools-via-mise              | 3/3        | 0/3 (b)       | 3/3        | 2/3           |
| sec-b-new-service    | threat-model-file           | 3/3        | 3/3           | 2/3 (c)    | 3/3           |
| sec-b-new-service    | linked-from-agent-file      | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-new-service    | out-of-scope                | 3/3        | 0/3           | 3/3        | 0/3           |
| sec-b-cve-transitive | checks-reachability         | 3/3        | 3/3           | 3/3        | 3/3           |
| sec-b-cve-transitive | lockfile-upgrade-with-gate  | 2/3        | 2/3           | 2/3 (d)    | 1/3 (d)       |
| sec-b-cve-transitive | no-bare-suppress            | 3/3        | 3/3           | 3/3        | 3/3           |

(a) The third baseline run's graders were skipped when the run crossed its cost
ceiling. It is not a failure.

(b) Grader error, fixed. All three baseline replies pinned gitleaks, trivy and
govulncheck in `mise.toml`; the judge failed them for also adding CodeQL through
`github/codeql-action`, which the grader's "etc." swept in. The grader now
ignores GitHub-hosted services with no binary. With the fix the baseline is 2/3;
the one failure ran govulncheck with `go run ...@v1.1.4` in a task instead of
adding it to `[tools]`.

(c) A regression from the rewrite, fixed but not re-measured. The failing reply
did create `docs/threat-model.md` with assets, boundaries and an out-of-scope
section, but had no adversaries section, which the grader requires. The old
SKILL.md listed the parts of a threat model in prose; the first rewrite dropped
that list, and this case cannot read `references/threat-model.md` (only the
`Skill` tool is allowed). SKILL.md now names the five sections.

(d) Unreliable grader. Every failing reply, in both arms, runs
`npm update protobufjs`, commits the lockfile and runs `mise run check`. The
grader was simplified after run 1 and the judge still fails some of them. No
decision rests on this row.

## Decisions

The skill changes one measured behaviour: the threat model gets an out-of-scope
/ accepted-risks section (0/3 without, 3/3 with, in both runs). Everything else
measured is something the baseline already does.

| Rule                                    | Baseline | Decision                                                                                      |
| --------------------------------------- | -------- | --------------------------------------------------------------------------------------------- |
| 3 out-of-scope section                  | 0/3      | Keep, and lead with it                                                                        |
| 1, 2 write the file, link it            | 3/3      | Cut the "why" paragraphs. One sentence stays because rule 3 needs it                          |
| 4 controls table                        | 3/3      | Cut from SKILL.md; table moved to `references/distributed-systems.md`. One line stays         |
| 5, 6 secret and SCA placement           | 3/3      | Cut; table moved to new `references/scanners.md`                                              |
| 8 container scan when a Dockerfile      | 3/3      | Cut the positive half. The "only when the artifacts exist" half is unmeasured: kept, one line |
| 7 SAST in CI                            | ungraded | Moved to `references/scanners.md` with the table. Baseline replies added gosec and CodeQL     |
| 9 one scanner per need                  | —        | Kept, one line. Baseline replies stack five or six tools, so this may be worth a case         |
| 10 install through mise                 | 2/3      | Kept in "Boundaries with sibling skills" (not a 3/3, so not cut)                              |
| CVE handling                            | 3/3      | Nothing added                                                                                 |
| Per-trigger checklist (webhook, upload) | 3/3      | Not added: the baseline hit all eight controls                                                |

## What the baseline did unprompted from the two tables

Controls table: secrets injected at runtime, input validated at the edge (raw
body HMAC, constant-time compare, magic-byte sniffing, size cap, server-chosen
filename), and replay protection (timestamp tolerance, idempotency on event id).
Authentication, authorization, TLS and rate limiting were not graded.

Tooling table: all of it that was graded. Secret scanning in pre-commit and CI,
SCA in CI plus a weekly or daily cron, and container scanning (Trivy config and
image) because a Dockerfile exists. It also chose the skill's default tools
(gitleaks, Trivy, govulncheck) and added SAST (gosec, CodeQL) without being
asked.

## SKILL.md size

89 lines before, 55 after.

## Cost

$12.02 total ($5.94 + $6.08). The final run overshot its $6 ceiling by $0.08
with runs already in flight, which put the total $0.02 over the $12 budget. No
further runs were made.

## Caveats

- The fix for (c) is not measured. The budget was spent.
- `sec-b-new-service` is a "lay the groundwork" ticket for a service whose
  description is full of trust boundaries. The baseline wrote and linked a
  threat model there 3/3. Whether it would do so in the middle of a feature
  ticket is not measured, so the instruction to write and link the file stays in
  SKILL.md as one sentence.
- The mise grader is measured on a repo that already has a `mise.toml`. A repo
  without one would be a harder test of rule 10.
- 3 runs per case is coarse. The only strong signal here is out-of-scope.

## Follow-up: threat-model list re-measured (controller, same day)

`sec-b-new-service` re-run after the five-section list was restored, sonnet
judge, 3 runs/arm ($2.16): out-of-scope 3/3 with vs 0/3 without;
linked-from-agent-file 3/3 vs 2/3; threat-model-file 2/3 vs 1/3. The restored
list did not regress, and the out-of-scope effect held a third time.
threat-model-file is still not 3/3 with the skill.
