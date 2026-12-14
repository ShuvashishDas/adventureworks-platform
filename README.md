# AdventureWorks Platform

A learning project: a .NET 10 Web API and a Vue front end over Microsoft's **AdventureWorks** sample
database, running on both **SQL Server** and **PostgreSQL**, packaged with Docker and built by GitHub Actions.

The API switches database provider with a single config value. Work is tracked in Jira project **AWP**
(AdventureWorks Platform); this repo is public and read-only for others.

> Status: skeleton only (ticket AWP-8). Each folder fills in as its ticket is done.

## Repository layout

| Folder | What lives there | First ticket |
| --- | --- | --- |
| [`api/`](api/) | ASP.NET Core Web API (.NET 10), products slice, SQL Server / PostgreSQL switch | B1 (AWP-13) |
| [`web-vue/`](web-vue/) | Vue 3 + Vite + TypeScript app to browse products | C1 (AWP-23) |
| [`e2e/`](e2e/) | Playwright smoke tests for the web app | D1 (AWP-27) |
| [`db/mssql/`](db/mssql/) | AdventureWorks2022 restore scripts for SQL Server | A2 (AWP-11) |
| [`db/postgres/`](db/postgres/) | lorint AdventureWorks-for-Postgres seed scripts | A3 (AWP-12) |
| [`.github/workflows/`](.github/workflows/) | CI/CD workflows, one per app | D4 (AWP-22), D5 (AWP-26) |
| [`docs/adr/`](docs/adr/) | Architecture decision records | AWP-8, F9 (AWP-45) |
| `compose.yaml` | Docker Compose for the whole stack (placeholder for now) | A2, A3, D2, D3 |
| `.env.example` | Every environment variable compose and the apps need, secrets left empty | F1 (AWP-10) |
| [`docs/configuration.md`](docs/configuration.md) | Every setting, where it comes from, and how secrets are handled | F1 (AWP-10) |

An Angular front end (`web-angular/`) comes after v1.

## Prerequisites

| Tool | Version | Check |
| --- | --- | --- |
| [Git](https://git-scm.com/) | any recent | `git --version` |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine + Compose v2) | current | `docker compose version` |
| [.NET SDK](https://dotnet.microsoft.com/download/dotnet/10.0) | 10.0 (LTS), pinned in `global.json` | `dotnet --version` |
| [Node.js](https://nodejs.org/) | 24 (LTS), pinned in `.nvmrc` | `node -v` |

With nvm or fnm, run `nvm use` / `fnm use` in the repo root to pick up `.nvmrc`.
Why these versions: see [ADR-0002](docs/adr/0002-runtime-versions.md).

## Getting started

```bash
git clone https://github.com/ShuvashishDas/adventureworks-platform.git
cd adventureworks-platform
cp .env.example .env    # then fill in the empty passwords (see docs/configuration.md)
```

Running the databases, API and web app arrives with tickets A2, A3, B1 and C1.

## How work is done

- Every change maps to a Jira ticket in project **AWP**.
- Branches: `feature/AWP-<n>-short-name` (for example `feature/AWP-11-mssql-docker`).
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) and name the ticket,
  for example `feat(api): add products endpoint (AWP-16)`.
- `main` is protected: changes land only through pull requests with green checks, squash-merged.
  See [ADR-0003](docs/adr/0003-repo-governance.md).

## Contributing

This is a personal learning project and does not accept pull requests or issues. You are welcome to
read, fork and learn from it. To report a security problem, see [SECURITY.md](SECURITY.md).

## Secrets

Nothing secret is committed. Local values live in `.env` (gitignored) and .NET user-secrets;
CI generates throwaway passwords per run. Every pull request is scanned for secrets with gitleaks.
See [docs/configuration.md](docs/configuration.md) and [ADR-0004](docs/adr/0004-config-and-secrets.md).

## License

[MIT](LICENSE). The AdventureWorks sample databases are Microsoft's and are not stored in this repo.
