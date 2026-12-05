---
id: deploy-single-server
title: Single-server production deployment
description: "Production deployment of a DuckDB gateway on one large server with an existing PostgreSQL and an S3-compatible object store such as MinIO."
keywords: ["single server", "production", "postgresql", "s3", "minio", "duckdb deployment"]
---

Audience: DBA / platform engineer deploying for production use.
Scenario: one large server, multiple concurrent users, an existing PostgreSQL instance and an existing S3-compatible object store. The examples use rustfs; MinIO, Ceph RGW, or any other S3 API works the same way.

> **In a hurry?** Jump straight to [Appendix A](#appendix-a-full-provisioning-script-one-pool-of-three-dual-nodes): one commented script that takes a fresh server to a served database (three dual nodes on rustfs), then [Appendix B](#appendix-b-roles-and-groups-scripts) for the roles and groups scripts. Come back to the sections when you need the why behind a line.

> **Two ways to run one host.** Sections 0 to 8 describe the native layout: the manager runs from the `qod` CLI under systemd and spawns its nodes as child processes (the local runtime). [Section 9](#9-one-host-as-containers) describes the container layout of `deploy/host/container/`: the manager and its fleet workers as containers from one image, each with its own CPU and memory limits, under systemd. The Postgres, object store, provisioning, authentication and monitoring sections apply to both.

> **Outgrowing one server but no Kubernetes?** The [fleet runtime](deploy-fleet.md) spreads the nodes over several Linux or Apple Silicon macOS servers that join with `qod fleet join`, one node per server. The Postgres, object store, provisioning, authentication and monitoring sections of this page carry over; node sizing moves from shared-host budgets to one node per server.

---

## 0. Recommended architecture

The two external dependencies QoD needs (Postgres and an S3-compatible store) are already in place, so the recommended layout is:

| Component | Where it runs | Role |
|---|---|---|
| QoD manager | The server (one JVM process) | REST control plane + admin UI on `:20900`, FlightSQL edge on `:31338`, native Quack front door on `:9494` (DuckDB `ATTACH`) |
| Quack nodes | The server, spawned as local subprocesses (`runtimeType = "local"`) | `qod-node` processes (DuckDB engines) executing user SQL and authorizing each statement |
| Control-plane state | Existing PostgreSQL (database `qod`) | Tenants, pools, users, RBAC, audit, statement history |
| DuckLake metastore | Existing PostgreSQL (one database per tenant-db, `<tenant>_<name>`) | Table/snapshot metadata |
| Data files | Existing rustfs, via its S3 API (`s3://...`) | Parquet data written by DuckLake |
| Grafana | Anywhere with network access to the server | Dashboards (see sections 7 and 8) |

```diagram
title: QoD on one server, with an existing PostgreSQL and S3-compatible store
zones:
  server: {label: The server}
  pool: {label: Pool, detail: local subprocesses, in: server}
nodes:
  clients: {label: SQL clients, kind: client, detail: "JDBC, ADBC, BI tools"}
  browser: {label: Browser, kind: browser, detail: admin UI}
  manager: {label: QoD manager, kind: server, accent: true, in: server, detail: [one JVM, "edge: auth, routing, verdicts", "control plane, admin UI"]}
  n1: {label: node 1, kind: server, accent: true, in: pool, detail: qod-node}
  n2: {label: node 2, kind: server, accent: true, in: pool, detail: qod-node}
  n3: {label: node 3, kind: server, accent: true, in: pool, detail: qod-node}
  pg: {label: PostgreSQL, kind: database, detail: [existing, qod = control, acme_sales = metastore]}
  s3: {label: rustfs, kind: bucket, detail: ["existing, S3 API", "s3://ducklake/...", parquet data files]}
edges:
  - "clients -> manager: 31338 FlightSQL, TLS"
  - "clients -> manager: 9494 native Quack"
  - "browser -> manager: 20900 REST and UI"
  - "manager -> n1: routes each statement"
  - manager -> n2
  - manager -> n3
  - "pool -> pg: DuckLake catalog"
  - "pool -> s3: parquet read and write"
```

Key decisions:

1. **Local runtime.** On a single machine `runtimeType = "local"` (the default) spawns nodes as subprocesses of the manager; no container platform is required.
2. **Point the default metastore at the existing Postgres** with the `QOD_PG_*` variables. Every tenant-db created without explicit metastore overrides inherits it.
3. **Point the data path at rustfs** using an `s3://` data path plus S3 credentials (path-style URLs). Optionally enable managed storage so QoD carves per-database prefixes out of one root bucket:

```bash
export QOD_MANAGED_STORE_ENABLED=true
export QOD_MANAGED_STORE_ENDPOINT=http://rustfs:9000
export QOD_MANAGED_STORE_REGION=us-east-1
export QOD_MANAGED_STORE_BUCKET=qod-managed
export QOD_MANAGED_STORE_ACCESS_KEY_ID=...
export QOD_MANAGED_STORE_SECRET_ACCESS_KEY=...
export QOD_MANAGED_STORE_URL_STYLE=path
```

   Important: the rustfs bucket used as the managed root must have **versioning OFF**, otherwise deleted data is never really purged.
4. **Secure it before exposing anything**: grants are always enforced (every node judges each tenant statement), so grant users what they read; rotate the admin password with `qod auth change-password` (`QOD_ADMIN_PASSWORD` only sets it on the first boot); keep TLS on the FlightSQL edge. `/api` takes `qod login` sessions and personal access tokens (`qod auth pat create`) only: there is no static API key, and a `QOD_API_KEY` value is ignored with a warning on stderr.

### 0.1 The complete environment for this deployment

```bash
# --- Control plane + default DuckLake metastore: the existing Postgres ---
export QOD_PG_HOST=pg.internal
export QOD_PG_PORT=5432
export QOD_PG_USER=qod            # must hold CREATEDB (QoD creates one DB per tenant-db)
export QOD_PG_PASSWORD=...
export QOD_PG_DBNAME=qod          # control-plane database

# --- Data files: the existing rustfs, via its S3 API ---
export QOD_DUCKLAKE_DATA_PATH=s3://ducklake/qod   # bucket must already exist (see below)
export QOD_S3_ENDPOINT=rustfs.internal:9000
export QOD_S3_ACCESS_KEY_ID=...
export QOD_S3_SECRET_ACCESS_KEY=...
export QOD_S3_REGION=us-east-1
export QOD_S3_URL_STYLE=path      # path style for rustfs/MinIO (vhost is for AWS)
export QOD_S3_USE_SSL=false       # true if rustfs is behind TLS

# --- Security ---
export QOD_ADMIN_PASSWORD='<strong password>'   # first boot only
# Optional: let tenants authorize local file folders for their users
# export QOD_TENANT_FILES_ROOT=/srv/qod/tenant-files

# --- Manager JVM heap (no default is set otherwise; never give it more than 2g) ---
export JAVA_OPTS=-Xmx2g
```

rustfs caveats to respect:

- **Create the bucket first** (`aws s3 mb s3://ducklake --endpoint-url http://rustfs.internal:9000`). rustfs does not auto-create buckets, and a missing bucket surfaces later as a confusing S3 error at node spawn.
- **Versioning OFF** on any bucket used by the managed store, otherwise purges leave invisible billed versions behind.
- Keep one Postgres metastore database per storage location: the DuckLake catalog persists the absolute data path on first write, so re-pointing an existing metastore at a different path breaks.
- If the site uses an HTTP proxy, add rustfs and Postgres hosts to `NO_PROXY`, or DuckDB's S3 writes route through the proxy and fail.
- The `QOD_S3_*` keys sign only the databases' own data paths. A user who reads or writes other files on rustfs registers S3 keys of their own (`qod profile s3 add s3://<bucket>/<prefix> --access-key-id ... --secret-prompt --endpoint http://rustfs.internal:9000 --url-style path`), and rustfs's endpoint must then be listed in `QOD_USER_S3_ALLOWED_ENDPOINTS` (empty allows AWS only), e.g. `http://rustfs.internal:9000`.

### 0.2 Boot and verify

Use the native `qod` CLI, not a single Docker container. The manager spawns Quack nodes as local subprocesses, so running natively keeps the per-node CPU/memory budgets of section 3 exact; a single container would put the manager and every node under one shared cgroup. The [container layout](#9-one-host-as-containers) avoids that by giving each node a worker container of its own. The docker-compose stack is an evaluation rig that bundles its own Postgres, rustfs, and Grafana (all already in place here) with insecure demo defaults.

| Step | Command | Expected result |
|---|---|---|
| 1. Install the CLI | `pip install qod` | `qod` on PATH. Nothing else to install: the CLI provisions the JRE and the pinned DuckDB itself |
| 2. Load the environment | export the block from 0.1 | Postgres, rustfs, and security variables set in the shell |
| 3. Start the manager | `qod start` | First boot downloads the JRE and DuckDB, generates TLS certs, and creates the control-plane database; log shows `auth: providers configured` |
| 4. Check health | `qod status` | Manager healthy, FlightSQL edge port listening |
| 5. Verify the UI | open `http://<host>:20900/ui/` | Login page; the rotated `QOD_ADMIN_PASSWORD` works |
| 6. Verify metrics | `curl http://<host>:20900/metrics` | Prometheus text output (section 7) |
| 7. Stop | `qod stop` | Clean shutdown |

Notes:

- The manager creates its own Postgres databases over JDBC at startup (0.8.3+): the control-plane database at preflight and one database per tenant-db at bootstrap, which is why the QoD Postgres user needs `CREATEDB`. On earlier releases, create the control-plane database once by hand (`CREATE DATABASE qod;`).
- A system `duckdb` on PATH is deliberately ignored to avoid ABI mismatches.
- For production, run `qod start` under systemd so the manager restarts on boot and after a crash: see [section 0.3](#03-run-the-manager-under-systemd). Reconcile respawns the node processes automatically.

### 0.3 Run the manager under systemd

This is the recommended unit for a native install on Linux. `qod start` stays in the foreground, logs to stdout (so to the journal) and already handles SIGTERM, so systemd only has to run it. The settings below were checked against `qod` 0.11.0 on systemd 255.

**1. Create the account and install the CLI.** The CLI keeps the jar, JRE and DuckDB in `~/.cache/qod`, and the TLS certificates and other state in `~/.local/share/qod`, so the account needs a real home directory. `lsof` and `pgrep` are required: the stop sequence finds the manager and its nodes with them.

```bash
sudo apt-get install lsof procps     # or your distribution's equivalent
sudo useradd --system --create-home --home-dir /var/lib/qod --shell /usr/sbin/nologin qod

sudo python3 -m venv /opt/qod
sudo /opt/qod/bin/pip install qod==0.16.0
sudo ln -s /opt/qod/bin/qod /usr/local/bin/qod
```

**2. Put the environment in a root-only file.** Use the variables from [section 0.1](#01-the-complete-environment-for-this-deployment), but in the format systemd reads: no `export`, and no comment after a value (systemd would make it part of the value).

`/etc/qod/qod.env`:

```ini
QOD_PG_HOST=pg.internal
QOD_PG_PORT=5432
QOD_PG_USER=qod
QOD_PG_PASSWORD=...
QOD_PG_DBNAME=qod
QOD_DUCKLAKE_DATA_PATH=s3://ducklake/qod
QOD_S3_ENDPOINT=rustfs.internal:9000
QOD_S3_ACCESS_KEY_ID=...
QOD_S3_SECRET_ACCESS_KEY=...
QOD_S3_REGION=us-east-1
QOD_S3_URL_STYLE=path
QOD_S3_USE_SSL=false
JAVA_OPTS=-Xmx2g
QOD_ADMIN_PASSWORD='<strong password>'
```

Never add `NUKE=1` to this file. Under systemd there is no terminal, so the confirmation prompt is skipped and every start would drop the control plane.

**3. Install the unit.**

`/etc/systemd/system/qod-manager.service`:

```ini
[Unit]
Description=QoD manager
After=network-online.target postgresql.service
Wants=network-online.target
StartLimitIntervalSec=0

[Service]
User=qod
EnvironmentFile=/etc/qod/qod.env
ExecStart=/usr/local/bin/qod start --version 0.16.0
Restart=always
RestartSec=5
KillMode=mixed
TimeoutStopSec=150
SuccessExitStatus=130
OOMPolicy=continue
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo chmod 600 /etc/qod/qod.env
sudo systemctl daemon-reload
sudo systemctl enable --now qod-manager
journalctl -u qod-manager -f
curl -fsS http://localhost:20900/ready
```

`systemctl status` shows `active` as soon as the process starts, while the first boot still has to download the JRE and DuckDB (about a minute). Wait for `/ready` to answer before going further.

**4. Remove the admin password.** It is only read on the first boot of a control plane, when the admin row is created. Delete the `QOD_ADMIN_PASSWORD` line from `/etc/qod/qod.env`; later starts do not need it. If it is missing on a first boot, the journal shows `error: first boot needs an admin password` and the unit retries every 5 seconds until you add it.

**Why these settings:**

| Setting | Why |
|---|---|
| `--version 0.16.0` | Without a pin, every start asks GitHub for the latest release, so a reboot or a crash restart can upgrade the manager with nobody watching, and an upgrade can require [steps of its own](../upgrading/to-0-13.md). From 0.13.2, once `qod start --version <release> --download-only` has run as the `qod` user, a start of that release needs no network at all: the jar, the JRE, DuckDB and the node extensions are all in the cache, and a pinned start no longer asks PyPI about a newer CLI. |
| `Restart=always`, `RestartSec=5`, `StartLimitIntervalSec=0` | Restarts the manager after any exit and keeps retrying, for example while Postgres is down. `systemctl stop` is not restarted. |
| `KillMode=mixed` | Sends SIGTERM to `qod start` alone, which runs the same stop sequence as `qod stop`. Anything still alive at the end gets SIGKILL, so no node stays behind holding a port in the `21900+` range, even if the CLI itself is killed. |
| `TimeoutStopSec=150` | Leaves room for that sequence. From 0.14.0 it lets running statements finish first: it waits for the manager's drain and exit (`QOD_DRAIN_TIMEOUT_SEC`, 60 s by default, plus 20 s), then gives leftover nodes `FORCE_AFTER` seconds (default 10) before SIGKILL, and waits up to `FORCE_AFTER` again for the JVM to exit, about 102 s at worst. A shorter timeout makes systemd kill the unit during the drain, which cuts the statements it waits for. If you raise `QOD_DRAIN_TIMEOUT_SEC` or `FORCE_AFTER`, raise this value with them. On 0.13.1 and earlier the sequence takes seconds and 60 is enough. |
| `SuccessExitStatus=130` | `qod start` exits with 130 after a stop. Without this, `systemctl stop` leaves the unit in the `failed` state. |
| `OOMPolicy=continue` | The nodes run in the unit's cgroup. With systemd's default (`stop`), one process killed by the kernel for lack of memory restarts the manager and every node. With `continue`, only that process is lost, and reconcile respawns it if it was a node. If it was the manager, the unit restarts as usual. |

**Leave out `MemoryMax=` and `CPUQuota=`.** They would apply to the manager and all its nodes together, and hitting the memory limit kills processes. Set per-node budgets as in [section 3](#3-configuring-cpu-threads-and-memory-limits). There is also no need for `LimitNOFILE=`: the JVM raises its own open-file limit to the hard limit and the nodes inherit it, so a lower value only reduces it.

**Operating it:**

- **Use `systemctl`, not `qod stop`.** `qod stop` does stop the manager, but `Restart=always` starts it again 5 seconds later. To start, stop or restart the manager, use `sudo systemctl start|stop|restart qod-manager`. Use `qod login` and the other commands from your own account as usual.
- **A stop or restart lets running FlightSQL statements finish (0.14.0 and later).** The stop sequence signals the manager alone. The manager refuses new statements, lets the running ones finish and stream their results for up to `QOD_DRAIN_TIMEOUT_SEC` (default 60 s), then stops its own nodes; only then does the sequence stop any node that is left. Statements on the native Quack port (`:9494`) are still cut when the drain starts, and their clients have to reconnect. The nodes come back on the next boot through reconcile. On 0.13.1 and earlier the sequence signals the manager and its nodes at the same time, so every running statement fails.
- **To let native-protocol statements finish before a planned restart** (or any statement, on 0.13.1 and earlier), suspend each pool first with `qod pool suspend --tenant <t> --db <db> --pool <pool>`. It waits for running statements for up to `QOD_POOL_DRAIN_TIMEOUT_SEC` (default 20 s, see [how a graceful drain works](pools-cohorts.md)). A suspended pool stays suspended across the restart and wakes on its first statement, or with `qod pool resume`.
- **To upgrade**, read the release's upgrade notes: from 0.14.0 each release's notes open with an *Upgrading* block that says which releases upgrade directly to it (`min_from_version`), its manual steps, and whether it rolls back without a restore of the control-plane database. The same fields are in the release's `release.json` asset, for a script. Back up the control-plane database before an upgrade that does not roll back. Then install the new CLI (`sudo /opt/qod/bin/pip install qod==<release>`), fetch what it needs while the old release still runs (`sudo -u qod -H qod start --version <release> --download-only`, 0.13.2 and later), change `--version` in the unit, and run `sudo systemctl daemon-reload` and `sudo systemctl restart qod-manager`. The CLI and the manager should stay on the same release. From 0.13.2 the manager refuses to start, with a message naming the way out, when it would jump past its `min_from_version`, or when it is older than a release that changed the schema one way: run the release it names, or restore the backup.
- **To keep several releases installed and switch between them** (0.14.0 and later), use the layout in the repository's [`deploy/host/`](https://github.com/starlake-ai/qod/tree/main/deploy/host) instead of the single venv above. Its unit carries the settings above and reads the same `/etc/qod/qod.env`, so an install that follows this section moves to it without changing its settings. Each release gets its own CLI under `/opt/qod/versions/<release>/`, the unit reads the release to run from `/etc/qod/version.env` in place of `--version`, `install.sh <release>` installs a release and fetches everything it needs ahead of time, and `switch.sh <release>` writes the pin and restarts. An upgrade is then `install.sh <new>` followed by `switch.sh <new>`, with no unit edit and no network at restart. From 0.14.1, `install.sh <release> --wheel FILE [--sha256 HEX]` installs a wheel you already checked (named `qod-<release>-*.whl`; a sha256 other than HEX is refused before anything is written), so a caller holding a signed record of the release installs exactly those bytes; pip still resolves the dependencies from the index. Whoever may pass `--wheel` chooses code that runs as root, so a sudo rule for an upgrade agent should allow the version argument alone (the directory's README, "An upgrade agent"). Switching back with `switch.sh <old>` is safe only when the newer release says it rolls back without a restore; otherwise restore the backup first.
- **Behind a proxy, with the `deploy/host/` layout**, set `HTTPS_PROXY` (and `NO_PROXY`) in `/etc/qod/qod.env`: `install.sh` hands it to the run that downloads the jar, the Java runtime, DuckDB and the extensions as the service user. That run gets the values of `qod.env` through a file only the service user reads, deleted once read, never on a command line, so a proxy password in `HTTPS_PROXY=http://user:password@proxy:3128` (special characters percent-encoded) does not show in `ps`, and DuckDB receives the user and password as `http_proxy_username` / `http_proxy_password`. A proxy that re-signs TLS with a company CA also needs `SSL_CERT_FILE` in `qod.env`, which `install.sh` hands to the same run (and `PIP_CERT` in root's environment for pip). That file replaces the default list of CAs, so it must hold the public CAs as well as the company's (for example the system bundle with the company CA added), and the service user must be able to read it (for example mode 0644). The directory's README, "What needs the network", says which download reads what.

**Other ways to run it.** In a [single Docker container](deploy-docker.md), Docker is the supervisor: use `restart: unless-stopped`. On [Kubernetes](deploy-kubernetes.md), the Helm chart's `Deployment` restarts the manager and sets its termination grace period. The [fleet runtime](deploy-fleet.md#run-qod-fleet-join-under-systemd-linux) has its own unit for the servers that run the nodes.

---

## 1. How QoD serves multiple users simultaneously on one server

QoD is a multi-tenant SQL gateway built exactly for this:

- Users connect concurrently with their own credentials, over Arrow Flight SQL (`:31338`) or DuckDB's native Quack protocol (`:9494`); both land in the same authentication and routing path, and the node that runs a statement authorizes it first.
- The manager routes each statement to a node (DuckDB process) in the target pool using least-loaded routing (cache-aware placement on object-store pools), so concurrent statements spread across nodes.
- A single node also executes multiple statements simultaneously: sessions share the node's `threads` and `memory_limit` budgets, and the per-pool `maxConcurrentPerNode` cap (default unbounded) bounds how many stack up on one node.

```diagram
title: The router sends each statement to the least-loaded node
direction: right
nodes:
  alice: {label: alice, kind: person}
  bob: {label: bob, kind: person}
  carol: {label: carol, kind: person}
  edge: {label: Edge, kind: server, accent: true, detail: [":31338", auth]}
  router: {label: Router, kind: service, accent: true, detail: [least-loaded, cache-aware]}
  n1: {label: node 1, kind: server, detail: inFlight 2}
  n2: {label: node 2, kind: server, accent: true, detail: "inFlight 1, next"}
  n3: {label: node 3, kind: server, detail: inFlight 2}
edges:
  - alice -> edge
  - bob -> edge
  - carol -> edge
  - edge -> router
  - router -> n1
  - router -> n2
  - router -> n3
```

---

## 2. System requirements

### 2.1 Software prerequisites

| Component | Requirement |
|---|---|
| PostgreSQL | 16+; the QoD Postgres user needs `CREATEDB` (one database is auto-created per tenant-db) |
| OS | Linux or Apple Silicon macOS (an Intel Mac runs the Docker image); Windows native is experimental (PowerShell scripts), Docker on Windows requires WSL2 |
| `lsof`, `pgrep` | `qod stop`, and a stop of `qod start` under systemd, find the manager and its nodes with them. Without them the stop is not graceful (see [section 0.3](#03-run-the-manager-under-systemd)) |

Everything else is provisioned by `qod start` itself: a Temurin 25 JRE when no 25+ JVM is present (`JAVA_BIN` forces a specific one) and the pinned DuckDB build (a system `duckdb` on PATH is deliberately ignored to avoid ABI mismatches). The nodes run `qod-node`, which the jar bundles for Linux and Apple Silicon macOS.

### 2.2 Hardware guidance

| Component | Guidance |
|---|---|
| Manager JVM | Modest: plan 2 CPUs. Set the heap explicitly to `JAVA_OPTS=-Xmx2g` and **never more than 2 GB**; no default `-Xmx` is applied. RAM belongs to the nodes, not the manager |
| Node (DuckDB process) | Keep roughly **1 vCPU : 4 GiB RAM**; do not go below 4 GiB per node. This matches DuckDB's official guidance of 1 to 4 GB per thread, with 3 to 4 GB per thread for join-heavy workloads (duckdb.org performance guide) |
| Data-size heuristic | A node handles TPC-H at a scale factor of roughly 3x its RAM in GiB (e.g. 32 GiB node: SF100, about 26 GB stored) |
| Disk | Fast local disk for DuckDB spill (`temp_directory`); spill must never point at the object store |

Sizing validation and the known limitations to plan around live in [Appendix C](#appendix-c-sizing-validation-and-known-limitations).

---

## 3. Configuring CPU, threads, and memory limits

**The single most important single-server fact:** nothing caps a node by default. DuckDB's own defaults read the host: each node would claim about 80% of the machine's RAM and all its cores. With several nodes on one server you **must** set explicit per-node budgets, per pool with `cpu` and `memory` (section 3.0) or in `initSql` (section 3.1).

### 3.0 Per-pool budgets with `cpu` and `memory`

From 0.14.2 the local runtime sizes nodes from a pool's `cpu` and `memory`, as the fleet runtime does: `cpu` becomes DuckDB's `threads` (rounded up, at least 1) and `memory` its `memory_limit` (rounded down to MiB, at least 64 MiB). They apply when a node next starts.

```bash
qod pool set-resources --tenant acme --db acme_sales --pool bi --cpu 6 --memory 24Gi
```

These `SET`s run before the database's and the pool's `initSql`, so a `SET threads` or `SET memory_limit` there still wins. A pool that sets neither keeps DuckDB's defaults. See [Node sizing](./pools-cohorts.md#node-sizing-cpu-and-memory).

### 3.1 Per-node DuckDB budgets via initSql

Set them per database (every node serving that database) or per pool. Pool `initSql` runs after database `initSql`, so a pool-level `SET` wins; use that to give the `etl` pool a bigger budget than `bi`.

```bash
# Database-level default for all pools of acme_sales
qod database update --tenant acme --name acme_sales \
  --init-sql "SET memory_limit='24GB'; SET threads=8; SET temp_directory='/fastdisk/duckdb-tmp';"
```

Rules:

- `memory_limit`: per-node share of RAM, at about 80% so DuckDB spills to disk before the OS OOM-killer fires.
- `threads`: per-node CPU share; keep close to the 1 vCPU : 4 GiB ratio.
- `temp_directory`: fast local disk, never the object store. Each node spills to a folder of its own under it (`qod-spill.<marker>.XXXXXX`), created at start and removed at stop; every existing folder of the path must be owned by root or the node's OS user (see [Temp directory and spilling](./pools-cohorts.md#temp-directory-and-spilling)).
- Never put credentials in `initSql` (it is stored unredacted); engine settings only.
- Written by a superuser (as here), `initSql` runs as written. One a tenant admin writes keeps only `SET` / `RESET` of 15 resource and session settings to a literal (`memory_limit`, `threads`, `timezone`, ..., not `temp_directory`), read-only PRAGMAs and `INSTALL` / `LOAD` of allowlisted extensions; the rest is refused at write time (`400 init_sql_refused`).
- Editing a database's `initSql` restarts its nodes immediately; pool `initSql` applies on the next node spawn.

### 3.2 Worked example: 64 vCPU / 256 GiB server

| Consumer | CPU | Memory |
|---|---|---|
| Manager JVM (`JAVA_OPTS=-Xmx2g`) | 2 | 2 GiB |
| Pool `bi`: 5 read nodes + 1 write node, each `threads=6`, `memory_limit='24GB'` | 36 | 144 GiB budget |
| Pool `etl`: 2 dual nodes, each `threads=10`, `memory_limit='40GB'` | 20 | 80 GiB budget |
| Headroom (page cache, spill, bursts) | | 30 GiB |

```diagram
title: "Sizing a 256 GiB, 64-core server"
zones:
  budget: {label: "RAM 256 GiB, CPU 64 cores"}
nodes:
  jvm: {label: manager JVM, kind: server, accent: true, in: budget, detail: "2 GiB, 2 cores"}
  bi: {label: "pool bi: 6 nodes x 24 GiB", kind: cluster, in: budget, detail: "144 GiB, 36 cores, 6 x 6 threads"}
  etl: {label: "pool etl: 2 nodes x 40 GiB", kind: cluster, in: budget, detail: "80 GiB, 20 cores, 2 x 10 threads"}
  head: {label: headroom, kind: service, dashed: true, in: budget, detail: ["30 GiB", "page cache, spill, bursts"]}
edges:
  - jvm ~~~ bi
  - bi ~~~ etl
  - etl ~~~ head
```

Interactive pools can be modestly oversubscribed on CPU (not every node is busy at once); keep the sum of `memory_limit` under total RAM minus headroom.

### 3.3 The knob table

| What | Knob | Default |
|---|---|---|
| Node memory | the pool's `memory` (`qod pool set-resources --memory`), or `SET memory_limit` in db/pool `initSql`, which wins | ~80% of host RAM per node (unbounded in practice): **always set one** |
| Node threads | the pool's `cpu` (`qod pool set-resources --cpu`), or `SET threads` in db/pool `initSql`, which wins | all host cores per node: **always set one** |
| Node spill dir | `SET temp_directory` in a superuser's `initSql` (no environment variable) | a per-node folder under `.tmp` of the directory nodes are started from |
| Manager heap | `JAVA_OPTS=-Xmx2g` (hard rule: never more than 2g) | none (JVM default) |
| Arrow allocator | `-Darrow.allocation.manager.type=Unsafe` | already set by the start scripts; required |
| Per-node concurrency cap | `maxConcurrentPerNode` on `pool/create` | 0 = unbounded |
| Total local nodes | `QOD_MAX_NODES_TOTAL` | 50 |
| Autoscale band | `minNodes`/`maxNodes` per pool; `QOD_AUTOSCALE_HARD_CAP` | band unset; cap 16 |
| Statement timeout | none globally; `stmtTimeoutMs` on scoped PATs only | none |
| Row caps | `QOD_MCP_MAX_ROWS` (MCP), `QOD_CATALOG_PREVIEW_MAX_ROWS` (UI preview), `maxRows` on PATs | 500 / 1000 / none |
| Edge session TTL | `QOD_SESSION_TTL_SEC` | 3600 |
| UI session idle TTL | `QOD_SESSION_IDLE_TTL_SEC` | 28800 |
| Telemetry queue | `QOD_TELEMETRY_JOURNAL_CAPACITY` | 8192 |

---

## 4. Creating tenants, databases, and pools

The objects nest as follows; sections 4.1 to 4.4 create one level each:

```diagram
title: How QoD objects nest, and how access is granted
order: keep
direction: right
zones:
  objects: {label: Object nesting}
  access: {label: Access}
nodes:
  t: {label: tenant acme, kind: cluster, in: objects}
  d: {label: database acme_sales, kind: database, in: objects, detail: [kind ducklake, "dataPath s3://ducklake/acme_sales"]}
  p: {label: pool bi, kind: cluster, in: objects, detail: ["1 writeonly, 2 readonly", autoscale band 3..6]}
  n1: {label: node bi-1, kind: server, accent: true, in: objects, detail: WRITEONLY}
  n2: {label: node bi-2, kind: server, accent: true, in: objects, detail: READONLY}
  n3: {label: node bi-3, kind: server, accent: true, in: objects, detail: READONLY}
  u: {label: user, kind: person, in: access}
  g: {label: group, kind: cluster, in: access}
  r: {label: role, kind: service, in: access}
  tg: {label: table grants, kind: service, in: access}
  cp: {label: GRANT CONNECT ON POOL, kind: service, in: access}
edges:
  - t -> d
  - d -> p
  - p -> n1
  - p -> n2
  - p -> n3
  - u -> g
  - g -> r
  - r -> tg
```

All control-plane commands need an authenticated session; `qod auth login` mints one, prompts for the password, and stores it in the CLI profile:

```bash
qod auth login --username admin@yourco.com
```

### 4.1 Create the tenant

```bash
qod tenant create acme
```

### 4.2 Create a database (DuckLake kind, data on rustfs)

Bring-your-own-prefix form (explicit rustfs path and credentials):

```bash
qod database create --tenant acme --name sales --kind ducklake \
  --data-path s3://acme-sales/ducklake \
  --object-store s3_region=us-east-1 \
  --object-store s3_access_key_id=... \
  --object-store s3_secret_access_key=... \
  --object-store s3_endpoint=rustfs.internal:9000 \
  --object-store s3_url_style=path
```

Or, with managed storage enabled (section 0), let QoD allocate the prefix:

```bash
qod database create --tenant acme --name sales --kind ducklake --managed-storage
```

The server composes the full name as `acme_sales`. Postgres metastore keys can be omitted: they resolve from the manager's default metastore (`QOD_PG_*`) at node spawn time.

### 4.3 Create a pool

```bash
# 1 write node + 2 read nodes, with an autoscale band 3..6
qod pool create --tenant acme --db acme_sales --pool bi --size 3 \
  --writeonly 1 --readonly 2 --min-nodes 3 --max-nodes 6
```

Day-2 pool operations: `qod pool scale`, `qod pool suspend` / `qod pool resume` (scale to zero and back; a suspended pool auto-wakes on the first statement), `qod pool stop`, `qod pool delete`, `qod pool set-autoscale` (change or clear the band).

### 4.4 Grant users access

Do it in SQL. Put the grants in a script and run it through the FlightSQL edge with `qod sql --file` (superuser or tenant-admin session):

```sql
-- grants.sql: one analyst role, one user, read access plus pool connectivity
CREATE ROLE analyst;
GRANT SELECT ON acme_sales.main.* TO ROLE analyst;

-- ROLES / GROUPS name exactly what alice gets. Left out, they default to the
-- built-ins qod_all_tables / qod_all_pools: full access to every table and pool.
CREATE USER alice PASSWORD 'Temp123!' ROLES analyst GROUPS qod_no_pools;
ALTER USER alice REQUIRE PASSWORD CHANGE;

-- Do not forget pool access: without it the user cannot reach the pool at all
GRANT CONNECT ON POOL bi TO USER alice;

-- Verify
SHOW GRANTS FOR USER alice;
```

```bash
qod sql --superuser --tenant acme --pool bi --file grants.sql
```

For team-scale management, attach roles to groups instead of users (`qod group create`, `ALTER GROUP analysts ADD USER alice`, `qod pool permission grant` for group-level pool access); the effect is identical, and IdP-driven SCIM group sync (section 6.4) plugs into the same groups.

---

## 5. Administering the database with SQL

With `QOD_SQL_ADMIN_ENABLED=true` (the default), a superuser or tenant-admin FlightSQL session can run an admin SQL dialect directly at the edge; it drives the same RBAC state as the REST API and CLI. Keep admin statements in versioned `.sql` scripts and run them fail-fast with:

```bash
qod sql --superuser --tenant acme --pool bi --file admin.sql
```

The dialect:

```sql
-- Users
CREATE USER alice PASSWORD 'secret';
CREATE USER ops PASSWORD 'secret' ADMIN;
CREATE USER bob PASSWORD 'secret' ROLES analyst GROUPS qod_no_pools;
ALTER USER alice PASSWORD 'newsecret';
ALTER USER alice REQUIRE PASSWORD CHANGE;
ALTER USER alice DISABLE;
DROP USER IF EXISTS alice;

-- Roles, groups, membership
CREATE ROLE analyst;
GRANT ROLE analyst TO USER alice;
ALTER GROUP finance ADD USER alice;

-- Table grants
GRANT SELECT ON acme_sales.main.orders TO ROLE analyst;
REVOKE ALL ON acme_sales.main.orders FROM ROLE analyst;

-- Row-level and column-level policies
CREATE ROW POLICY own_region ON acme_sales.main.orders TO analyst
  USING (region = ${tenantId} OR owner = ${user});
CREATE COLUMN POLICY ON acme_sales.main.customers COLUMN email TO analyst
  MASK USING (SHA256('<long-random-secret>' || CAST(email AS VARCHAR)));

-- Pool connectivity
GRANT CONNECT ON POOL bi TO USER alice;

-- Introspection
SHOW USERS;
SHOW ROLES;
SHOW GRANTS FOR USER alice;
```

Notes worth passing to the DBA:

- Admin SQL is available on the FlightSQL wire only (not over MCP or REST previews); any ADBC/JDBC client works, e.g. `scripts/bench/adbc.sh`.
- Admin statements commit immediately; they are not covered by a surrounding `BEGIN`.
- `SHOW USERS` / `SHOW ROLES` / `SHOW GRANTS` shadow real tables with those names; quote the identifier (`SHOW "users"`) to reach the table instead.
- Password literals are redacted from statement history and logs.
- Ordinary data DDL/DML (CREATE TABLE, INSERT, etc.) is plain DuckDB SQL routed to the pool's write-capable nodes, governed by the same grants.

---

## 6. Authentication: Google Cloud, Azure, AWS, internal IdP, or database auth

QoD has **two independent auth planes**, configured separately:

| Plane | What it protects | Config block |
|---|---|---|
| FlightSQL data plane | SQL clients on `:31338` (JDBC/ADBC, BI tools) and DuckDB clients on the native Quack front door `:9494` (same handshake and providers) | `quack-flightsql.auth.*` (`QOD_AUTH_*`) |
| Management plane | Admin UI + REST on `:20900` | `quack-on-demand.auth.management.*` (`QOD_MGMT_*`) |

A common production posture: admin UI on corporate SSO, SQL clients on database passwords or bearer JWTs, with database auth kept as break-glass.

```diagram
title: Two authentication entry points, one local authorization store
direction: right
nodes:
  browser: {label: Browser, kind: browser, detail: "SSO, OIDC or password"}
  sqlclient: {label: SQL client, kind: client, detail: password or bearer token}
  idp: {label: IdP, kind: service, detail: ["Keycloak, Entra", "Google, Cognito"]}
  mgmt: {label: Management plane, kind: server, accent: true, detail: [":20900", "QOD_MGMT_*, tenant authProvider"]}
  data: {label: FlightSQL data plane, kind: server, accent: true, detail: [":31338", "QOD_AUTH_DB_*", "QOD_AUTH_<PROVIDER>_*"]}
  state: {label: qodstate_user, kind: database, detail: ["roles, groups, grants", authorization is always local]}
edges:
  - browser -> mgmt
  - sqlclient -> data
  - mgmt -> state
  - data -> state
  - "idp -> state: SCIM provisions users and groups"
```

### 6.1 Database auth (built-in, default on)

Bcrypt-hashed users in the `qodstate_user` table of the control-plane Postgres. On by default (`QOD_AUTH_DB_ENABLED=true`); nothing to configure beyond the admin seed:

```bash
export QOD_ADMIN_USERNAME=admin@yourco.com   # default: admin@localhost.local,admin
export QOD_ADMIN_PASSWORD='<strong password>' # first boot only; no default (nothing is seeded without it)
```

The admin row is seeded only when it is missing, so a later `QOD_ADMIN_PASSWORD` changes nothing: rotate with `qod auth change-password`, or recover with `qod admin reset-password`. Create users with `qod user create --tenant acme --username alice --password ... --role analyst --group qod_no_pools`, via REST `/api/user/create`, or via SQL `CREATE USER` (section 5). Name the roles and groups explicitly: left out, they default to the built-ins `qod_all_tables` / `qod_all_pools` (full access to every table and pool of the tenant); see [Built-in roles and groups](/qod/operating/rbac-model#built-in-roles-and-groups). `--kind admin` (default `user`) grants management rights only. Optional account lockout: `QOD_AUTH_LOCKOUT_ENABLED=true` (requires SMTP: `QOD_SMTP_HOST` etc., plus `QOD_PUBLIC_BASE_URL` for the reset link).

### 6.2 OIDC on the FlightSQL data plane

All providers are off by default; several can be enabled at once (first success wins).

**Internal IdP (Keycloak or any OIDC server):**

```bash
export QOD_AUTH_KEYCLOAK_ENABLED=true
export QOD_AUTH_KEYCLOAK_BASE_URL=https://keycloak.yourco.com
export QOD_AUTH_KEYCLOAK_REALM=yourco
export QOD_AUTH_KEYCLOAK_CLIENT_ID=qod-flightsql
export QOD_AUTH_KEYCLOAK_CLIENT_SECRET=...
```

Supports username/password over FlightSQL (ROPC) and bearer tokens.

**Google Cloud (Google Identity):**

```bash
export QOD_AUTH_GOOGLE_ENABLED=true
export QOD_AUTH_GOOGLE_CLIENT_ID=123456789.apps.googleusercontent.com
export QOD_AUTH_GOOGLE_CLIENT_SECRET=GOCSPX-...
# Optional Workspace group lookup for RBAC groups:
export QOD_AUTH_GOOGLE_GROUPS_LOOKUP=true
export QOD_AUTH_GOOGLE_SVC_ACCT_KEY_PATH=/etc/quack/google-svc-acct.json
```

Google has no password grant: SQL clients present a bearer token (see the token page below).

**Azure (Entra ID):**

```bash
export QOD_AUTH_AZURE_ENABLED=true
export QOD_AUTH_AZURE_TENANT_ID=<directory-id>
export QOD_AUTH_AZURE_CLIENT_ID=<app-registration-id>
export QOD_AUTH_AZURE_CLIENT_SECRET=...
```

Supports both username/password (ROPC) and bearer tokens.

**AWS (Cognito):**

```bash
export QOD_AUTH_AWS_ENABLED=true
export QOD_AUTH_AWS_REGION=us-east-1
export QOD_AUTH_AWS_USER_POOL_ID=us-east-1_AbCdEfGhI
export QOD_AUTH_AWS_CLIENT_ID=<app-client-id>
```

Bearer only, no client secret. Caveat: present the Cognito **id token** (the access token lacks the `aud` claim and fails validation).

**Generic JWT issuer** (non-OIDC): set `JWT_SECRET_KEY` or `JWT_PUBLIC_KEY_PATH` (plus optional `JWT_ISSUER` / `JWT_AUDIENCE`) and any token signed by that key is accepted.

**SSO tokens for JDBC/BI tools**: the manager serves a browser token page at `GET /api/auth/sql-token/start`; the user logs into the IdP and gets a copy-paste `token=` snippet for DBeaver, Power BI, etc. Register `<publicBaseUrl>/api/auth/sql-token/callback` as a redirect URI in the IdP (works with Keycloak, Google, Azure; not Cognito).

Connection string always carries routing explicitly: `jdbc:arrow-flight-sql://host:31338/?tenant=acme&pool=bi`. Note that REST personal access tokens (`qod_pat_...`) are **not** accepted at the FlightSQL edge; they are for `/api/*`, MCP, and SCIM only.

### 6.3 SSO on the admin UI

Global (superuser console):

```bash
export QOD_MGMT_IDENTITY_SOURCE=oidc          # default: db (password form)
export QOD_MGMT_OIDC_ISSUER_URL=https://idp.yourco.com/realms/qod
export QOD_MGMT_OIDC_CLIENT_ID=qod-admin
export QOD_MGMT_OIDC_CLIENT_SECRET=...
export QOD_MGMT_PUBLIC_BASE_URL=https://qod.yourco.com
```

Any discovery-capable IdP works (Keycloak, Google, Entra, Okta, Auth0). Register redirect URI `${QOD_MGMT_PUBLIC_BASE_URL}/api/auth/oidc/callback`.

Per tenant, each tenant picks its own provider (`db`, `keycloak`, `google`, `azure`, `aws`). A tenant's SSO works whatever `QOD_MGMT_IDENTITY_SOURCE` is: the global block above only switches the bare `/ui/` (superuser console) to SSO, while `QOD_MGMT_PUBLIC_BASE_URL` builds the redirect URI for every scope.

```bash
qod tenant set-auth acme --auth-provider keycloak \
  --auth-config issuerUrl=https://idp.acme.com/realms/acme \
  --auth-config clientId=qod-acme \
  --client-secret-prompt
```

The client secret is stored write-only: `--client-secret-prompt` (or `--client-secret-stdin`) keeps it off the command line, no response or export shows it, and a later change of `issuerUrl` removes it until it is entered again. A superuser may instead point the tenant at the manager's environment with `--auth-config clientSecretRef=env:ACME_CLIENT_SECRET`; a tenant admin may not. See [Per-tenant OIDC](./auth-providers.md#per-tenant-oidc).

**Authorization stays local**: the IdP only proves identity. A matching `qodstate_user` row (the IdP's user name, or its email address when the IdP marks it verified) must exist in the realm signed into, and its local role/grants decide what the user may do; there is no just-in-time provisioning. For a tenant's SSO that is a row of that tenant: a superuser row or another tenant's row with the same name does not count, and superusers sign in through the bare `/ui/`. Unknown SSO users get `403 not_provisioned`.

### 6.4 SCIM provisioning (optional, IdP-driven user lifecycle)

Point Okta / Entra / Google Workspace SCIM connectors at:

```
https://<manager>/api/scim/v2/<tenant>
```

with `Authorization: Bearer <a tenant-admin PAT>` (`qod auth pat create`, pinned to that tenant). Users and groups are then created, updated, and deactivated from the IdP; deactivation cuts both the UI login and the FlightSQL handshake. SCIM-provisioned users receive random passwords and are expected to sign in via the tenant's SSO.

---

## 7. Connecting Grafana

Grafana never talks to QoD directly. The chain is: **QoD manager exposes Prometheus metrics, Prometheus scrapes them, Grafana reads Prometheus.**

```diagram
title: Prometheus scrapes the manager, Grafana queries Prometheus
direction: right
nodes:
  graf: {label: Grafana, kind: metrics, detail: QoD - Single Node dashboard}
  prom: {label: Prometheus, kind: metrics, detail: "retention, rules"}
  qod: {label: QoD manager, kind: server, accent: true, detail: [":20900/metrics", Prometheus text format, "no auth: firewall it"]}
edges:
  - "graf -> prom: query"
  - "prom -> qod: 20900 scrape"
```

### 7.1 The metrics endpoint

- URL: `http://<host>:20900/metrics` (same port as the REST API and UI).
- Enabled **by default**: `QOD_METRICS_SINK=prometheus` is the default sink. `QOD_METRICS_SINK=none` disables it (the endpoint then returns 404). Alternative sinks `aws` / `azure` / `gcp` push to the cloud instead and also remove the `/metrics` route.
- Optional common labels: `QOD_METRICS_DEPLOYMENT` and `QOD_METRICS_REGION`.
- **No authentication** on `/metrics` (same open posture as `/health`), and there is no config knob to add one. On a single server, restrict access with a firewall rule or a reverse proxy so only Prometheus can reach it.

### 7.2 Prometheus scrape config

Add to `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: quack-on-demand
    metrics_path: /metrics
    scrape_interval: 15s
    static_configs:
      - targets: ['<host>:20900']
```

Reference configs ship in the repo under `observability/` (`prometheus.yml` for a manager on the host, `prometheus-compose.yml` for the bundled compose stack).

### 7.3 Grafana data source

Add a standard **Prometheus** data source pointing at your Prometheus server. If you use the shipped provisioning file (`deploy/observability/grafana-provisioning/datasources/prometheus.yaml`) the data source is named `Prometheus` with UID `prometheus-local`, which is what the shipped dashboards bind to by default; on manual import you simply pick your own Prometheus data source instead.

### 7.4 What you get

Key metric families: `statements_total` (QPS and error rate by tenant/status), `statement_duration_seconds` histogram (p50/p95/p99), `flightsql_sessions_active`, `pool_nodes`, per-node DuckDB gauges (`node_duckdb_memory_used_bytes`, `node_duckdb_spill_bytes`, `node_duckdb_temp_storage_bytes`), DuckLake maintenance counters (`qod_maint_*`), RLS/CLS rewrite counters, and JVM heap/GC/threads.

No alerting rules ship with the product; author your own. Useful starting points suggested by the docs: watch `qod_journal_dropped_total` (telemetry queue overflow), `routing_load_ratio` against the load cap, and `qod_maint_runs_total{result="partial"}`.

---

## 8. Installing the predefined Grafana dashboards

The dashboard for this deployment is `deploy/observability/grafana-dashboard-single.json` (title **QoD - Single Node**, a Grafana 10.x JSON model with 32 panels).

Panels cover: overview stats (total QPS, error rate, active sessions, sessions in transaction, node count), statement latency percentiles, QPS by tenant, outcomes by status, DuckDB engine memory/spill/temp per node, DuckLake maintenance, security policy rewrites, and JVM health.

### Option A: manual import (existing Grafana, simplest)

1. In Grafana: **Dashboards, New, Import**.
2. **Upload JSON file**: pick `grafana-dashboard-single.json`.
3. When prompted for the data source, select your Prometheus data source.
4. Click **Import**.

### Option B: file provisioning (existing Grafana, managed as config)

1. Copy `deploy/observability/grafana-provisioning/dashboards/qod.yaml` into `/etc/grafana/provisioning/dashboards/`.
2. Copy `grafana-dashboard-single.json` into `/var/lib/grafana/dashboards/`.
3. Restart Grafana (the provider re-scans every 10 seconds thereafter, and UI edits are allowed).

### Option C: bundled full stack (evaluation only)

`PROFILES=observability ./scripts/docker/run-docker-compose.sh` starts manager + Postgres + Prometheus (`:9090`) + Grafana (`:3000`) with everything pre-wired. Note the bundled Grafana runs with anonymous admin access; do not expose it publicly.

---

## 9. One host as containers

The repository's [`deploy/host/container/`](https://github.com/starlake-ai/qod/tree/main/deploy/host/container) installs QoD on one Linux server as containers instead of the native layout above: the manager and its [fleet](deploy-fleet.md) workers, all from the one image `starlakeai/quack-on-demand`, on Docker Engine, under systemd. Each node runs in a worker container of its own, so each gets its own memory and CPU limits, and a node that hits its memory cap loses only itself. It needs a release of 0.14.2 or later, whose image also runs the worker role.

```
one host: Docker Engine 24+, compose v2, cgroup v2
  qod-manager      network host, the fleet runtime
                   :31338 Flight SQL and :9494 Quack, TLS by QoD
                   127.0.0.1:20900 REST and console, 127.0.0.1:20901 verdict listener
  qod-worker-1..N  network host, one node each, on 127.0.0.1:21901..2190N
  qod-postgres     only with --postgres bundled, 127.0.0.1:5432
  systemd          qod.service, qod-health.timer (and qod-backup.timer with bundled PostgreSQL)
```

Every container runs with host networking (Docker publishes no port and writes no firewall rule), a read-only root filesystem, every capability dropped, and its own memory and CPU limits. Fleet traffic stays on loopback: the workers join from `127.0.0.1`, the only source auto-approved. The REST port and the console listen on loopback only, so reach them from elsewhere through a TLS reverse proxy on the host.

### 9.1 Install

As root, from `deploy/host/container/` of a checkout at the release tag you install:

```bash
./install.sh --version 0.16.0 --settings /root/qod-settings.env
```

`--settings` holds the manager's own settings, one `KEY=VALUE` per line: `QOD_PG_*` for an external PostgreSQL, `QOD_DUCKLAKE_DATA_PATH` and `QOD_S3_*` for object storage, and any other `QOD_*` or `PROXY_*` setting. For an external PostgreSQL and S3:

```ini
QOD_PG_HOST=pg.internal
QOD_PG_PORT=5432
QOD_PG_USER=qod
QOD_PG_PASSWORD=...
QOD_DUCKLAKE_DATA_PATH=s3://ducklake/qod
QOD_S3_ENDPOINT=rustfs.internal:9000
QOD_S3_ACCESS_KEY_ID=...
QOD_S3_SECRET_ACCESS_KEY=...
QOD_S3_REGION=us-east-1
```

`QOD_PG_USER` is a role with `CREATEDB`, not a superuser. The script copies these lines into `/etc/qod/qod.env`, then adds the lines the layout owns (fleet mode, loopback binds, TLS paths, the join token, a generated admin password), which win over the same keys in your file.

| Option | Default | Meaning |
|---|---|---|
| `--version V` | required | The image tag the manager and every worker run. |
| `--settings FILE` | required | The manager's settings, as above. |
| `--workers N` | from RAM | Worker containers, one of them a spare: maintenance and branch merges need a free worker. |
| `--worker-size <cpus>cpu,<GiB>g` | the rest of the host | The size of each worker, for example `4cpu,16g`. |
| `--postgres bundled` | `external` | A `postgres:16` container on `127.0.0.1:5432` with a daily dump. **Preview**, single host only: the durable state then lives on this host. Leave `QOD_PG_HOST`, `QOD_PG_USER` and `QOD_PG_PASSWORD` out of the settings file. |
| `--data-dir DIR` | none | A filesystem data path, mounted at the same path in every container, instead of object storage. Exclusive with `QOD_DUCKLAKE_DATA_PATH`; no managed storage, and no second host until the data moves to S3. |
| `--spill-root DIR` | `/fastdisk/qod-spill` | One spill folder per worker under it, mounted at `/duckdb-tmp`. Its parent must exist: mount a fast local disk there. |
| `--image REPO`, `--no-pull` | `starlakeai/quack-on-demand` | Another image repository, or an image already on the host. |
| `--no-verify` | | Skip the image's signature check, for an image you built yourself. |
| `--name NAME` | the short host name | Prefix of the worker names (`NAME-w1`, ...). |
| `--skip-smoke` | | Skip the smoke test at the end. |

The script first checks the host and refuses, naming each rule it breaks: Docker Engine 24 or later with compose v2, cgroup v2, `curl`, `jq`, `openssl` and `ss` installed, the ports free, the spill disk's parent present, PostgreSQL and the object store reachable, and the sizing rules below. Then it pulls and verifies the image, writes the files below, starts `qod.service`, creates the host's access token, waits for every worker to be approved and heartbeating, and runs `smoke-test.sh`.

The admin password is `QOD_ADMIN_PASSWORD` in `/etc/qod/qod.env`, read at the first boot only: change it (`qod auth change-password`), then remove that line.

**Storage keys.** The workers hold none. The manager sends each node the keys of the store it reads, its own `QOD_S3_*` for the default data path included, in the node's assignment (see [Object-store keys come from the manager](./deploy-fleet.md#object-store-keys-come-from-the-manager)). On one host the nodes reach the store at the manager's own address, so `QOD_FLEET_NODE_S3_ENDPOINT` is not needed.

### 9.2 Sizing rules

| Rule | |
|---|---|
| Manager | 4 CPUs, 4 GiB (2 GiB heap). At 2 CPUs a burst of logins times out. |
| Worker | At least 2 CPUs and 2 GiB, and at least 1 vCPU per 4 GiB. |
| CPUs | The manager's plus every worker's but the spare's, at most the host's. |
| Memory | The manager's plus every worker's, at most the host's minus max(4 GiB, 10%). |
| A pool's DuckDB `threads` | One less than its worker's CPUs: `qod-node` runs about 33 threads of its own. Set it with the pool's `cpu` (section 3.0). |
| A pool's `memory_limit` | At most 80% of its worker's memory, so DuckDB spills before the kernel kills the node. Set it with the pool's `memory`. |

By default the script makes one worker per 24 GiB left after the manager and the reserve, plus the spare, and at least two. The CPUs left after the manager are shared by the workers but the spare, and the memory left by all of them. An 8 vCPU / 32 GiB host gets 2 workers of 4 CPUs and 12 GiB; a 32 vCPU / 128 GiB host, 5 workers of 7 CPUs and 22 GiB. A branch holds a worker for its whole TTL, so count one worker per live branch.

### 9.3 Files

| Path | Owner, mode | Content |
|---|---|---|
| `/etc/qod/version.env` | root, 644 | `QOD_VERSION=<tag>`, the release every container runs |
| `/etc/qod/qod.env` | root, 600 | The manager's settings, the join token, the first-boot admin password |
| `/etc/qod/worker.env` | root, 600 | What every worker shares: the manager's address and the join token. No PostgreSQL password, no storage key |
| `/etc/qod/postgres.env` | root, 600 | Bundled PostgreSQL only: its superuser password |
| `/etc/qod/host.env` | root, 644 | The sizing and layout the compose file is rendered from. No secret |
| `/etc/qod/compose.yaml` | root, 644 | Generated: edit `host.env` (then `qod-host render`) or run `qod-host scale`, never this file |
| `/etc/qod/host.token` | root, 600 | The host's access token (an admin's personal access token), used by `qod-host` and the smoke test |
| `/etc/qod/tls/` | UID 1000, 700 | `server-cert.pem` and `server-key.pem` (600) for Flight SQL and Quack |
| `/var/lib/qod/state` | UID 1000 | The manager's state |
| `/var/lib/qod/pgdata` | | Bundled PostgreSQL only |
| `/var/lib/qod/backups` | root, 700 | Dumps (600), the 7 latest of each kind (`QOD_BACKUP_KEEP`) |
| `<spill root>/w<i>` | UID 1000, 700 | Worker i's spill folder, under a root-owned spill root |
| `/opt/qod/host/` | root | The scripts; `/usr/local/sbin/qod-host` links to `qod-host` |

The TLS pair is self-signed until you replace it with the host's own certificate: put the files in `/etc/qod/tls/` under the same names, then `systemctl restart qod`. Anyone in the `docker` group reads every container's settings with `docker inspect`, secrets included: treat that group as root.

### 9.4 Day two

```bash
qod-host status                                   # containers, workers, pools, pending slots, branches
qod-host scale --workers 4                        # add a worker; reconcile fills a pending slot
qod-host scale --workers 3                        # remove a free worker (drained, then stopped)
qod-host scale --remove myhost-w2 --move          # retire a worker that runs a node, restarting the node elsewhere first
qod-host scale --worker-size 6cpu,20g             # resize, one worker at a time
qod-host backup [--all] [--encrypt-to age1...]    # dump the control plane
/opt/qod/host/switch.sh <release>                 # another release, after a dump
qod-host uninstall [--purge]
```

- **`status`** lists the containers, each worker's approval, liveness and node, the pools with their pending slots, and the live branches. When slots are pending it prints the `scale` command that fills them while keeping a spare.
- **`scale`** checks the sizing rules first. It never removes the last spare, refuses to remove a worker that runs a pool's node unless `--move` is given, and never moves a maintenance or merge node (retry once it ends). A resize recreates the workers one at a time, free ones first: each is drained, its node restarted on another worker, then the worker is recreated at the new size and undrained, so a pool with two nodes keeps serving.
- **`backup`** dumps the control-plane database (`pg_dump -Fc`). `--all` dumps every database of the bundled PostgreSQL, the DuckLake catalogs included (`pg_dumpall`); back up an external server with its own tools. With the bundled PostgreSQL, `qod-backup.timer` runs `qod-host backup` (the control-plane dump, not `--all`) daily; run `--all` yourself for the catalogs. `--encrypt-to` also writes an `age`-encrypted copy beside the dump: only that copy should leave the host, since a dump holds every secret PostgreSQL holds.
- **`uninstall`** removes the containers and the units and keeps `/etc/qod`, `/var/lib/qod`, the spill folders and the image. `--purge` deletes those too, after you type the host name, from a terminal only (with the bundled PostgreSQL, that is the control plane).

**Changing release.** `switch.sh VERSION` pulls and verifies the release, dumps the control plane (`qod-host backup`), then stops and recreates every container: running statements drain for up to 60 s first, so a switch is a short outage. It reads the release manifest in the image and refuses:

- an upgrade from a release older than the target's `min_from_version`: switch to that release first;
- a rollback across a release that changed the schema one way, as the older manager would refuse to start on the newer schema. `switch.sh OLD --restore-backup FILE` restores a control-plane dump taken before the upgrade (a `qod-*.dump` of `/var/lib/qod/backups`), after you type the host name, from a terminal only. Only the control-plane database is restored: a DuckLake catalog an upgrade migrated stays migrated.

0.14.2 is itself a one-way release: going back from it to 0.14.1 needs the dump taken before the upgrade. See [Upgrading from 0.14.1 to 0.14.2](../upgrading/to-0-14.md#from-0141-to-0142). When the new release does not come up healthy, `switch.sh` says so and names the command back.

**Signatures.** `install.sh` and `switch.sh` check the image's cosign signature when `cosign` is installed on the host, and refuse an image without a valid signature from the QoD release or snapshot workflows; without `cosign` they print a warning and go on. `--no-verify` skips the check for an image you built yourself. To check one by hand, see [Docker Compose](./deploy-docker.md#signed-images).

**Restarts.** `restart: unless-stopped` brings back an exited container, a manager JVM that ran out of heap (it runs with `-XX:+ExitOnOutOfMemoryError`) and everything after a reboot. A worker that hits its memory cap loses its node only, which its `qod fleet join` restarts. Docker marks a hung container unhealthy (the image's `qod healthcheck manager|worker`) but never restarts it, so `qod-health.timer` checks every 30 s and restarts an unhealthy container, within about two minutes of the hang.

### 9.5 Smoke test

`install.sh` ends with both checks; run them again after a change with `/opt/qod/host/smoke-test.sh --manager`, `--queries` or `--all`. Each prints one `PASS` or `FAIL` line per check and exits 1 when any fails.

- `--manager` checks `/ready`, TLS on 31338 and 9494 (and 443 when a reverse proxy listens there), the host's token, that 20900, 20901, the node ports and 5432 listen on loopback only, that no container publishes a port, and that no secret of `qod.env` shows in a worker's processes or settings, on a command line of the host or in the containers' journal.
- `--queries` creates a throwaway tenant with a one-node pool and three users, checks a write and a read, a refusal, a masked column and a time-travel read through MCP `run_sql`, then deletes the tenant.

---

## Appendix A: full provisioning script, one pool of three dual nodes

One commented script taking a fresh server to a served database. Example hardware: 32 cores / 128 GiB RAM; adjust the budgets in step 5 to your server using the rule from section 3. Dual nodes serve both reads and writes, so a 3-dual pool gives write capacity on every node and needs no read/write role split.

```bash
#!/usr/bin/env bash
set -euo pipefail

# ----------------------------------------------------------------------------
# 1. Environment: existing Postgres + existing rustfs (see section 0.1)
# ----------------------------------------------------------------------------
export QOD_PG_HOST=pg.internal
export QOD_PG_PORT=5432
export QOD_PG_USER=qod                 # needs CREATEDB
export QOD_PG_PASSWORD='...'
export QOD_PG_DBNAME=qod

export QOD_DUCKLAKE_DATA_PATH=s3://ducklake/qod
export QOD_S3_ENDPOINT=rustfs.internal:9000
export QOD_S3_ACCESS_KEY_ID='...'
export QOD_S3_SECRET_ACCESS_KEY='...'
export QOD_S3_REGION=us-east-1
export QOD_S3_URL_STYLE=path           # path style for rustfs
export QOD_S3_USE_SSL=false            # true if rustfs is behind TLS

export QOD_ADMIN_PASSWORD='<strong admin password>'
export JAVA_OPTS=-Xmx2g                # manager heap; never more than 2g (section 2.2)

# One-time: the data bucket must exist (rustfs does not auto-create buckets)
aws s3 mb s3://ducklake --endpoint-url http://rustfs.internal:9000 || true

# ----------------------------------------------------------------------------
# 2. Boot the manager and verify
# ----------------------------------------------------------------------------
qod start
qod status                              # manager health, edge port, stored setup

# ----------------------------------------------------------------------------
# 3. Authenticate the CLI (prompts for QOD_ADMIN_PASSWORD)
# ----------------------------------------------------------------------------
qod auth login --username admin@localhost.local

# ----------------------------------------------------------------------------
# 4. Tenant + database (DuckLake data on rustfs, metastore from QOD_PG_*)
# ----------------------------------------------------------------------------
qod tenant create acme
qod database create --tenant acme --name sales --kind ducklake \
  --data-path s3://ducklake/acme_sales \
  --object-store s3_region=us-east-1 \
  --object-store s3_access_key_id="$QOD_S3_ACCESS_KEY_ID" \
  --object-store s3_secret_access_key="$QOD_S3_SECRET_ACCESS_KEY" \
  --object-store s3_endpoint="$QOD_S3_ENDPOINT" \
  --object-store s3_url_style=path
# The server composes the full name: acme_sales

# ----------------------------------------------------------------------------
# 5. Per-node budgets BEFORE the pool exists (section 3: nothing caps a node
#    by default). 3 dual nodes x 32GB = 96 GiB, leaving ~32 GiB headroom
#    for OS, manager, and page cache on a 128 GiB server.
# ----------------------------------------------------------------------------
qod database update --tenant acme --name acme_sales \
  --init-sql "SET memory_limit='32GB'; SET threads=8; SET temp_directory='/fastdisk/duckdb-tmp';"

# ----------------------------------------------------------------------------
# 6. The pool: 3 dual nodes (every node serves reads AND writes)
# ----------------------------------------------------------------------------
qod pool create --tenant acme --db acme_sales --pool main \
  --size 3 --dual 3

# ----------------------------------------------------------------------------
# 7. Verify: nodes healthy, SQL answers
# ----------------------------------------------------------------------------
qod pool list
qod sql --superuser --tenant acme --pool main "SELECT 1"
```

Notes:

- To pin the pool at exactly 3 nodes against any future autoscale change, add `--min-nodes 3 --max-nodes 3`.
- To grow read capacity later without touching the dual nodes: `qod pool scale --tenant acme --db acme_sales --pool main --target-size 5 --dual 3 --readonly 2`.
- With managed storage enabled (section 0.1), replace the `--data-path`/`--object-store` flags in step 4 with `--managed-storage`.

## Appendix B: roles and groups scripts

Run each script through the FlightSQL edge with `qod sql --file` (superuser or tenant-admin session). Group creation is the one step that lives in the CLI; everything else is SQL.

### B.1 Roles: read-only analyst, read-write engineer

```sql
-- roles.sql
-- Run: qod sql --superuser --tenant acme --pool main --file roles.sql

-- Read-only analytics over every table in the default schema.
CREATE ROLE analyst;
GRANT SELECT ON acme_sales.main.* TO ROLE analyst;

-- Read-write for pipeline engineers: full DML on all tables,
-- but DDL only on the staging table they own.
CREATE ROLE engineer;
GRANT SELECT ON acme_sales.main.* TO ROLE engineer;
GRANT INSERT ON acme_sales.main.* TO ROLE engineer;
GRANT UPDATE ON acme_sales.main.* TO ROLE engineer;
GRANT DELETE ON acme_sales.main.* TO ROLE engineer;
GRANT ALL    ON acme_sales.main.staging TO ROLE engineer;

-- Verify what each role holds.
SHOW GRANTS FOR ROLE analyst;
SHOW GRANTS FOR ROLE engineer;
```

### B.2 Groups: wire teams to roles and to the pool (database auth)

This variant is for a **database-auth configuration** (section 6.1): users authenticate with passwords stored in QoD, so the script creates the accounts itself and manages membership by hand. With an external IdP, use B.3 instead.

```bash
# Groups are created via the CLI (the SQL dialect manages membership, not creation)
qod group create --tenant acme --name analysts  --description "BI users"
qod group create --tenant acme --name engineers --description "Pipeline team"
```

```sql
-- groups.sql
-- Run: qod sql --superuser --tenant acme --pool main --file groups.sql

-- Attach the roles from B.1 to the teams.
GRANT ROLE analyst  TO GROUP analysts;
GRANT ROLE engineer TO GROUP engineers;

-- Pool access is granted to the group once; every member inherits it.
-- Without this the members cannot reach the pool at all (section 4.4).
GRANT CONNECT ON POOL main TO GROUP analysts;
GRANT CONNECT ON POOL main TO GROUP engineers;

-- Users: created with a temporary password they must change at first login.
-- ROLES qod_no_tables keeps the role defaults (qod_all_tables) off: access
-- comes only through the team group.
CREATE USER alice PASSWORD 'Temp123!' ROLES qod_no_tables GROUPS analysts;
ALTER USER alice REQUIRE PASSWORD CHANGE;

CREATE USER bob PASSWORD 'Temp456!' ROLES qod_no_tables GROUPS engineers;
ALTER USER bob REQUIRE PASSWORD CHANGE;

-- Verify the flattened effective grants (direct + via groups).
SHOW GRANTS FOR USER alice;
SHOW GRANTS FOR USER bob;
```

Day-2 membership changes stay in SQL: `ALTER GROUP analysts ADD USER carol;`, `ALTER GROUP analysts DROP USER alice;`, `REVOKE ROLE analyst FROM GROUP analysts;`.

### B.3 Groups with an external IdP (SSO + SCIM)

With an external IdP (Keycloak, Entra ID, Google, Okta), identity moves to the IdP while **authorization stays local**: roles, table grants, and pool access are still the QoD objects from B.1. What changes is where users and group memberships come from.

Step 1: point the tenant's login at the IdP (section 6.3):

```bash
qod tenant set-auth acme --auth-provider keycloak \
  --auth-config issuerUrl=https://idp.example.com/realms/acme \
  --auth-config clientId=qod-acme \
  --client-secret-prompt
```

Step 2: enable the matching FlightSQL provider so SQL clients can present IdP bearer tokens (section 6.2), and restart the manager:

```bash
export QOD_AUTH_KEYCLOAK_ENABLED=true
export QOD_AUTH_KEYCLOAK_BASE_URL=https://idp.example.com
export QOD_AUTH_KEYCLOAK_REALM=acme
export QOD_AUTH_KEYCLOAK_CLIENT_ID=qod-acme
export QOD_AUTH_KEYCLOAK_CLIENT_SECRET=...
```

Step 3: let the IdP provision users and groups over SCIM (section 6.4). Mint a dedicated token for the connector and point it at the tenant's SCIM base URL:

```bash
qod auth pat create --name scim-connector
# IdP SCIM settings: base URL https://<manager>/api/scim/v2/acme
#                    auth      Bearer <the qod_pat_... token printed once above>
```

The IdP now creates the accounts (no passwords needed; users sign in through SSO), creates the groups (`analysts`, `engineers` by their SCIM displayName), and keeps memberships in sync as people join and leave teams. Unlike a user created through REST, the CLI or SQL, a SCIM-provisioned user gets no default `qod_all_tables` / `qod_all_pools` memberships: it reaches only what its groups grant.

Step 4: attach the local authorization to the IdP-managed groups. Same SQL as B.2, minus everything the IdP now owns:

```sql
-- groups-idp.sql
-- Run: qod sql --superuser --tenant acme --pool main --file groups-idp.sql
-- No CREATE USER, no ALTER GROUP ... ADD USER: the SCIM connector owns those.

GRANT ROLE analyst  TO GROUP analysts;
GRANT ROLE engineer TO GROUP engineers;

GRANT CONNECT ON POOL main TO GROUP analysts;
GRANT CONNECT ON POOL main TO GROUP engineers;

-- Verify against a provisioned account (IdP usernames are typically emails).
SHOW GRANTS FOR USER "alice@example.com";
```

Rules of the road in this configuration:

- **Do not manage membership by hand** (`ALTER GROUP ... ADD USER`): the SCIM connector is the owner and the next sync would fight your edits. Change team membership in the IdP.
- There is no just-in-time provisioning: an SSO login without a matching provisioned account in that tenant gets `403 not_provisioned` (an account of another tenant or a superuser account does not count). The SCIM sync (or a pre-created user row) must exist first.
- Deactivating a user in the IdP propagates through SCIM and cuts both the UI login and the FlightSQL handshake.
- BI tools that cannot do SSO natively get a bearer token from the browser token page (`/api/auth/sql-token/start`, section 6.2).

## Appendix C: sizing validation and known limitations

### C.1 Sizing validation

Size nodes with DuckDB's published guidance (1 to 4 GB of memory per thread, 3 to 4 GB per thread for join-heavy workloads), then validate on the actual server with the shipped load tester before going live:

```bash
./scripts/bench/tpch-load-test/tpch-load-test.py --tenant acme --pool bi --workers 24 --iterations 50
```

It reports throughput, success rate, and p50/p95/p99 latency. For a stress run, use 64 workers x 500 iterations. Watch the per-node DuckDB memory and spill gauges on the Grafana dashboard (section 8) while it runs: sustained spilling means the node's `memory_limit` is undersized for the workload.

### C.2 Known limitations to plan around

- **No global statement timeout.** A runaway query is not cut off by the gateway. Mitigate with per-node memory limits, `statement/kill` + `node/restart` for incidents, and `stmtTimeoutMs`-scoped PATs for agent workloads.
- **No cross-node query fan-out**: one statement, one node.
- Local backend caps: max 50 child nodes (`QOD_MAX_NODES_TOTAL`), node ports from 21900 to 22500.
- The manager runs as a single process in this deployment mode; nodes keep serving in-flight work if it restarts, and reconcile respawns state on the next boot.

## Secure in production

- [ ] Delete `QOD_ADMIN_PASSWORD` from `/etc/qod/qod.env` once the first boot has seeded the admins (step 4 of [section 0.3](#03-run-the-manager-under-systemd)), and rotate both default admin names, `admin@localhost.local` and `admin`, which share that password (`qod auth change-password --username <name>`).
- [ ] Make `QOD_PG_USER` a non-superuser role that holds `CREATEDB` only: every database without its own login, and every node that serves one, uses this login.
- [ ] Keep TLS on the FlightSQL edge (`PROXY_TLS_ENABLED`, `true` by default) and replace the self-signed certificate with a CA-signed one through `PROXY_TLS_CERT_CHAIN` and `PROXY_TLS_PRIVATE_KEY` (see [TLS](./tls.md#use-a-ca-signed-certificate)).
- [ ] Put a TLS-terminating reverse proxy in front of `:20900` (the REST port speaks plain HTTP), set `QOD_PUBLIC_BASE_URL` (password reset links) and `QOD_MGMT_PUBLIC_BASE_URL` (the SSO redirect URI) to its `https://` origin, and set `QOD_SESSION_COOKIE_SECURE=true` if the proxy does not send `X-Forwarded-Proto`.
- [ ] Keep the native front door on loopback (`QOD_QUACK_HOST=127.0.0.1`) or turn its TLS on (`QOD_QUACK_TLS_ENABLED=true`): it speaks plain HTTP by default and listens on every interface.
- [ ] Block the node port range (21900 to 22500) at the host firewall: nodes listen on every interface, and only the manager, on the same host, calls them.
- [ ] With every data path on rustfs and `QOD_TENANT_FILES_ROOT` unset, set `QOD_NODE_ALLOW_LOCAL_FILES=false`: nodes then open no local file for anyone, from their next start (boot refuses it together with `QOD_TENANT_FILES_ROOT`).
- [ ] Protect the Postgres backups and replicas like the secrets they hold, or pin `QOD_SESSION_JWT_SECRET` and `QOD_NODE_KEY_SECRET` (at least 32 characters) from an external secret store: unset, both are generated and stored in the control-plane database, where a read-only copy can forge a superuser session or a node session handle.

See [Security hardening](./hardening.md#recommended-posture-for-untrusted-tenants) for the controls to add before tenants you do not fully trust connect.

## Related pages

- [Local deployment](deploy-local.md): how the local backend spawns and supervises nodes.
- [Tenants and databases](tenants-databases.md), [Pools and cohorts](pools-cohorts.md), [Autoscaling](autoscaling.md).
- [RBAC administration](rbac-admin.md) and the [RBAC model](rbac-model.md).
- [Authentication providers](auth-providers.md), [OAuth server setup](oauth-server-setup.md), [SCIM provisioning](scim-provisioning.md).
- [Observability](observability.md), [Managed storage](managed-storage.md), [TLS](tls.md), [Hardening](hardening.md).
