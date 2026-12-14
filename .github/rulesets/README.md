# rulesets

Repository rulesets kept as code. GitHub does not read this folder; apply a file with the GitHub CLI.

- `main-protection.json`: protects the default branch (PR only, squash only, required checks,
  no force push, no deletion, empty bypass list). See [ADR-0003](../../docs/adr/0003-repo-governance.md).

```bash
R=ShuvashishDas/adventureworks-platform
# create (first time)
gh api -X POST repos/$R/rulesets --input .github/rulesets/main-protection.json
# update after editing the file (get the id from: gh api repos/$R/rulesets)
gh api -X PUT repos/$R/rulesets/<id> --input .github/rulesets/main-protection.json
```

Required checks today: `pr-title` and `secret-scan` (both in `pr-checks.yml`).

When a new CI job must gate merges (D4 `api.yml`, D5 `web.yml`), add its job name to
`required_status_checks` with `"integration_id": 15368` (GitHub Actions) and apply the update.
