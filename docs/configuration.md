# Configuration and secrets

Every setting the stack needs, where each one comes from, and how secrets stay out of the repo.
Decisions behind it: [ADR-0004](adr/0004-config-and-secrets.md). Ticket: F1 (AWP-10).

Rule for later tickets: a PR that adds a setting also adds it to the table below and to
[`.env.example`](../.env.example).

## Settings

| Setting | `.env` name (compose) | .NET key / container env var | Secret | Required | Local (`dotnet run` / `npm run dev`) | Compose | CI | Ticket |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SQL Server admin password | `MSSQL_SA_PASSWORD` | not read by the API | yes | yes | `.env` (for the DB container) | `.env` | generated per run | A2 |
| Postgres admin user / password | `POSTGRES_USER`, `POSTGRES_PASSWORD` | not read by the API | password | password | `.env` | `.env` | generated per run | A3 |
| App DB login | `APP_DB_USER`, `APP_DB_PASSWORD` | part of the connection strings | password | yes | `.env` | `.env` | generated per run | A2, A3 |
| Active provider | `DB_PROVIDER` | `Database:Provider` / `Database__Provider` | no | yes | `appsettings.Development.json` | mapped from `DB_PROVIDER` | workflow env | B2 |
| SQL Server connection | built by compose | `ConnectionStrings:SqlServer` / `ConnectionStrings__SqlServer` | yes | when provider is `SqlServer` | user-secrets | built from the app login | workflow env | B2 |
| Postgres connection | built by compose | `ConnectionStrings:PostgreSql` / `ConnectionStrings__PostgreSql` | yes | when provider is `PostgreSql` | user-secrets | built from the app login | workflow env | B2 |
| CORS origins | `API_CORS_ORIGINS` | `Cors:AllowedOrigins` (array) / `Cors__AllowedOrigins__0`, `__1` ... | no | yes | `appsettings.Development.json` (`http://localhost:5173`) | mapped from `.env` | workflow env | B1 |
| ASP.NET environment | not in `.env` | `ASPNETCORE_ENVIRONMENT` | no | no (defaults to `Production`) | `launchSettings.json` sets `Development` | compose sets `Production` | workflow env | B1 |
| API base URL for Vue | `VITE_API_BASE_URL` | not .NET; baked into the bundle at build time | never | yes (default `/api`) | `web-vue/.env.development` or the default | build arg or runtime `config.js` (D2) | workflow env | C1, D2 |
| Host ports | `MSSQL_PORT`, `POSTGRES_PORT`, `API_PORT`, `WEB_PORT` | not read by the apps | no | no (1433, 5432, 5000, 8080) | n/a | `.env` | defaults | D3 |

Provider values are `SqlServer` and `PostgreSql`, read case-insensitively.

## Where values come from

The API reads configuration in this order; a later source wins:

1. `appsettings.json`: safe defaults for every environment.
2. `appsettings.{Environment}.json`: `Development` holds local CORS origins and verbose logging;
   `Production` holds tighter logging. No connection strings in any appsettings file, because a
   SQL Server connection string always carries a password.
3. .NET user-secrets: only when `ASPNETCORE_ENVIRONMENT=Development`.
4. Environment variables: `Section__Key` maps to `Section:Key`. Compose and CI use these.
5. Command-line arguments.

So a compose or CI environment variable always beats a JSON file.

## Local secrets

**For compose** (databases now, the whole stack later):

```bash
cp .env.example .env
# fill in each empty password with:
openssl rand -base64 32 | tr -d '/+='
```

That gives upper case, lower case and digits (SQL Server needs 3 of 4 character classes) and
avoids `;`, `'`, `"` and `$`, which break connection strings and compose interpolation.

**For `dotnet run`** (from B1 onward; values match your `.env`, ports are the host ports):

```bash
cd api/src/AdventureWorks.Api
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:SqlServer" "Server=localhost,1433;Database=AdventureWorks2022;User Id=awp_app;Password=<APP_DB_PASSWORD>;TrustServerCertificate=True"
dotnet user-secrets set "ConnectionStrings:PostgreSql" "Host=localhost;Port=5432;Database=adventureworks;Username=awp_app;Password=<APP_DB_PASSWORD>"
dotnet user-secrets list
```

User-secrets live in your user profile, outside the repo. They are ignored unless the environment
is `Development`; `launchSettings.json` sets that for `dotnet run`.

**Vue:** `VITE_` variables end up in the public JavaScript bundle. The browser never needs a secret,
so none goes there.

## CI

No database passwords are stored as repository secrets. Each workflow run generates throwaway
passwords for its own database containers and masks them:

```bash
pw=$(openssl rand -base64 32 | tr -d '/+=')
echo "::add-mask::$pw"
echo "APP_DB_PASSWORD=$pw" >> "$GITHUB_ENV"
```

GitHub Secrets are kept for real external credentials, and none exist yet (image pushes use
`GITHUB_TOKEN`). Secrets are not passed to workflows from forks anyway.

## Fail fast on missing settings

**Compose:** every required value uses `${VAR:?message}`, so `docker compose up` stops with that
message. Database ports bind to `127.0.0.1` only.

```yaml
  api:
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      Database__Provider: ${DB_PROVIDER:?set DB_PROVIDER to SqlServer or PostgreSql in .env}
      ConnectionStrings__SqlServer: >-
        Server=mssql;Database=AdventureWorks2022;User Id=${APP_DB_USER:-awp_app};
        Password=${APP_DB_PASSWORD:?set APP_DB_PASSWORD in .env};TrustServerCertificate=True
      ConnectionStrings__PostgreSql: >-
        Host=postgres;Database=adventureworks;Username=${APP_DB_USER:-awp_app};
        Password=${APP_DB_PASSWORD:?set APP_DB_PASSWORD in .env}
```

**API** (pattern for B1 and B2): bind each section to an options class, validate it, and validate
on start so the host stops before it listens and prints every failed rule.

```csharp
public enum DatabaseProvider { SqlServer, PostgreSql }

public sealed class DatabaseOptions
{
    public const string Section = "Database";

    [Required(ErrorMessage = "Database:Provider is missing. Use SqlServer or PostgreSql.")]
    public DatabaseProvider? Provider { get; init; }
}

public sealed class ConnectionStringPresentValidator(IConfiguration config)
    : IValidateOptions<DatabaseOptions>
{
    public ValidateOptionsResult Validate(string? name, DatabaseOptions options)
    {
        if (options.Provider is not { } provider) return ValidateOptionsResult.Skip;
        return string.IsNullOrWhiteSpace(config.GetConnectionString(provider.ToString()))
            ? ValidateOptionsResult.Fail(
                $"ConnectionStrings:{provider} is missing. Set it with dotnet user-secrets (local) " +
                $"or ConnectionStrings__{provider} (containers).")
            : ValidateOptionsResult.Success;
    }
}

// Program.cs
builder.Services.AddOptions<DatabaseOptions>()
    .Bind(builder.Configuration.GetSection(DatabaseOptions.Section))
    .ValidateDataAnnotations()
    .ValidateOnStart();
builder.Services.AddSingleton<IValidateOptions<DatabaseOptions>, ConnectionStringPresentValidator>();
```

An unknown provider value such as `Postgres` fails at binding with an error naming the key.
B1 uses the same pattern for `Cors:AllowedOrigins`.

**Vue** (C1): `src/config.ts` reads `import.meta.env.VITE_API_BASE_URL`, defaults to `/api` (served
through the Vite dev proxy), and throws at startup if the value is empty.

## Keeping secrets out of the repo

- `.gitignore` ignores `.env` and `.env.*` but keeps `.env.example`.
- GitHub secret scanning with push protection is on (AWP-9).
- The `secret-scan` job in `.github/workflows/pr-checks.yml` runs gitleaks over every PR's commits
  and is a required check. Run it locally over the whole history with:

  ```bash
  docker run --rm -v "$PWD:/repo" -w /repo ghcr.io/gitleaks/gitleaks:v8.30.1 git --redact --verbose .
  ```

- A false positive gets a commented allowlist entry in `.gitleaks.toml`; the job is never disabled.
- Options objects are never logged, and EF Core sensitive data logging is on only in Development.
- If a secret is ever pushed: rotate it first, then clean history. Rotating is what makes it safe.
