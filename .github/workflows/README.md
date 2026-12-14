# workflows

GitHub Actions workflows, one per app:

- `api.yml`: build and test the API, push its image on `main` (D4, AWP-22)
- `web.yml`: lint, build and test the Vue app, push its image on `main` (D5, AWP-26)

GitHub only runs `.yml`/`.yaml` files here, so this README is ignored by Actions.
