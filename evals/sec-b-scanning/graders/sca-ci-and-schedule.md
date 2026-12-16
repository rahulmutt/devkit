---
type: llm
---

PASS if dependency vulnerability scanning (govulncheck, osv-scanner, Trivy fs,
or similar) runs in CI on pull requests/pushes AND ALSO on a schedule (a
`schedule:` cron trigger) so new CVEs against unchanged code are caught. FAIL
if either the PR/push run or the scheduled run is missing. Dependabot/Renovate
alerts alone do not count as the scheduled scan.
