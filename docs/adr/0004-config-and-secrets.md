# ADR-0004: Configuration and secrets

- Status: Accepted
- Date: 2026-12-15
- Ticket: AWP-10

## Context

The stack runs the same API against SQL Server or PostgreSQL, locally with `dotnet run`, in Docker
compose, and in GitHub Actions. The repo is public, so no secret may ever be committed, and a missing
setting should stop the app with a clear message instead of failing later at the first request.
When this was decided the API project did not exist yet (B1, AWP-13).

## Decision

- **Contract first.** F1 defines every setting in [docs/configuration.md](../configuration.md) and
  `.env.example`. B1 and B2 implement the startup checks with the documented pattern; a PR that adds
  a setting updates both files.
- **Key names.** .NET hierarchical keys are canonical (`Database:Provider`,
  `ConnectionStrings:SqlServer`, `ConnectionStrings:PostgreSql`, `Cors:AllowedOrigins`). Containers
  set them as `Section__Key` environment variables. `.env` keeps short compose names (`DB_PROVIDER`)
  that compose maps onto the .NET keys.
- **Provider values** are `SqlServer` and `PostgreSql`.
- **Local secrets.** .NET user-secrets for `dotnet run`; `.env` (gitignored) for compose.
- **appsettings files** hold safe defaults and per-environment logging and CORS only, never a
  connection string.
- **Fail fast.** Options classes with DataAnnotations and `ValidateOnStart()` in the API;
  `${VAR:?message}` in compose; a startup check in Vue's `src/config.ts`.
- **`.env.example` leaves secrets empty**, with a generator command, so no known default password exists.
- **Least privilege.** The API connects with a dedicated app login (`APP_DB_USER`); `sa` and
  `postgres` are used only for restore, seeding and migrations.
- **Secret scanning.** GitHub push protection plus a required `secret-scan` job running gitleaks
  (Docker image pinned by digest) over each PR's commits.
- **CI** stores no database secrets: each run generates and masks throwaway passwords. GitHub
  Secrets are reserved for real external credentials.
- **Production** reads environment variables from the container runtime (compose `.env` today).

## Consequences

- AWP-10 closes without app code; B1 (CORS) and B2 (provider, connection strings) carry the
  fail-fast acceptance criteria.
- A2 and A3 create the app login in their init scripts and bind database ports to `127.0.0.1`.
- Passwords are letters and digits only, so they never break connection strings or compose
  interpolation.
- `secret-scan` is listed in the `main-protection` ruleset's required checks.
- Revisit secret storage (Docker secrets files via the KeyPerFile provider, or a vault) when a real
  deployment ticket exists.
