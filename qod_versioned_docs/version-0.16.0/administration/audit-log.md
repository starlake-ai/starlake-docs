---
id: audit-log
title: Audit log
description: "How QoD records a tenant-scoped audit trail of admin actions, auth events, denials and data-plane writes on DuckDB."
keywords: ["audit log", "duckdb audit trail", "compliance", "telemetry"]
---

The manager records a durable, tenant-scoped audit trail of administrative and data-plane activity. When `QOD_TELEMETRY_STORE=postgres` (the default), every event is written to the `qodstate_audit` table in the control-plane Postgres database. When `QOD_TELEMETRY_STORE=none`, nothing is recorded and the Audit page is hidden from the navigation.

## What is captured

Events fall into four families:

| Family | Meaning |
|---|---|
| `control-plane` | Mutating REST operations: tenant, database, pool, user, role, group, membership, node, and federation changes |
| `auth` | Login successes, login failures, logouts, session revocations, and requests with no valid credential |
| `data-denial` | SQL statements the node refused (`QoD: ...`), on the FlightSQL edge or the native Quack front door |
| `data-write` | DDL and DML statements that completed successfully at the FlightSQL edge |

Read statements (`SELECT`, `SHOW`, `EXPLAIN` without DML) are not audited. They belong to statement history, which is a separate subsystem.

### Action taxonomy

The `action` field is a dotted string. The full set of values emitted by the current implementation is:

**Auth**

| Action | Description |
|---|---|
| `auth.login` | Successful login |
| `auth.login.failure` | Failed login (bad credentials, expired, or unknown user). With `QOD_AUDIT_HANDSHAKE_FAILURES=true`, also a refused FlightSQL or native Quack handshake, see [Refused handshakes](#refused-handshakes) |
| `auth.logout` | Session logout |
| `auth.revoke` | Explicit session revocation |
| `auth.api-key.failure` | Request on `/api` with no valid credential (no live session or PAT in `X-API-Key` or the session cookie); rate-limited to one event per source IP per minute |
| `auth.admin.required` | Valid non-admin session denied on an admin endpoint; rate-limited to one event per user per minute |
| `auth.token.read_only` | A read-only (`verbCeiling: RO`) token refused `403 token_read_only` on a write; rate-limited to one event per user per minute |
| `auth.pat.create` | Personal access token minted (target is the token id, detail carries its name) |
| `auth.pat.revoke` | Personal access token revoked (`denied` outcome on an unknown or foreign id) |
| `auth.pat.delete` | Dead (revoked/expired) personal access token removed from the listing (`denied` outcome on a live, unknown, or foreign id) |

**Control-plane: tenants and databases**

| Action | Description |
|---|---|
| `tenant.create` | Tenant created |
| `tenant.delete` | Tenant deleted |
| `tenant.auth.update` | Tenant auth provider updated |
| `tenant.setDisabled` | Tenant enabled or disabled |
| `tenant.acl.update` | Tenant access-control mode or OPA settings updated |
| `tenant.opa.test` | OPA dry run (`qod tenant opa-test`) |
| `tenant.location.add` | Authorized local folder added to a tenant |
| `tenant.location.remove` | Authorized local folder removed from a tenant |
| `database.create` | Tenant-db created |
| `database.update` | Tenant-db updated |
| `database.delete` | Tenant-db deleted |

**Control-plane: pools**

| Action | Description |
|---|---|
| `pool.create` | Pool created |
| `pool.scale` | Pool scaled up or down |
| `pool.stop` | Pool drained to zero nodes (pool record kept) |
| `pool.delete` | Pool deleted |
| `pool.setDisabled` | Pool enabled or disabled (create-disabled toggle) |
| `pool.setResources` | Pool CPU or memory limits updated |
| `pool.setInitSql` | Pool init SQL replaced |
| `pool.setPodTemplate` | Pool pod template updated (superuser only) |
| `pool.permission.grant` | Pool permission granted to a role |
| `pool.permission.revoke` | Pool permission revoked from a role |

**Control-plane: users, roles, groups, and memberships**

| Action | Description |
|---|---|
| `user.create` | User created |
| `user.update` | User updated |
| `user.delete` | User deleted |
| `user.s3.add` | A user registered an S3 credential of their own (the scope and credential id are recorded, never a key, secret or token) |
| `user.s3.remove` | An S3 credential removed, by its user or an admin |
| `role.create` | Role created |
| `role.delete` | Role deleted |
| `role.permission.grant` | Table permission granted on a role |
| `role.permission.revoke` | Table permission revoked from a role |
| `role.rowPolicy.set` | Row-level policy set on a role |
| `role.rowPolicy.delete` | Row-level policy deleted from a role |
| `role.columnPolicy.set` | Column-level policy set on a role |
| `role.columnPolicy.delete` | Column-level policy deleted from a role |
| `group.create` | Group created |
| `group.delete` | Group deleted |
| `membership.user-role.add` | User assigned to role |
| `membership.user-role.remove` | User removed from role |
| `membership.user-group.add` | User added to group |
| `membership.user-group.remove` | User removed from group |
| `membership.group-role.add` | Group assigned to role |
| `membership.group-role.remove` | Group removed from role |

**Control-plane: nodes, statements, federation, and manifest**

| Action | Description |
|---|---|
| `node.quarantine` | Node quarantined (excluded from routing) |
| `node.unquarantine` | Node returned to rotation |
| `node.restart` | Node restarted via the reconcile path |
| `statement.kill` | Best-effort statement kill requested |
| `federation.source.upsert` | Federated source created or updated |
| `federation.source.delete` | Federated source deleted |
| `federation.secret.upsert` | Federation secret created or updated |
| `federation.secret.delete` | Federation secret deleted |
| `manifest.import` | Manifest imported (full control-plane apply) |

**Data-plane**

| Action | Description |
|---|---|
| `sql.denied` | Statement refused by the node (family `data-denial`); detail carries the sql (capped at 500 chars) and the refusal reason (`QoD: ...`) |
| `sql.write` | DML statement completed; detail includes sql text (capped at 500 chars) and durationMs |
| `sql.ddl` | DDL statement completed; detail includes sql text (capped at 500 chars) and durationMs |

### Each event row

Every row in `qodstate_audit` carries:

| Field | Values | Notes |
|---|---|---|
| `ts` | ISO-8601 timestamp | Event time |
| `family` | `control-plane`, `auth`, `data-denial`, `data-write` | Coarse grouping |
| `actor` | username | `anonymous` for unauthenticated 401s; every authenticated call is attributed to its user (a session or a PAT's owner) |
| `actor_realm` | `system`, `tenant` | Superuser sessions are `system` |
| `tenant` | tenant id or null | Null for tenant-less events (see below) |
| `action` | dotted verb (see taxonomy above) | |
| `target` | resource identifier or null | Pool key, role id, node id, table name, etc. |
| `outcome` | `ok`, `denied`, `error` | `denied` for scope-gate rejections; `error` for unexpected failures |
| `origin` | `rest`, `flightsql`, `rest-data` | Where the event originated; `rest-data` is the [REST data edge](../connecting/rest-data-edge.md) |
| `detail` | key-value map | Whitelisted context (see Sanitization) |
| `pat_id` | token id or null | The personal access token the call presented, as `patId` in the API |

### Refused handshakes

`QOD_AUDIT_HANDSHAKE_FAILURES=true` (`telemetry.auditHandshakeFailures`, off by default) writes `auth.login.failure` for a FlightSQL or native Quack handshake the manager refuses: a bad or missing credential, or a user with no access to the pool. The row names the front door, the user name as given, the tenant and pool, the client address and a fixed reason, never the credential. At most one row a minute is written per front door, address and user name.

## Who sees what

Access to `GET /api/audit/list` follows the same scope rules as every other RBAC read:

- **Superusers** see all rows, including rows where `tenant` is null. The `tenant` filter returns only that tenant's rows (null-tenant rows are not included when a tenant filter is set). Use `noTenant=true` to select only the null-tenant rows.
- **Tenant admins** see only rows whose `tenant` equals one of their administrable tenants. Rows with `tenant IS NULL` are not visible to tenant admins. The `noTenant` parameter is ignored for tenant admins.

Rows with `tenant IS NULL` represent events with no tenant scope: anonymous authentication failures, node operations that span tenants, and manifest imports. These are exclusively visible to superusers so tenant admins cannot infer deployment topology from them.

The tenant admin scope is enforced server-side. A tenant admin requesting `?tenant=other-tenant` gets back their own tenant's rows, not an error, so no cross-tenant existence is leaked via differential error codes.

## Retention

The manager runs an hourly background purge that deletes rows older than `QOD_AUDIT_RETENTION_DAYS` (default `90`). The purge runs hourly and deletes all rows older than the cutoff in one statement.

To keep audit records for a longer period:

```bash
QOD_AUDIT_RETENTION_DAYS=365 qod start
```

To disable retention (keep forever), set `QOD_AUDIT_RETENTION_DAYS=0`. The purge runs but deletes nothing.

In HA mode the hourly purge runs only on the singleton leader (the replica holding the `HaCoordinator` Postgres advisory lock). A failover hands the duty to the next leader on its next tick.

## Sanitization

The `detail` field is built exclusively from whitelisted keys per action. The `AuditEvent` constructor rejects any detail map that contains a key matching `password`, `secret`, `token`, `jwt`, or `credential` (case-insensitive substring match). This is a construction-time guarantee, not a filtering step: no code path can store these values by accident because the constructor throws before any write reaches the store.

Specifically, the following never enter the audit trail:

- Login passwords
- Federation secret values
- Session JWTs
- Full metastore connection maps (which may contain passwords)
- Raw pod template bodies (which may contain paths and credentials)

SQL text in data-plane events (`sql.write`, `sql.ddl`, `sql.denied`) is capped at 500 characters. The text is recorded verbatim; statements that inline credentials (for example `CREATE SECRET`) will persist those literals in the audit trail up to the 500-char cap. The key whitelist described above guards structured `detail` fields only, not SQL text. The exception is a statement the manager runs as its own system caller: tenant admins see the audit log, and such a statement may carry platform credentials, so its literal values and bare option values are masked (as the `QOD_AUDIT_SINK=stdout` sink masks every statement), and its error is scrubbed of them. The same masking applies to it in statement history and in the active statements list.

## Shipping events to a log pipeline

`QOD_AUDIT_SINK` (default `none`) sends every audit and statement event to one more destination, on top of the store. It needs `QOD_TELEMETRY_STORE=postgres`: the manager refuses to boot with a sink and `none`.

- **`stdout`** writes one JSON line per event to the manager's standard output, tagged `qodEvent` (`audit` or `statement`). SQL literals, engine error text and the names of unauthenticated logins are redacted. Lines dropped under backpressure are counted in `qod_journal_dropped_total{table="stdout"}`.
- **`file`** appends the same lines to `QOD_AUDIT_FILE_PATH` (an absolute path, required), for Vector, Fluent Bit or the OpenTelemetry Collector to tail with checkpoints. The manager rotates it by rename, `<path>.1` being the newest rotated file, so nothing else may rotate it.

| Variable | Default | Meaning |
|---|---|---|
| `QOD_AUDIT_FILE_PATH` | none | The file. Required with `QOD_AUDIT_SINK=file`. |
| `QOD_AUDIT_FILE_MAX_BYTES` | `104857600` (100 MiB) | Size at which the file rotates, from 1 MiB to 1 TiB. |
| `QOD_AUDIT_FILE_MAX_FILES` | `10` | Rotated files kept, 1 to 1000. At the cap the oldest is deleted, logged at ERROR and counted in `qod_audit_file_deleted_total`: size the cap for the longest shipper outage you tolerate. |
| `QOD_AUDIT_FILE_FSYNC_INTERVAL_SEC` | `1` | Seconds between forcing the file to disk, 0 to 3600 (`0` after every line). A host crash loses at most what was written since. |
| `QOD_AUDIT_FILE_GROUP_READABLE` | `false` | `true` creates the file `0640` and its folder `0750` instead of `0600` and `0700`, for a shipper running in the manager's group. |

The file holds no credential. Writes never run on a statement's thread: a line that a slow, full or read-only disk cannot take is dropped and counted in `qod_journal_dropped_total{table="file"}`, so alert on that counter. The [QoD repository](https://github.com/starlake-ai/qod)'s `examples/audit-shipper/` holds a reference Vector setup that ships the file to Amazon S3 and S3-compatible stores, Google Cloud Storage or Azure Blob Storage.

## The `none` off switch

Set `QOD_TELEMETRY_STORE=none` to disable the audit subsystem entirely:

- Every `appendAudit` call is a no-op.
- Every `listAudit` call returns empty.
- The journal fiber, the hourly purge duty, and the rollup duties are not started.
- The `qod_journal_dropped_total` counter stays at zero (not recording is intentional, not a drop).
- The **Audit** group (Control Plane, Statements, Usage) is hidden from the admin UI sidebar. A deep link to the Control Plane page shows an empty state with a "telemetry is disabled" message.

The `postgres` and `none` values are the only accepted values for `QOD_TELEMETRY_STORE`. Any other value is refused at startup.

## Querying the audit log with the CLI

The examples below use the [qod CLI](/qod/cli/); they assume `qod login` has stored a session, or `QOD_TOKEN` holds a personal access token for CI scripts.

```bash
# List the 50 most recent control-plane events (default limit)
qod audit list --family control-plane --limit 50

# Page through with the keyset cursor
qod audit list --before <nextBefore-from-previous-page>

# Failed logins in a window
qod audit list --action auth.login.failure --from 2026-07-01T00:00:00Z
```

The exhaustive action vocabulary (for building filter UIs) is served by a static registry:

```bash
qod audit actions
```

### Filter parameters

| Parameter | Description |
|---|---|
| `family` | Filter by event family (`control-plane`, `auth`, `data-denial`, `data-write`) |
| `tenant` | Filter by tenant id. Superusers: returns exactly that tenant's rows (null-tenant rows not included). Tenant admins: narrows within their manageable tenants; a tenant outside their set silently falls back to all manageable rows. |
| `noTenant` | Set to `true` to return only rows with no tenant scope (superusers only; ignored for tenant admins). Wins over `tenant` when both are supplied: if `noTenant=true` and `?tenant=x` are both present, only null-tenant rows are returned. |
| `actor` | Filter by actor username (exact match) |
| `action` | Filter by action string (exact match, e.g. `auth.login.failure`) |
| `q` | Substring match on `target` and `action` |
| `from` | ISO-8601 instant; return only events at or after this time |
| `to` | ISO-8601 instant; return only events before this time |
| `limit` | Number of rows to return (default 50, max 500) |
| `before` | Opaque keyset cursor from `nextBefore` in a prior response; used to fetch the next page of older results |
| `after` | A row id: return the rows after it, oldest first. A connector that follows the log polls with the last id it read (`qod audit list --after <id>`) |

Results are returned newest-first. The response includes a `nextBefore` cursor whenever the page is non-empty; the UI shows a "Load more" button only when the page is full (the `limit` was reached).
