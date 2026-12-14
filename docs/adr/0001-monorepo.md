# ADR-0001: One monorepo for all apps

- Status: Accepted
- Date: 2026-12-14
- Ticket: AWP-8

## Context

The project has a .NET API, a Vue app (an Angular app later), Playwright tests, two database setups,
Docker compose and CI. It is built by one developer as a learning project.

## Decision

Keep everything in one public GitHub repository, `adventureworks-platform`, with one top-level folder per app
or concern (`api/`, `web-vue/`, `e2e/`, `db/`, `.github/workflows/`). Each app gets its own CI workflow with a
path filter so a change to one app only builds that app.

## Consequences

- One place to clone, one compose file to run the whole stack, atomic changes across API and UI.
- CI must use path filters to stay fast.
- Branch protection and settings apply to all apps at once (F5).
