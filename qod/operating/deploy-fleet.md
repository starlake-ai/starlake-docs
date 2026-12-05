---
id: deploy-fleet
title: "Fleet deployment: nodes on your own servers, no Kubernetes"
sidebar_label: Fleet (bare servers)
description: "Run DuckDB nodes across many Linux or Apple Silicon macOS servers, or Docker containers, without Kubernetes: servers join with qod fleet join, the manager schedules one node per server from a shared fleet."
keywords: ["duckdb cluster", "bare metal", "fleet", "qod fleet join", "systemd", "launchd", "docker", "no kubernetes", "duckdb deployment"]
---

Audience: platform engineer or DBA who has several servers (VMs or physical hosts) but no Kubernetes cluster.
Scenario: one or more managers, a shared PostgreSQL, a shared object store, and a pool of Linux or Apple Silicon macOS servers that each run one DuckDB node.

```bash
# Manager (one host, or several under HA)
uv tool install qod            # or: pip install qod
export QOD_RUNTIME_TYPE=fleet
export QOD_FLEET_JOIN_TOKEN="$(openssl rand -hex 32)"   # keep it: every server needs it
qod start

# Every server that should run a node (Linux or Apple Silicon macOS)
uv tool install qod            # or: pip install qod
export QOD_FLEET_JOIN_TOKEN=<the same token>
qod fleet join --manager https://mgr.internal [--advertise-host 10.0.3.17 ] [--name srv-07]
```

The rest of this page explains each line: what the manager needs, how to run `qod fleet join` as a service, how nodes are scheduled, what happens when a server goes down, and the security rules that come with a shared join token.

## When to choose fleet

QoD has three runtimes. They differ only in where the DuckDB nodes run; tenants, pools, RBAC, routing and every client connection string are identical.

| Runtime | `QOD_RUNTIME_TYPE` | Nodes run | Choose it when |
|---|---|---|---|
| Local | `local` (default) | Child processes of the manager, on the manager host | One server is enough. See [Single-server production deployment](deploy-single-server.md). |
| Fleet | `fleet` | One node per joined server, started by `qod fleet join` | You have several servers and no Kubernetes, or you want each node on dedicated hardware. |
| Kubernetes | `kubernetes` | One pod per node, created through the Kubernetes API | You already run a cluster. See [Kubernetes deployment](deploy-kubernetes.md). |

A fleet is a set of servers that joined by running `qod fleet join`. Joining means the server will run a quack node: each server runs **exactly one** node, and the manager decides which pool it serves. Servers are shared by every pool of every tenant; the manager hands a free server to whichever pool needs a node.

```diagram
title: QoD fleet runtime, one node per server
zones:
  server1: {label: Server 1}
  server2: {label: Servers 2 to N}
nodes:
  clients: {label: SQL clients, kind: client, detail: "JDBC, ADBC, BI tools, DuckDB"}
  browser: {label: Browser, kind: browser, detail: admin UI}
  proxy: {label: TLS proxy or load balancer, kind: balancer, detail: in front of the REST port}
  manager: {label: QoD manager, kind: server, accent: true, detail: ["edge: auth, routing", "control plane, admin UI"]}
  join1: {label: qod fleet join, kind: service, in: server1}
  node1: {label: qod-node, kind: server, accent: true, in: server1, detail: ":21900"}
  join2: {label: qod fleet join, kind: service, in: server2}
  node2: {label: qod-node, kind: server, accent: true, in: server2, detail: ":21900"}
  pg: {label: PostgreSQL, kind: database, detail: [control plane, DuckLake metastores]}
  s3: {label: Object storage, kind: bucket, detail: parquet data files}
edges:
  - "clients -> manager: 31338, 9494 FlightSQL and Quack"
  - browser -> proxy
  - "proxy -> manager: 20900 REST and UI"
  - "proxy <-> join1: heartbeat, assignment in the reply"
  - proxy <-> join2
  - "join1 -> node1: starts, stops"
  - join2 -> node2
  - "manager <-> node1: 21900, 20901 statements, verdicts"
  - manager <-> node2
  - "manager -> pg: control-plane state"
  - "node1 -> pg: DuckLake catalog"
  - node2 -> pg
  - "node1 -> s3: parquet read and write"
  - node2 -> s3
```

The manager never starts a process on a server. Each `qod fleet join` connects out to the manager, and its heartbeat carries the assignment back. After that, statements flow directly between the manager and the node.

## Prerequisites

- **Linux or Apple Silicon macOS servers, or Docker containers.** `qod fleet join` is not available on Windows yet, and an Intel Mac refuses it: run the worker container there. To run servers (and the manager) as containers, see [Run servers as Docker containers](#run-servers-as-docker-containers).
- **The `qod` CLI on every server** (`pip install qod`, or run it through `uvx qod fleet join ...`). The node runs `qod-node`, QoD's own executable, which the qod wheel bundles; the join process installs it in its cache beside the pinned `libduckdb` on first start. Pass `--qod-node-bin /path/to/qod-node` to use another build. The join process refuses (exit 2) a binary built for another node protocol, so upgrade `qod` on every server together with the manager.
- **Shared object storage for every DuckLake data path.** A node can land on any server, so every database's `dataPath` must be an object-store URL (`s3://...`, `gs://...`, `az://...`) reachable from all servers. A local path would only exist on one of them. [Managed storage](managed-storage.md) satisfies this by construction. The servers need no storage keys of their own: the manager sends its default store's keys with each assignment (see [Object-store keys come from the manager](#object-store-keys-come-from-the-manager)).
- **The metastore PostgreSQL reachable from every server.** Nodes attach their DuckLake catalog directly, so each server must reach the Postgres host and port of every database it may serve.
- **A private network between managers and servers** (VPC, VLAN, WireGuard). The manager talks to nodes over plain HTTP; see [Security](#security).
- **An HTTPS URL for the manager's REST port.** The join process refuses a plain `http://` manager URL, because each assignment it receives carries database credentials. Put a TLS-terminating reverse proxy or load balancer in front of `:20900` (you need one under HA anyway), and list it in `QOD_FLEET_TRUSTED_PROXIES` so [join approval](#join-approval) sees each server's real address. Point `--manager` at that proxy (`https://mgr.internal`), never `https://` at `:20900` itself: the REST port speaks plain HTTP, and `qod fleet join` stops with a hint on that mismatch. `--insecure` accepts an `http://` URL such as `http://mgr.internal:20900`; reserve it for tests on a trusted network.

## Configure the manager

Set `QOD_RUNTIME_TYPE=fleet`, a join token and this manager's internal URL. Everything else has a working default.

| Key | Env var | Default | Meaning |
|---|---|---|---|
| `quack-on-demand.runtimeType` | `QOD_RUNTIME_TYPE` | `local` | Set to `fleet`. |
| `quack-on-demand.fleet.joinToken` | `QOD_FLEET_JOIN_TOKEN` | (none) | Shared secret every fleet heartbeat carries. Required: the manager refuses to boot in fleet mode without it. |
| `quack-on-demand.nodeAuthz.internalUrl` | `QOD_INTERNAL_URL` | (none in fleet mode) | This manager's own plain `http://` address on the servers' private network, which nodes call for their authorization verdicts. It names the verdict listener's port, the REST port plus one unless `QOD_INTERNAL_PORT` sets another (`http://10.0.3.2:20901`); a URL naming the REST port is refused at boot. Required: the manager refuses to boot in fleet mode without it. Under HA, one per replica, never a load balancer: each node calls the replica that minted its session handle. Boot prints `node decide URL: <url>`. |
| `quack-on-demand.fleet.heartbeatSec` | `QOD_FLEET_HEARTBEAT_SEC` | `5` | Heartbeat interval. The manager returns it in every reply, so every server follows this one setting. |
| `quack-on-demand.fleet.heartbeatTimeoutSec` | `QOD_FLEET_HEARTBEAT_TIMEOUT_SEC` | `30` | Silence beyond this marks a server `unreachable`. Must be greater than `heartbeatSec`. |
| `quack-on-demand.fleet.reassignAfterSec` | `QOD_FLEET_REASSIGN_AFTER_SEC` | `600` | Silence beyond this marks a server `dead` and moves its node to a free server. `0` moves it as soon as the server is unreachable, `-1` never moves it. Otherwise must be at least `heartbeatTimeoutSec`. |
| `quack-on-demand.fleet.startupTimeoutSec` | `QOD_FLEET_STARTUP_TIMEOUT_SEC` | `120` | How long the manager waits for a server to report its new node running before giving the server back. |
| `quack-on-demand.fleet.stopTimeoutSec` | `QOD_FLEET_STOP_TIMEOUT_SEC` | `60` | How long the manager waits for a server to report a node stopped. A stop never fails: an unreachable server stops its node on its next heartbeat. |
| `quack-on-demand.fleet.ephemeral` | `QOD_FLEET_EPHEMERAL` | `fleet` | Where maintenance and branch-merge nodes run: `fleet` claims a server, `local` runs them on the manager host. See [Ephemeral nodes](#ephemeral-nodes). |
| `quack-on-demand.fleet.autoApprove` | `QOD_FLEET_AUTO_APPROVE` | `0.0.0.0/0,::/0` | Comma-separated CIDRs. A server whose heartbeat comes from one of them is approved as it joins; any other waits for `qod fleet approve`. Empty approves no one automatically. See [Join approval](#join-approval). |
| `quack-on-demand.fleet.trustedProxies` | `QOD_FLEET_TRUSTED_PROXIES` | (none) | Comma-separated CIDRs of the proxies and load balancers in front of the manager. Only their `X-Forwarded-For` header is believed when resolving a heartbeat's address. |
| `quack-on-demand.fleet.nodePgHost` | `QOD_FLEET_NODE_PG_HOST` | (none) | Address servers dial for the managed Postgres when it differs from the manager's own, for example when the manager reaches it by a container-only name. Replaces `pgHost` in the assignments of databases on the default metastore only. |
| `quack-on-demand.fleet.nodePgPort` | `QOD_FLEET_NODE_PG_PORT` | (none) | Port servers dial for the managed Postgres. Replaces `pgPort` only where it equals the default metastore's port. |
| `quack-on-demand.fleet.nodeS3Endpoint` | `QOD_FLEET_NODE_S3_ENDPOINT` | (none) | S3 endpoint (`host[:port]`) servers dial for the manager's default store when it differs from the manager's own `QOD_S3_ENDPOINT`. Replaces `QOD_S3_ENDPOINT` in the store settings of assignments only, for nodes whose database has no store of its own. |

Invalid combinations (a timeout not above the heartbeat, an unknown `ephemeral` value, a malformed CIDR) are refused at boot with a message naming the key.

The usual production settings still apply: point `QOD_PG_*` at your control-plane Postgres, and follow [Hardening](hardening.md). Under HA, set `QOD_NODE_KEY_SECRET` (at least 32 characters) to the same value on every replica, or leave it unset on all: each node's key derives from it, or from the value the first boot stored in the control plane. See the [Configuration reference](/qod/reference/configuration) for every key.

### Run the manager under systemd (Linux)

On the manager host, follow [Run the manager under systemd](deploy-single-server.md#03-run-the-manager-under-systemd). The account, the install, the root-only environment file, the unit, and the reasons for each of its settings are the same in fleet mode. Only the environment changes: add the fleet settings to `/etc/qod/qod.env`, in the format systemd reads (no `export`, and no comment after a value).

```ini
QOD_RUNTIME_TYPE=fleet
QOD_FLEET_JOIN_TOKEN=<the join token>
QOD_INTERNAL_URL=http://10.0.3.2:20901
QOD_FLEET_AUTO_APPROVE=10.0.3.0/24
QOD_FLEET_TRUSTED_PROXIES=10.0.3.1/32
```

The first three are required. The last two are the production settings from the [checklist](#secure-in-production). `QOD_DUCKLAKE_DATA_PATH` must be an object-store URL that every server can reach. The store's keys (`QOD_S3_*`, `QOD_AZURE_*` or `QOD_GCS_*`) go in this file too, on the manager only: it sends them to each node in its assignment.

Two things differ from a single-server deployment:

- **The node has no unit of its own.** The manager assigns each server its pool and credentials through `qod fleet join`, which starts, restarts, and stops the node to match. The only unit a server needs is the one in [Run `qod fleet join` under systemd](#run-qod-fleet-join-under-systemd-linux).
- **Restarting the manager does not stop the nodes.** Client sessions going through that manager drop, but each `qod fleet join` keeps its node running and retries its heartbeat until the manager is back.

As on a single server, stop the manager with `systemctl stop qod-manager`, not `qod stop`: with `Restart=always`, systemd starts it again 5 seconds later.

## Join a server

On each server, run `qod fleet join` with the manager URL and the join token. Pass the token through the environment, never with `--join-token`: a command-line argument is visible to every local user in `ps`.

```bash
export QOD_FLEET_JOIN_TOKEN=<the join token>
qod fleet join --manager https://mgr.internal [--advertise-host 10.0.3.17] [--name srv-07]
```

`qod fleet join` keeps running: it heartbeats the manager and runs the node the manager assigns, so run it as a service (below).

The first heartbeat is the join. The server appears in `qod fleet servers` a few seconds later. With the default settings it is approved at once and becomes eligible for the next node the manager needs to place; when you restrict [join approval](#join-approval), a server from outside the allowed networks waits for `qod fleet approve` instead.

| Flag | Default | Meaning |
|---|---|---|
| `--manager` | env `QOD_MANAGER_URL` | Manager base URL: the TLS proxy in front of the REST port, `https://host`. `http://host:20900` needs `--insecure`. Required. |
| `--join-token` | env `QOD_FLEET_JOIN_TOKEN` | The fleet join token. Prefer the environment variable. |
| `--name` | env `QOD_FLEET_NAME`, else the hostname | Server identity. Must be unique in the fleet. |
| `--advertise-host` | env `QOD_FLEET_ADVERTISE_HOST`, else the first non-loopback IPv4 | Address the manager dials to reach the node. Set it explicitly on hosts with more than one network interface. |
| `--bind-host` | env `QOD_FLEET_BIND_HOST`, else the advertise host | Interface the node listens on. `0.0.0.0` listens on every interface. |
| `--node-port` | env `QOD_FLEET_NODE_PORT`, else `21900` | Port the node listens on. |
| `--qod-node-bin` | env `QOD_NODE_BIN`, else the one qod bundles, installed in the qod cache | `qod-node` executable the node runs. It must speak the manager's node protocol. |
| `--spawn-script` | env `QOD_SPAWN_SCRIPT`, else the one qod bundles, copied into the qod cache | A pre-installed `spawn-quack-node.sh` the node starts through. |
| `--label` | env `QOD_FLEET_LABELS` (comma-separated), used only when no `--label` is given | A server label `key=value`, repeatable. A [cohort](#place-nodes-with-server-labels)'s `nodeSelector` places nodes on servers carrying its labels. |
| `--spill-dir` | env `QOD_FLEET_SPILL_DIR`, else none | This server's own spill directory. At start, the join process removes the spill folders a node of an earlier run left there. Only for a directory no other server shares. |
| `--state-dir` | the qod cache | Where the node pidfile and the last heartbeat record (`heartbeat.json`) live. |
| `--insecure` | off | Accept a plain `http://` manager URL. |

**Pick the advertise host deliberately.** On a host with a management interface and a data interface, the default guess can pick the wrong one, silently. The join process logs its choice at start (`advertise host 10.0.3.17 ... override with --advertise-host / --bind-host if this is not the data interface`); check that line, or always pass `--advertise-host`. Because `--bind-host` defaults to the advertise host, the node never listens on the management interface by accident.

The join process restarts its node itself when it crashes, backing off from 5 seconds to 5 minutes between attempts; the manager only sees the state reports. A node crash is never a scheduling event.

### Join approval

A server takes nodes only once it is approved, and a node's assignment is what carries database credentials. Approval therefore decides which machines ever see a credential.

`QOD_FLEET_AUTO_APPROVE` lists the networks trusted to join on their own, as comma-separated CIDRs:

- The default, `0.0.0.0/0,::/0`, approves every address, so the join token alone is enough. The manager logs a WARN at boot while the list is open like this.
- A narrower list, for example `10.0.3.0/24`, approves servers from that range as they join. A server from any other address joins as **pending**: it heartbeats and shows up in `qod fleet servers` and on the Servers page, but it never receives a node. Its `qod fleet join` process logs `waiting for approval` with a hint.
- An empty value approves no one automatically: every new server needs an admin.

Approve or refuse a pending server after checking where it came from:

```bash
qod fleet servers              # approval, sourceAddr, approvedSource, approvedBy, approvedAt
qod fleet approve srv-07       # let it take nodes
qod fleet remove srv-07        # refuse it, then stop its join process (otherwise it re-joins as pending)
```

`qod fleet approve` answers `409 source_unknown` while the server's source address is unknown (see the proxy notes below); approve it after a heartbeat with a known source.

The rules:

- The address judged is the one the heartbeat connection comes from, never the `--advertise-host` the join process reports.
- Widening the list approves waiting servers on their next heartbeat; narrowing it never evicts an approved server (drain and remove do that).
- Approval is kept across join-process restarts, drain and undrain. `qod fleet remove` forgets it, and a server that re-joins is judged again.
- Servers that were in the fleet before join approval existed stay approved (`approvedBy: upgrade`).

#### Approval is bound to the address it was given to

An approval belongs to the machine it was granted to, identified by the source address its heartbeats came from (`approvedSource` in `qod fleet servers`). Name, advertised host and port are what the join process reports, so they alone prove nothing: without the binding, anyone holding the join token could copy an approved server's name, host and port and receive its credentials.

- **Binding.** An automatic approval binds the address it was judged from. `qod fleet approve` binds the address of the server's latest heartbeat, the one `qod fleet servers` shows as `sourceAddr`: check it before approving.
- **A heartbeat from another address is refused** with `409 source_change_refused` and changes nothing: the server keeps its approval, its node and its binding, and the other machine gets no assignment. Two exceptions:
  - the new address is inside `QOD_FLEET_AUTO_APPROVE`: the approval moves to it (a move within networks you already trust);
  - the server is drained and runs no node: its approval is reset and the new address is judged like a new join.
- **Servers approved before binding existed** (`approvedBy: upgrade`) have no bound address yet. Their first heartbeat binds it, but only from an address inside `QOD_FLEET_AUTO_APPROVE`. From anywhere else the heartbeat is refused with `409 approval_unbound`. With the default open list every server binds on its next heartbeat and nothing changes; with a narrowed list, re-approve each server outside it once (below).
- **The node keeps running on a refused server** (the join process never stops it on a `409`), but the manager stops routing to it and, after `reassignAfterSec`, moves its slot to another server.

To move an approved server to a new address, or to clear `source_change_refused` / `approval_unbound` on a legitimate server:

```bash
qod fleet drain srv-07       # its node moves off; the next heartbeat from the new address resets approval
qod fleet servers            # wait until srv-07 shows approval: pending, and check sourceAddr
qod fleet approve srv-07     # binds the new address
qod fleet undrain srv-07     # schedulable again
```

Skip the approve step when the new address is inside `QOD_FLEET_AUTO_APPROVE`: it is approved again on its own. Forgetting the undrain leaves an approved server that never receives a node.

The binding is by IP address, with the limits that implies: machines behind the same NAT or the same unlisted proxy share one source address, and a server whose address changes (DHCP, or a dual-stack host that switches between IPv4 and IPv6) is refused until it is drained and approved again.

**Behind a proxy, set `QOD_FLEET_TRUSTED_PROXIES`.** When servers reach the manager through a proxy or load balancer, the connection comes from that intermediary, not from the server. That covers two common setups: a TLS-terminating proxy in front of `:20900` (the manager's REST port has no TLS of its own) and the load balancer in front of HA replicas. Without the setting, every server appears to come from the proxy, so the list approves all of them (proxy inside a listed range) or none of them. Set `QOD_FLEET_TRUSTED_PROXIES` to the proxy's addresses, on every manager replica; their `X-Forwarded-For` header is then believed, read from the right and skipping trusted hops. When servers connect straight to the manager's own `host:20900`, leave it empty.

- Never list a range that contains untrusted clients: a client inside it could choose its own address.
- A missing or malformed `X-Forwarded-For` behind a trusted proxy leaves the address unknown. An unknown address is never approved automatically, and `qod fleet approve` refuses it (`409 source_unknown`), so a proxy that does not send the header keeps its servers pending. Entries that carry a port (`10.0.3.17:51234`) count as malformed. A heartbeat with several `X-Forwarded-For` header lines fails with `400`. Configure the proxy to send one header line of plain addresses, appending to any value it received.

### Run `qod fleet join` under systemd (Linux)

`/etc/systemd/system/qod-fleet-join.service`:

```ini
[Unit]
Description=QoD fleet join
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=0

[Service]
ExecStart=/usr/local/bin/qod fleet join --manager https://mgr.internal --advertise-host 10.0.3.17 --name %H
Environment=QOD_FLEET_JOIN_TOKEN=<the join token>
Restart=always
RestartSec=5
KillMode=control-group

[Install]
WantedBy=multi-user.target
```

```bash
sudo chmod 600 /etc/systemd/system/qod-fleet-join.service   # the token is in it
sudo systemctl daemon-reload
sudo systemctl enable --now qod-fleet-join
journalctl -u qod-fleet-join -f
```

`KillMode=control-group` makes `systemctl stop` take the node down with the join process. If the join process itself is killed hard, the next start finds the orphaned node through the pidfile in its state directory and stops it before doing anything else.

### Run `qod fleet join` under launchd (macOS)

`/Library/LaunchDaemons/ai.starlake.qod-fleet-join.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>ai.starlake.qod-fleet-join</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/local/bin/qod</string>
    <string>fleet</string>
    <string>join</string>
    <string>--manager</string><string>https://mgr.internal</string>
    <string>--advertise-host</string><string>10.0.3.18</string>
    <string>--name</string><string>mac-01</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>QOD_FLEET_JOIN_TOKEN</key><string>the join token</string>
  </dict>
  <key>KeepAlive</key><true/>
  <key>RunAtLoad</key><true/>
</dict>
</plist>
```

```bash
sudo chmod 600 /Library/LaunchDaemons/ai.starlake.qod-fleet-join.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/ai.starlake.qod-fleet-join.plist
```

### What the node inherits from the join process

The node does not inherit the join process's whole environment: the join process holds the join token, and a node runs tenant SQL. It receives only `PATH`, `HOME`, `TMPDIR`, `LANG`, `LC_ALL`, `TZ`, `USER`, `LOGNAME`, `SHELL`, the proxy variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` and their lowercase forms) and the metastore connection settings below, plus the assignment the manager sends. The assignment's secrets (the database credentials, the default store's keys, the node token, the node's authorization key `QOD_NODE_AUTHZ_KEY`, and the tenant's init SQL with its trust) reach the node as files of a private directory the node deletes after reading, never as environment variables.

Metastore connection settings that a server needs go on the join process's unit and are passed through:

| Variable | Set it when |
|---|---|
| `PG_ADMIN_DB` | The database `CREATE DATABASE` runs from is not `postgres`. |
| `PGSSLMODE`, `PGSSLROOTCERT`, `PGSSLCERT`, `PGSSLKEY` | The metastore Postgres is reached over TLS. |
| `PGCONNECT_TIMEOUT` | The metastore is slow to accept connections. |
| `SSL_CERT_FILE` | A custom CA bundle is needed for outbound TLS. |

Anything else exported on the join process never reaches a node.

### Object-store keys come from the manager

A fleet server holds no storage keys. For a node whose database has no store of its own (no `objectStore` keys, so it signs with the manager's default store), each heartbeat reply's assignment carries the manager's store, read from the manager's own environment:

| Assignment field | Holds | Reaches the node as |
|---|---|---|
| `storeSecrets` | The non-empty `QOD_S3_ACCESS_KEY_ID`, `QOD_S3_SECRET_ACCESS_KEY`, `QOD_AZURE_CONNECTION_STRING`, `QOD_GCS_KEY_ID` and `QOD_GCS_SECRET` | Secret files of its private directory, like the database credentials |
| `storeEnv` | The non-empty `QOD_S3_ENDPOINT`, `QOD_S3_REGION`, `QOD_S3_URL_STYLE`, `QOD_S3_USE_SSL`, `QOD_AZURE_ACCOUNT_NAME` and `QOD_AZURE_CREDENTIAL_CHAIN`, with `QOD_FLEET_NODE_S3_ENDPOINT` in place of `QOD_S3_ENDPOINT` when it is set | Environment variables laid over the node's environment |

A node whose database has a store of its own gets neither: it signs with that database's keys only, never the manager's.

- **`qod fleet join` reads none of them from its own environment.** It ignores every `QOD_S3_*`, `QOD_AZURE_*` and `QOD_GCS_*` it holds and prints one WARN at start naming them (never their values): remove them from the server's unit, plist or container.
- **Servers that reach the store at another address than the manager** (a compose service name the servers cannot resolve, a different network path) need `QOD_FLEET_NODE_S3_ENDPOINT` on the manager, set to the address the servers dial.
- **An Azure data path can sign with the server's own identity** when the manager sets `QOD_AZURE_CREDENTIAL_CHAIN` (and `QOD_AZURE_ACCOUNT_NAME`, required for an `az://<container>/` path) and holds no `QOD_AZURE_CONNECTION_STRING`. A node gets none of the server's `AZURE_*` variables, so only `managed_identity` (an Azure VM's IMDS, with its system-assigned identity or its only user-assigned one; not Azure Arc) or `cli` (the join user's own `az` login, which runs `az` for every statement: development only) can sign there. Each server signs with its own identity, which needs the storage role.
- **Every HA replica must hold the same `QOD_S3_*` and `QOD_AZURE_*`.** The keys are not stored in the control plane: whichever replica answers a heartbeat sends its own environment's values. The manager's DuckLake initializer needs them on every replica already.
- **A rotated key reaches a node at its next start.** A server receives the new values on its next heartbeat, but a running node keeps the secret it started with until it restarts, as on Kubernetes. Restart the pools' nodes after rotating.
- **The keys ride the heartbeat reply**, like the node token and the node key, so the [private network and HTTPS rules](#security) apply to them too.

The server and the manager must run the same release: a server on an earlier release does not read these fields, and a server of this release takes no store keys from an earlier manager. See [Upgrading from 0.14.1 to 0.14.2](../upgrading/to-0-14.md#from-0141-to-0142).

## Run servers as Docker containers

The manager and the servers can all be containers, from the same image. `starlakeai/quack-on-demand` runs the manager by default and a fleet server with the `worker` argument: `qod fleet join` as a non-root user, with `qod-node`, its `libduckdb` and every DuckDB extension a node loads, so a server needs no outbound network. Each server is one container, at the manager's version:

```bash
docker run -d --name qod-worker --restart unless-stopped --stop-timeout 70 \
  -p 21900:21900 \
  -e QOD_MANAGER_URL=https://mgr.internal \
  -e QOD_FLEET_JOIN_TOKEN=<the join token> \
  -e QOD_FLEET_NAME=srv-07 \
  -e QOD_FLEET_ADVERTISE_HOST=10.0.3.17 \
  -e QOD_FLEET_NODE_PORT=21900 \
  starlakeai/quack-on-demand:latest worker
```

`starlakeai/quack-on-demand-worker` is a deprecated alias of the same image in its worker role, published for two releases after 0.14.2. In Docker Compose, use the image with `command: [worker]`.

| Variable | Required | Meaning |
|---|---|---|
| `QOD_MANAGER_URL` | yes | Manager base URL. |
| `QOD_FLEET_JOIN_TOKEN` | yes | The fleet join token. |
| `QOD_FLEET_NAME` | yes | A stable server name. A container's hostname is its id and changes on every recreate, so without a fixed name each recreate would join as a new server. |
| `QOD_FLEET_ADVERTISE_HOST` | yes | The **host's** address the manager can dial. The container's own address is a bridge address no other host can reach. |
| `QOD_FLEET_NODE_PORT` | no (`21900`) | The node port, published with the same number on both sides. |
| `QOD_FLEET_INSECURE` | no | `true` accepts a plain `http://` manager URL. Same caveat as `--insecure`. |
| `QOD_FLEET_SPILL_DIR` | no | The server's own spill directory (`/duckdb-tmp`), swept at start. See **Spill** below. |
| `QOD_FLEET_LABELS` | no | The server's labels, `key=value,key2=value2`. See [Place nodes with server labels](#place-nodes-with-server-labels). |

No storage keys: the manager sends them in each assignment, and the worker ignores any `QOD_S3_*`, `QOD_AZURE_*` or `QOD_GCS_*` it is given, with a WARN (see [Object-store keys come from the manager](#object-store-keys-come-from-the-manager)).

The container stays in the foreground under `tini`; `docker stop` stops the node before the join process exits, which takes up to 60 seconds, hence `--stop-timeout 70`.

**Healthchecks.** The image has no `curl`. `qod healthcheck worker` exits 0 while `qod fleet join` runs and keeps heartbeating, whatever the manager answers (a manager that is down or hung leaves its workers healthy, as restarting them would only stop their nodes); `qod healthcheck manager` exits 0 when the manager's `/ready` answers 200. Give each a `timeout:` (5 seconds): without one, Docker waits 30 seconds per try.

```yaml
healthcheck: { test: [CMD, qod, healthcheck, worker], interval: 15s, timeout: 5s, retries: 4 }
```

**Spill.** A node spills to `/duckdb-tmp` when that directory is writable, so mount a fast disk there, one folder per server. Set `QOD_FLEET_SPILL_DIR=/duckdb-tmp` and `qod fleet join` removes, at start, the spill folders a node of an earlier run left there: a node killed with its container leaves its folder behind. Never set it on a folder several servers share.

**Publish the node port with the same number inside and out.** The node binds the port it advertises, so `-p 21901:21901 -e QOD_FLEET_NODE_PORT=21901` works and `-p 21901:21900` does not. Several worker containers on one host each take their own port.

**Capacity follows the container's limits.** The server reports the smaller of the host's resources and the container's cgroup limits (v1 or v2), so `docker run --memory 8g --cpus 4` reports 8 GiB and 4 CPUs, and a pool asking for `--memory 16Gi` is never placed there.

**The manager as a container.** Run `starlakeai/quack-on-demand` with `QOD_RUNTIME_TYPE=fleet`, the same `QOD_FLEET_JOIN_TOKEN`, an object-storage data path and the store's keys. When the manager reaches the metastore Postgres by a name the servers cannot resolve (a compose service name such as `postgres`), set `QOD_FLEET_NODE_PG_HOST` (and `QOD_FLEET_NODE_PG_PORT` if the published port differs) to the address the servers use; likewise `QOD_FLEET_NODE_S3_ENDPOINT` for the default store's endpoint. Only assignments change: the manager keeps its own address, and a database on its own Postgres is left as is, so that Postgres and any object-store endpoint a database sets must be reachable from the manager and every server under the same address.

**Approval behind Docker NAT.** The manager may see a gateway address as a server's source rather than its advertised host. The default `QOD_FLEET_AUTO_APPROVE` admits it; a narrowed list must include that address (`qod fleet servers` shows it in the source column).

### Try it on one machine

The repository's compose files run the whole stack in fleet mode on one host, with two worker containers standing in for two servers. The workers sit on their own Docker network and reach the manager, Postgres and SeaweedFS only through ports published on the host, as they would between real hosts:

```bash
echo "FLEET_JOIN_TOKEN=$(openssl rand -hex 24)" >> .env
docker compose --project-directory . -f deploy/docker/docker-compose.yml -f deploy/docker/docker-compose.fleet.yml --profile seaweedfs up -d --build
qod fleet servers    # fleet-worker-1 and fleet-worker-2, approved
```

The manager runs maintenance and merge nodes itself (`QOD_FLEET_EPHEMERAL=local`), nodes call it back at `QOD_INTERNAL_URL=http://host.docker.internal:20901` (the verdict listener, published on the host), and the workers publish ports `21901` and `21902`. Only the manager holds the SeaweedFS keys; `QOD_FLEET_NODE_S3_ENDPOINT` points the nodes at SeaweedFS's host-published port. Docker Compose 2.24 or later is required. See [Docker Compose](deploy-docker.md) for the base stack.

## How scheduling works

When a pool needs a node (create, scale up, a respawn), the manager claims one server from the fleet in a single Postgres statement. A server qualifies when it is:

- reachable (heard from within `heartbeatTimeoutSec`),
- not drained,
- not already running a node,
- large enough: its reported RAM is at least the pool's `--memory`, when the pool sets one. A server that reports no capacity always fits.

Among the servers that qualify, a node of a [cohort](#place-nodes-with-server-labels) takes only one whose labels contain the cohort's `nodeSelector`. Every claim prefers the server with the fewest labels it did not ask for, then the oldest-joined. The claim is atomic, so two managers under HA never hand out the same server. The manager then waits for that server to report the node running (up to `startupTimeoutSec`) before routing to it.

**Pools accept more nodes than there are servers.** `qod pool create --size 3` on a fleet of one server succeeds: one node starts, and the other two slots stay **pending** until servers join. The manager fills pending slots on its reconcile loop, so a new server picks up work within one `reconcileIntervalSec` (30 s by default).

```bash
qod --json pool list | jq '.pools[] | {tenant, pool, nodes: (.nodes | length), pending, pendingReason}'
```

| Field | Meaning |
|---|---|
| `pending` | Slots the pool's distribution wants that no node fills yet. `0` on every other runtime. |
| `pendingReason` | Why the last placement attempt left them pending: `none_match` (no free server carries the labels the cohort asks for), `none_fits` (idle servers exist, but none has enough RAM for the pool's `--memory`) or `none_free` (no reachable, schedulable, idle server). A pool whose slots miss for different reasons shows the first of these. |

Two things to know when reading these fields under HA: `pendingReason` is kept by the replica that attempted the placement, so another replica may show `pending > 0` with no reason. And a node kept on a dead server (see below) is a node, not a pending slot.

Each node in `pool list` also carries `serverName` (the server hosting it) and `serverState` (`reachable`, `unreachable` or `dead`).

### Place nodes with server labels

A server declares labels when its join process starts, and a pool's [cohorts](pools-cohorts.md#cohorts-and-placement) pin its nodes to servers carrying them, for example the write nodes on servers with fast local disks:

```bash
qod fleet join --manager https://mgr.internal --label disktype=ssd --label tier=db
# or, when no --label is given:
QOD_FLEET_LABELS=disktype=ssd,tier=db qod fleet join --manager https://mgr.internal
```

- **The rules are Kubernetes' label rules**: a key is a name of at most 63 characters (letters, digits, `-`, `_` and `.`, starting and ending with a letter or digit), optionally behind a DNS subdomain prefix and `/`; a value is empty or follows the name rule. At most 64 labels per server. An invalid set makes `qod fleet join` exit with code 2 at start, and the manager refuses it with `400 invalid_labels`.
- **Matching is exact and case-sensitive.** A cohort's new nodes go only on servers whose labels contain every pair of its `nodeSelector`. Its tolerations mean nothing on a fleet and are ignored, with one WARN per pool.
- **Plain servers are preferred, not reserved.** A pool without cohorts, and maintenance and merge nodes, take the server with the fewest labels they did not ask for, so they use a labeled server only when no plainer one is free.
- **No free server with the labels leaves the slot pending** with reason `none_match`. Its `pendingDetail` names the labels, lists the free servers with theirs, and gives the `qod fleet join --label ...` to run. A selector no server could ever carry (it breaks the label rules) is named there too: change the cohort.
- **Labels are read when `qod fleet join` starts.** Changing them means restarting the join process, which restarts the node the server runs, and the node may come back on another server. Drain first, then restart the join with the new labels, then undrain; the new labels apply to later claims:

  ```bash
  qod fleet drain srv-07
  # restart qod fleet join on srv-07 with the new --label flags
  qod fleet undrain srv-07
  ```

- **Labels steer placement; they are not isolation.** Any holder of the join token declares its own labels, so a labeled server proves nothing about the machine. Use [join approval](#join-approval) to decide which machines take nodes at all.

`qod fleet servers` shows each server's `labels`, and the Servers page has a Labels column.

**Upgrading from a release before 0.15.2.** Earlier managers ignored a fleet pool's cohorts. From 0.15.2 on, a cohort's new nodes go only on servers carrying its labels, so a cohort node that restarts or is refilled while no free server carries them goes pending with `none_match`. Running nodes are not moved. Start each server with its `--label` flags (or `QOD_FLEET_LABELS`) before upgrading the manager.

## When a server goes down

Liveness is measured from the last heartbeat, on the database clock, so every manager replica classifies a server the same way.

| Silence | Server state | What happens |
|---|---|---|
| Up to `heartbeatTimeoutSec` (30 s) | `reachable` | Normal operation. |
| Past `heartbeatTimeoutSec` | `unreachable` | The node keeps its slot. The router stops sending it statements as soon as the health probe fails. When the server comes back, its join process still runs the node (or restarts it after a reboot, the assignment is unchanged) and routing resumes on the next probe. |
| Past `reassignAfterSec` (10 min) | `dead` | The node's slot moves: the manager claims a free server and starts the node there. The returning server is told to stop its old node on its next heartbeat. |

The grace window exists because a reboot or a short network blip is cheaper to wait out than a cold node on another server. Shorten it (`QOD_FLEET_REASSIGN_AFTER_SEC=60`) when spare servers are plentiful and failover speed matters; set `0` to move at once, or `-1` to never move a node off its server.

**No free server.** If a server is dead and no other server qualifies, the dead server **keeps its assignment**. The pool shows `pendingReason: none_free`. If that server returns before any capacity appears, its join process still runs the node, the manager adopts it and routing resumes, with no restart. If a server joins first, the node moves there.

A node whose DuckDB process keeps crashing on a healthy server is not moved: the join process retries with backoff and the server listing shows the node's last error. Failing over after repeated crashes is a planned follow-up.

## Operate the fleet

The fleet commands are superuser-only (a superuser session or a superuser's personal access token), because the fleet is shared by every tenant. They answer `400 fleet_disabled` when the manager does not run the fleet runtime.

```bash
qod fleet servers           # every server: liveness, approval, capacity, the node it runs
qod fleet approve srv-07    # let a pending server take nodes
qod fleet drain srv-07      # stop scheduling onto it and move its node off
qod fleet undrain srv-07    # make it schedulable again
qod fleet remove srv-07     # forget it (drain an approved server and stop the join process first)
```

`qod fleet servers` (`GET /api/fleet/servers`) returns, per server:

| Field | Meaning |
|---|---|
| `name`, `advertiseHost`, `nodePort` | Identity and the address the manager dials. |
| `liveness` | `reachable`, `unreachable` or `dead`. |
| `silentSeconds` | Seconds since the last heartbeat. |
| `unschedulable` | `true` once drained. |
| `assignedNodeId`, `tenant`, `tenantDb`, `pool` | The node this server runs and its pool; empty while idle. |
| `nodeState`, `nodeError` | Server-reported node state (`none`, `starting`, `running`, `failed`, `stopped`, or `stale` while the join process catches up with a new assignment) and its last error. |
| `cpus`, `memoryBytes` | Capacity the join process reported. |
| `labels` | The labels the join process declared at start. |
| `qodVersion`, `duckdbVersion` | What the server runs. |
| `joinedAt`, `lastHeartbeatAt` | First and latest heartbeat. |
| `approval` | `approved`, or `pending` while the server waits for `qod fleet approve`. |
| `approvedBy`, `approvedAt` | `auto` (its address is in `QOD_FLEET_AUTO_APPROVE`), `upgrade` (joined before join approval existed) or the approving admin, and when. |
| `sourceAddr` | The address the latest heartbeat came from, resolved by the manager (not reported by the join process). |
| `approvedSource` | The address the approval is [bound to](#approval-is-bound-to-the-address-it-was-given-to); empty while pending, and for a server approved before binding existed until its first heartbeat from inside `QOD_FLEET_AUTO_APPROVE`. |

### Maintenance on a server

```bash
qod fleet drain srv-07
# patch, reboot, replace a disk ...
qod fleet undrain srv-07
```

Drain marks the server unschedulable and releases its node at once; the join process stops the node on its next heartbeat, and the manager's next reconcile starts it on another free server (or leaves the slot pending when there is none). Statements running on that node when it stops fail and follow the usual [retry rules](resilience.md#in-transaction-node-death), so drain in a quiet window or scale the pool up first. The node's routing entry is dropped on the next reconcile.

### Retire a server

```bash
qod fleet drain srv-07
sudo systemctl disable --now qod-fleet-join      # on srv-07
qod fleet remove srv-07
```

`remove` answers `409 server_active` while an approved server is reachable and not drained. An unreachable server, or a pending one (it holds no node), can be removed directly. A join process left running after `remove` rejoins on its next heartbeat as a new server, judged again by [join approval](#join-approval), so always stop it first.

### Change a server's address

A known server name cannot come back from a different address or port unless it is drained: its heartbeat is refused with `409 address_change_refused`, which the join process logs. To re-address a server: `qod fleet drain`, restart the join process with the new `--advertise-host` or `--node-port`, then `qod fleet undrain`. A re-address is accepted only once the drain has released the server's node (a heartbeat in between is refused and the join process retries). The move resets the server's approval and judges the new address: inside `QOD_FLEET_AUTO_APPROVE` it is approved again at once; otherwise wait until `qod fleet servers` shows it pending, run `qod fleet approve`, and only then undrain it (see [Approval is bound to the address it was given to](#approval-is-bound-to-the-address-it-was-given-to)).

### The Servers page

Superusers get a **Fleet servers** entry under **Dashboard** in the [admin UI](admin-ui.md#servers-fleet) sidebar (`/ui/servers`). It shows the same table as `qod fleet servers` (liveness badge with the silence duration, capacity, node, pool, node state with its error on hover, qod and DuckDB versions), refreshed every few seconds, with **Drain** / **Undrain** and **Remove** actions per row. A server waiting for approval carries a `pending approval` badge and an **Approve** action, and the address column adds the heartbeat's source address when it differs from the advertised one. Remove asks for an in-page confirmation and stays disabled while an approved server is reachable and not drained. Pools with unfilled slots carry an `N pending` badge in the pool list, `(no server fits)` when the reason is `none_fits`.

## Resource limits per node

The pool's `--cpu` and `--memory` (the same flags that size pods on Kubernetes) are enforced by DuckDB on a fleet server:

```bash
qod pool create --tenant acme --db acme_sales --pool bi --size 3 --dual 3 --cpu 4 --memory 16Gi
qod pool set-resources --tenant acme --db acme_sales --pool bi --cpu 2 --memory 8Gi
```

| Pool setting | Becomes | Examples |
|---|---|---|
| `--cpu` | `SET threads = <cpu rounded up>` (minimum 1) | `500m` gives 1, `1.5` gives 2, `4` gives 4 |
| `--memory` | `SET memory_limit = '<MiB rounded down>MiB'` (minimum 64 MiB) | `4Gi` gives `4096MiB`, `2G` gives `1907MiB` |

- These are engine limits, not kernel limits: DuckDB caps its worker threads and buffer manager, but allocations outside the buffer manager can overshoot `memory_limit`. Leave headroom on the server.
- An explicit `SET threads` or `SET memory_limit` in the database or pool init SQL runs later and wins over the `--cpu` / `--memory` value.
- `--memory` is also the scheduling filter: a pool asking for `64Gi` is never placed on a server that reported 32 GiB of RAM. A server in a container reports its cgroup limits when they are lower than the host's.
- New values apply when a node next starts; restart the pool's nodes to apply them now.

## Ephemeral nodes

[Maintenance](maintenance.md) runs and [branch](branching.md) merges start a short-lived node of their own. In fleet mode they claim a free server like any other node and give it back when done. With no free server they fail with `no fleet server` and retry on their own schedule.

Two ways to size for this:

- Keep one spare server per maintenance run or merge you expect to run at the same time.
- Set `QOD_FLEET_EPHEMERAL=local` to run these nodes on the manager host instead, on the local port range, at no fleet cost. This needs a `qod-node` on the manager host: the jar bundles one for Linux and Apple Silicon macOS, and `QOD_NODE_BIN` names another; the manager refuses to boot without one.

## Security

**The join token is as sensitive as the control-plane Postgres password.** Whoever holds it can join a server and, once that server is approved, will receive the credentials of every pool scheduled onto it: the metastore `pgPassword`, for encrypted databases the encryption key, and the manager's default-store keys for every database without a store of its own. With the default [join approval](#join-approval) setting every joining server is approved at once, so the token alone is enough. Restricting `QOD_FLEET_AUTO_APPROVE` to your server networks limits a leaked token to those networks: from anywhere else it only yields a pending entry with no node and no credential. Handle the token accordingly:

- Pass it through the environment, never on the command line.
- Keep unit files and plists readable by root only.
- Restrict `QOD_FLEET_AUTO_APPROVE` to the networks your servers live on, or set it empty and approve each server by hand.
- Watch `qod fleet servers` for names you did not install, and remove pending servers you do not recognize (then find and stop their join processes).
- Rotate on any suspicion: set a new `QOD_FLEET_JOIN_TOKEN` on the managers and restart them, then update every server. From that point a heartbeat carrying the old value is refused (`401 fleet_unauthorized`), so a server you have not updated yet goes `unreachable`, then `dead` after `reassignAfterSec`: update servers within that window. Rotation removes no server by itself; drain and remove any server you do not trust.

**A known server name cannot be taken over.** A heartbeat for an existing name from a different address or port is refused unless that server is drained, so a machine holding the token cannot impersonate an idle server either. When a drained server does change address, its approval is reset and the new address is judged again, so the move cannot carry an approval to a different machine. Copying an approved server's name, host and port exactly does not help either: the approval is [bound to the source address](#approval-is-bound-to-the-address-it-was-given-to) it was granted to, and a heartbeat from anywhere else is refused (`409 source_change_refused`) unless that address is itself inside `QOD_FLEET_AUTO_APPROVE`. The residual exposure is a machine that shares the approved server's source address (same NAT, or an unlisted proxy), and anything inside the auto-approve networks, which you trust by listing them.

**The manager-to-node hop is plain HTTP**, carrying the node token, result rows, and users' own S3 keys (signed, not encrypted). The node-to-manager hop, the nodes' verdict calls to `QOD_INTERNAL_URL`, is plain HTTP too. That is true in every runtime; in local and Kubernetes modes the hop stays on one host or one cluster network, in fleet mode it crosses whatever sits between managers and servers. Fleet mode therefore requires a private network between them, and nodes bind only the advertised interface. Do not route this traffic over the internet.

The server-to-manager hop carries the assignments, database credentials and default-store keys included, so the join process insists on HTTPS (see [Prerequisites](#prerequisites)). Between the proxy and the manager's REST port the reply is plain HTTP, node token, node key and store keys alike, so keep that hop on the private network too.

## High availability

Fleet is an HA-capable runtime, like Kubernetes: `QOD_HA_ENABLED=true` with `QOD_RUNTIME_TYPE=fleet` runs several active-active managers against the same control-plane Postgres. Point every server at a load-balanced URL in front of the managers; any replica accepts heartbeats and claims, because both are Postgres writes. List that load balancer in `QOD_FLEET_TRUSTED_PROXIES` on every replica, with the same `QOD_FLEET_AUTO_APPROVE` everywhere, so [join approval](#join-approval) sees each server's real address whichever replica answers. Approval is stored in the shared control plane, so an approval made on one replica holds on all of them. Give every replica the same `QOD_S3_*` (and `QOD_AZURE_*` / `QOD_GCS_*`): each answers heartbeats with the store keys of its own environment. Reconcile, and with it pending-slot filling, grace expiry and respawns, runs on the elected leader only. See [Resilience and recovery](resilience.md) for the HA model.

### Load balancer configuration

Clients and servers reach the replicas through three ports, and each port needs something different from the load balancer:

| Port | Carries | Balancer mode | Stickiness |
|---|---|---|---|
| `20900` | REST API, admin console, `qod fleet join` heartbeats | HTTP, with TLS ending at the balancer | None. Any replica answers |
| `31338` | FlightSQL | TCP, with TLS passing through to the manager | Required. Sessions are per replica |
| `9494` | Native Quack front door | TCP | Required. Sessions are per replica |

Keep two kinds of port off the load balancer. Nodes call the verdict listener (`20901`) on the replica named in their session handle, so each replica's `QOD_INTERNAL_URL` is its own private address. The managers call each node directly on the node port.

This HAProxy example fronts two replicas. Replace the addresses and the certificate path with your own, and add one `server` line per replica in each section.

```haproxy
global
    maxconn 20000

defaults
    timeout connect 5s

# REST, console and heartbeats: TLS ends here, and any replica answers.
frontend qod_rest
    bind :443 ssl crt /etc/haproxy/certs/qod.pem
    mode http
    timeout client 15m
    # Keep exactly one X-Forwarded-For line: the manager refuses a heartbeat with several.
    http-request del-header X-Forwarded-For
    option forwardfor
    http-request set-header X-Forwarded-Proto https
    default_backend qod_rest_managers

backend qod_rest_managers
    mode http
    timeout server 15m
    balance roundrobin
    option httpchk GET /ready
    http-check expect status 200
    default-server check inter 2s fall 3 rise 2
    server mgr1 10.0.3.1:20900
    server mgr2 10.0.3.2:20900

# FlightSQL: TLS passes through, and a client stays on one replica.
listen qod_flightsql
    bind :31338
    mode tcp
    timeout client 1h
    timeout server 1h
    balance source
    hash-type consistent
    option httpchk GET /ready
    http-check expect status 200
    default-server check port 20900 inter 2s fall 3 rise 2
    server mgr1 10.0.3.1:31338
    server mgr2 10.0.3.2:31338

# Native Quack front door: a client stays on one replica.
listen qod_quack
    bind :9494
    mode tcp
    timeout client 1h
    timeout server 1h
    balance source
    hash-type consistent
    option httpchk GET /ready
    http-check expect status 200
    default-server check port 20900 inter 2s fall 3 rise 2
    server mgr1 10.0.3.1:9494
    server mgr2 10.0.3.2:9494
```

Set these on every replica, with the balancer's own address in `QOD_FLEET_TRUSTED_PROXIES`, then check the configuration and reload the balancer:

```bash
QOD_HA_ENABLED=true
QOD_RUNTIME_TYPE=fleet
QOD_FLEET_TRUSTED_PROXIES=10.0.3.10/32
QOD_INTERNAL_URL=http://<this replica's private address>:20901
```

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl reload haproxy
curl -fsS https://mgr.example/ready
```

Then point each server at the balancer with `qod fleet join --manager https://mgr.example`.

- **Health checks.** `/ready` answers 503 while a replica cannot reach Postgres, and it does not depend on which replica is the leader. The TCP sections check it on port `20900`, because the FlightSQL and Quack ports cannot answer it.
- **Timeouts.** The 15 minutes on the REST port stay above the default 10 minute limit on a branch merge (`QOD_BRANCH_MERGE_TIMEOUT_SEC`). Raise the 1 hour on the TCP ports if a statement can stay silent for longer.
- **FlightSQL certificate.** TLS reaches each manager, so give every replica the same certificate, valid for the balancer's name, through `PROXY_TLS_CERT_CHAIN` and `PROXY_TLS_PRIVATE_KEY`. A certificate each replica generates for itself differs from one replica to the next.
- **Quack from remote clients.** The front door serves plain HTTP unless `QOD_QUACK_TLS_ENABLED=true`, and a remote DuckDB client attaching to plain HTTP must add `DISABLE_SSL true` to its `ATTACH` options.
- **Clients behind NAT.** `balance source` hashes the client's address, so clients sharing one address land on the same replica.
- **When a replica goes away.** Its clients move to another replica and must start a new session. A DuckDB client sees `Invalid connection id` and attaches again.
- **The balancer itself.** One balancer is a single point of failure. Run two behind a virtual IP or a DNS name.

## Secure in production

- [ ] Narrow `QOD_FLEET_AUTO_APPROVE` from its open default (`0.0.0.0/0,::/0`) to the CIDRs your servers live on, or set it empty and approve each server with `qod fleet approve` (see [Join approval](#join-approval)).
- [ ] Set `QOD_FLEET_TRUSTED_PROXIES` on every replica to the addresses of the TLS proxy or load balancer in front of the REST port, and to no range that holds untrusted clients: without it every server appears to come from the proxy.
- [ ] Point `--manager` at that proxy's `https://` URL, and never run `--insecure` (`QOD_FLEET_INSECURE=true` in the worker image) outside tests: each assignment carries database credentials.
- [ ] Keep managers and servers on a private network: set each replica's `QOD_INTERNAL_URL` to its own address there (the verdict listener's port, by default the REST port plus one), pass `--advertise-host` (and `--bind-host` if needed) for the data interface, and firewall the node port (`QOD_FLEET_NODE_PORT`, `21900`) to the managers only.
- [ ] Pass `QOD_FLEET_JOIN_TOKEN` through the environment of a root-only unit file or plist, never `--join-token`, and rotate it on any suspicion (see [Security](#security)).
- [ ] Set `QOD_NODE_KEY_SECRET` (at least 32 characters) to the same value on every replica, from an external secret store, when control-plane backups are less trusted than the managers.
- [ ] Keep storage keys off the servers: set `QOD_S3_*` (or `QOD_AZURE_*` / `QOD_GCS_*`) on the managers only, the same on every replica, and remove any a server still holds (its join process names them in a WARN at start).
- [ ] Set `QOD_NODE_ALLOW_LOCAL_FILES=false`: every fleet data path is already on object storage, and nodes then open no local file on the servers for anyone.

See [Security hardening](./hardening.md#node-keys-and-the-decide-url) for how node keys and the decide URL work, and the rest of that page for the controls on tenant SQL.
