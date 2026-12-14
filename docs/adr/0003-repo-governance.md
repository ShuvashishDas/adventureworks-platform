# ADR-0003: Repository governance

- Status: Accepted
- Date: 2026-12-14
- Ticket: AWP-9

## Context

The repo is public so anyone can read it, but it has one owner and no collaborators. Others should be
able to view and fork it, never change it. Tickets live in Jira project AWP, not in GitHub Issues.

## Decision

- `main` is protected by the repository ruleset `main-protection` (kept as code in
  `.github/rulesets/`): changes only through a pull request, 0 required approvals (GitHub never lets
  the author approve their own PR), required status check `pr-title` with the branch up to date,
  squash merge only, linear history, no force push, no deletion, empty bypass list.
- Squash commits take the PR title, which must be a Conventional Commit ending in `(AWP-n)`.
  Head branches are deleted after merge.
- Pull requests are restricted to collaborators. Issues, Wiki and Projects are off.
- GitHub Actions: approval is required for fork workflows from all external contributors, the
  default `GITHUB_TOKEN` is read-only, and Actions may not create or approve pull requests.
  Workflows never use `pull_request_target`, and third-party actions are pinned to a commit SHA.
- Secret scanning with push protection is on, and private vulnerability reporting is the one channel
  for outside reports (see `SECURITY.md`).
- `CODEOWNERS` names the owner, but code owner review is not required.
- The code is licensed under MIT.

## Consequences

- Every ticket uses a `feature/AWP-<n>-...` branch and a PR, including the owner's own work.
- New CI jobs (D4 `api.yml`, D5 `web.yml`) must be added to the ruleset's required checks.
- Emergency escape: set the ruleset's enforcement to Disabled, make the change, set it back to Active.
  Keep required job names stable, or merges block until the ruleset is updated.
- MIT can be replaced by another licence for later versions, but copies already published under MIT
  stay MIT.

## Sources

- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- https://github.blog/changelog/2026-02-13-new-repository-settings-for-configuring-pull-request-access/
- https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks
