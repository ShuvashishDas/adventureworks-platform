# workflows

GitHub Actions workflows, one per app:

- `pr-checks.yml`: on every PR, `pr-title` (Conventional Commit naming an AWP ticket, AWP-9) and
  `secret-scan` (gitleaks over the PR's commits, AWP-10)

- `api.yml`: build and test the API, push its image on `main` (D4, AWP-22)
- `web.yml`: lint, build and test the Vue app, push its image on `main` (D5, AWP-26)

GitHub only runs `.yml`/`.yaml` files here, so this README is ignored by Actions.
