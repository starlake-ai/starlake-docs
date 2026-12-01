---
id: authenticating
title: "Authenticating a client to DuckDB over Flight SQL"
sidebar_label: "Authenticating"
description: "How a Flight SQL client authenticates to the DuckDB gateway: password, bearer token or personal access token, how the tenant is resolved, and the TLS settings to use."
keywords: ["duckdb authentication", "flight sql auth", "bearer token", "password", "tls"]
---

The FlightSQL edge authenticates every connection independently of the admin UI / REST session. This page covers the credential paths a client can use, how the tenant is resolved, and TLS. For the operator side (configuring providers), see [Authentication](/qod/operating/authentication) and [Authentication providers](/qod/operating/auth-providers).

## Credential paths

The edge accepts Basic credentials, a bearer JWT, or a personal access token.

### Basic (username + password)

The client sends a username and password (the `user` / `password` JDBC params, or the ADBC `username` / `password` kwargs). They are validated by the tenant's configured provider, the database bcrypt backend or an OIDC provider's resource-owner-password flow. The `tenant` and `pool` must be supplied as headers / URL params; both are required.

### Bearer JWT

The client presents a validated JWT as the bearer token. The user is taken from the token's `sub` claim. The `tenant` and `pool` headers are always required - the edge does NOT read a tenant claim from the JWT; the URL is authoritative.

### Personal access token

A tenant user's personal access token (`qod_pat_...`, created with `qod auth pat create` or on the console's **Profile > Access tokens** page) connects as that user. A client sends it either way:

- as the bearer: the JDBC `token=<pat>` parameter, or the driver's bearer-token option;
- as the Basic password, with the user name `token` (or the token owner's own user name): ADBC `username="token"`, `password="<pat>"`, dbt-qod's `username: token` and `password: <pat>`, and `qod sql` with the token in `QOD_TOKEN` (see [Running SQL](../cli/sql.md)).

After a token is created, the console's **Access tokens** section shows these setups ready to copy, for Python, DBeaver / JDBC, dbt and the `qod` CLI, with the token and a pool filled in.

The session runs as the token's owner, in the owner's tenant. `pool` is required; `tenant` may be left out, and when sent it must name the owner's tenant. The token's restrictions apply: its databases and pools, its roles, its verb ceiling (a read-only token stays read-only), its branch-only rule and its expiry, at which the session ends. Revoking the token ends the FlightSQL sessions open under it. A token session never runs the [admin SQL dialect](../administration/sql-administration.md) (`CREATE USER`, `GRANT`, `UNDROP TABLE`, ...), so a token, a tenant admin's included, cannot manage users, roles or grants over FlightSQL.

FlightSQL refuses:

- a token restricted on the `tools` axis (`--tool`), or carrying a row cap (`--max-rows`) or a statement timeout (`--stmt-timeout-ms`), which FlightSQL cannot enforce: create a token without them for SQL tools;
- a superuser's or a [platform staff](../operating/platform-staff.md) member's token, and any token sent with `superuser=true`: only a tenant user's token connects.

A credential that starts with `qod_pat_` is always read as a personal access token, as the bearer or as the Basic password: it is never tried as a password or handed to an identity provider, so a user whose password starts with `qod_pat_` must change it to connect. The [native Quack front door](./duckdb.md) accepts no token, so it refuses such a credential.

In every path the owning database (tenant-db) is resolved server-side from `(tenant, pool)`; the client never names it. A disabled tenant or pool causes the handshake to fail as unauthenticated, and a session that is already open on a tenant when it is disabled is refused on its next statement.

## Auth realm: tenant vs. system superuser

Two URL params pick which realm validates your credentials. The realm choice is independent of the routing target - a system superuser still addresses a specific `(tenant, pool)` for the query.

- `tenant=X&pool=Y` (no `superuser` flag) - **tenant realm**. Credentials are checked against tenant `X`'s configured auth provider (`qodstate_tenant.authConfig`); the matching `qodstate_user` row must have `tenant = X`.
- `tenant=X&pool=Y&superuser=true` - **system realm**. Credentials are checked against the manager's global auth providers (`quack-flightsql.auth.*` in `application.conf`); the matching `qodstate_user` row must have `tenant IS NULL`. The tenant/pool params still drive query routing.

There is no fallback between the two: a system credential cannot authenticate a tenant-scoped login and vice versa. Pre-existing JDBC URLs that used the bootstrap admin (`admin@localhost.local`) against tenants must add `?superuser=true` after upgrading.

```
# Tenant user
jdbc:arrow-flight-sql://host:31338/?tenant=tpch&pool=sales

# System superuser targeting the same tenant
jdbc:arrow-flight-sql://host:31338/?tenant=tpch&pool=sales&superuser=true
```

## No authenticator, no boot

There is no trust-the-client mode. A manager with no FlightSQL authenticator (`QOD_AUTH_DB_ENABLED=false` and no Keycloak, Azure, Google, AWS or external JWT provider) refuses to boot, naming what to set; system-scope OIDC (`QOD_MGMT_OIDC_*`) signs in to the admin UI and REST only and does not count. Were a handshake ever to reach an edge with no provider, it is refused, superusers included. The admin UI always shows a login.

## TLS

Edge TLS is on by default. On first boot the manager generates a self-signed certificate under `certs/`, so clients must either skip certificate verification or trust a CA-signed certificate you supply:

- JDBC: `useEncryption=true&disableCertificateVerification=true`.
- ADBC: `DatabaseOptions.TLS_SKIP_VERIFY = "true"`.

To remove the skip-verify flag, install a CA-signed certificate and point the edge at it; see [TLS](/qod/operating/tls). When edge TLS is disabled, connect with `grpc://` (ADBC) or `useEncryption=false` (JDBC) instead.

## Relationship to the REST session

The username/password you use here is the same credential set the admin UI accepts, but the mechanisms are separate: the UI mints a session token for `/api/*` calls, while the edge authenticates each Flight connection with Basic, a JWT or a personal access token. A UI or CLI session token is not a Flight credential.

Personal access tokens (`qod_pat_...`) work on both planes: they authenticate the [MCP server](./mcp.md) for AI agents, a tenant user's token connects to the Flight edge as described [above](#personal-access-token), and on `/api/*` a PAT in the `X-API-Key` header is accepted wherever its owner's session would be - though a token minted with a narrower scope carries only that scope, not the owner's full reach (see [Scoped tokens and delegation](./mcp.md#scoped-tokens-and-delegation)).

The REST endpoints that run SQL on a node for you (catalog preview and data diff, undrop, restore, and the Iceberg preview and diff) run each statement as the credential's principal: a UI or CLI session as its user, a PAT as its owner with the token's own restriction. Every axis of the token is checked before anything runs: its databases (a branch counts as its parent database), its pools, its verb ceiling (a restore or undrop creates a table, so it needs a ceiling that covers DDL) and its branch-only flag (a restore or undrop on a live database answers `403 write_requires_branch`), with `maxRows` capping the previews and diffs; a request outside the others answers `403 token_scope`. Every branch endpoint checks the databases axis the same way, against the branch's parent. They pass the FlightSQL handshake's gate first (tenant and pool kill switches, user registered and enabled, pool access), then the node judges each statement against that user's grants, column masking and row policies exactly as on a query over the edge, and a denied table answers `403 acl_denied`. A superuser known only through OIDC, with no `qodstate_user` row, is refused there, as on FlightSQL. A token that resolves to no live session or PAT is refused with `401 unauthorized` before any statement runs; the branch endpoints apply the same rule. The restore dry run and the branch change counts run as the requester too: a table they may not read answers the dry run with `403 acl_denied`, and has its branch counts flagged `countsUnavailable` rather than reported as 0.
