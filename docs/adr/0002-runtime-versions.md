# ADR-0002: Runtime versions

- Status: Accepted
- Date: 2026-12-14
- Ticket: AWP-8

## Context

The original tickets named .NET 8 and Node 20. As of December 2026 both are out of support:
.NET 8 ended on 10 Nov 2026 and Node 20 on 30 Apr 2026.

## Decision

- .NET 10 (LTS, supported to 14 Nov 2028), pinned in `global.json` with `rollForward: latestFeature`.
- Node 24 (LTS, supported to 30 Apr 2028), pinned in `.nvmrc`.

## Consequences

- Dockerfiles use the `10.0` SDK and ASP.NET runtime images and a Node 24 build image.
- CI uses `actions/setup-dotnet` with `global-json-file` and `actions/setup-node` with `node-version-file: .nvmrc`.
- Revisit when .NET 12 LTS (Nov 2027) and Node 26 maintenance (Oct 2027) arrive.

## Sources

- https://github.com/dotnet/core/blob/main/release-notes/releases-index.json
- https://github.com/nodejs/Release/blob/main/schedule.json
