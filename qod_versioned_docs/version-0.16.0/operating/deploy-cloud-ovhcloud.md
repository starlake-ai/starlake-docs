---
id: deploy-cloud-ovhcloud
title: "OVHcloud: single node, fleet and Managed Kubernetes with Terraform"
sidebar_label: OVHcloud
description: "Deploy quack-on-demand on OVHcloud Public Cloud with Terraform: one VM with managed PostgreSQL and Object Storage, a fleet of VMs behind an Octavia load balancer, or an OVH Managed Kubernetes (MKS) cluster with the QoD Helm chart, Prometheus, Grafana and Logs Data Platform."
keywords: ["ovhcloud", "ovh public cloud", "terraform", "duckdb deployment", "managed postgresql", "object storage", "octavia", "load balancer", "fleet", "sovereign cloud", "managed kubernetes", "mks", "kubernetes", "helm", "logs data platform", "high performance object storage"]
---

Audience: platform engineer who deploys QoD into their own OVHcloud Public Cloud project.
Scenario: one `terraform apply` that builds a single QoD VM, a fleet of VMs with two or more managers behind a load balancer, or an OVH Managed Kubernetes cluster, with the catalog in OVH managed PostgreSQL and the DuckLake data in OVH Object Storage.

The OVHcloud stacks come in three shapes:

- **Single node**: one VM runs the QoD manager and spawns its DuckDB nodes locally (the local runtime of [Single-server production deployment](./deploy-single-server.md)).
- **Fleet**: `worker_count` VMs each run one fleet worker (one query node), and the first `manager_count` of them also run a manager, active-active (the runtime of [Fleet deployment](./deploy-fleet.md)).
- **Kubernetes (MKS)**: an OVH Managed Kubernetes cluster runs two managers in HA, which start one pod per query node (the runtime of [Kubernetes deployment](./deploy-kubernetes.md)), behind an Octavia load balancer.

The single node and the fleet run the pinned `starlakeai/quack-on-demand` Docker image under systemd, on the host network, with no Kubernetes. The MKS stack installs the published QoD Helm chart with the shared module [`terraform/modules/qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes). The Terraform lives in the `starlake-ai/qod-deployment` repository, folder [`terraform/ovhcloud/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/ovhcloud): [`single-node/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/ovhcloud/single-node), [`fleet/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/ovhcloud/fleet) and [`kubernetes/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/ovhcloud/kubernetes) are the three stacks, `modules/` holds the provider modules they share.

## Architecture

### Single node

The default setup is `ducklake_storage = "s3"`, `postgres_mode = "managed"`, `network_mode = "public"`:

```diagram
title: QoD on a single OVHcloud VM, with managed PostgreSQL and Object Storage
zones:
  ovh: {label: OVHcloud Public Cloud project}
  vm: {label: VM qod-manager, detail: "b3-16, Ubuntu 24.04", in: ovh}
nodes:
  clients: {label: SQL clients, kind: client, detail: flightsql_allowed_cidrs}
  operator: {label: Operator, kind: person, detail: operator_cidr}
  sg: {label: Security group qod-edge, kind: gateway, in: ovh}
  unit: {label: quack-on-demand.service, kind: server, accent: true, in: vm, detail: [container qod-manager, ":31338 FlightSQL, TLS", ":20900 REST and UI, closed"]}
  scratch: {label: Scratch disk, kind: database, in: vm, detail: ["local NVMe (i1-*) or root disk", DuckDB spill]}
  pg: {label: Public Cloud Databases for PostgreSQL, kind: database, in: ovh, detail: ["essential, db1-4", private network only]}
  s3: {label: Object Storage bucket, kind: bucket, in: ovh, detail: [qod-ducklake-xxxxxxxx, bucket-scoped S3 credential]}
edges:
  - "clients -> sg: 31338"
  - "operator -> sg: 22 SSH, tunnel to 20900"
  - "sg -> unit: Ext-Net public IP"
  - "unit -> pg: catalog, private network"
  - "unit -> s3: parquet over HTTPS"
```

With the default setup the VM holds no durable state. The DuckLake catalogs and the control plane live in the managed PostgreSQL cluster, which has no public endpoint. The parquet data lives in the bucket. Local NVMe, when the flavor has it, is spill space only.

Three variables change the setup:

| Variable | Value | What it changes on OVHcloud |
|---|---|---|
| `ducklake_storage` | `s3` (default) | An OVH Object Storage bucket `<name_prefix>-ducklake-<8 hex>` in `s3_region`, versioning off, reached at `https://s3.<s3_region>.io.cloud.ovh.net` with a dedicated S3 credential whose policy covers only that bucket. QoD's default data path is `s3://<bucket>/qod`. |
| | `local` | No bucket. A persistent Block Storage volume (`data_volume_size_gb`, default 100 GB, type `data_volume_type`, default `classic`) is attached and mounted at `/srv/qod-data` (ext4). The default data path is `/srv/qod-data/ducklake/qod`. |
| `postgres_mode` | `managed` (default) | An OVH Public Cloud Databases for PostgreSQL cluster on the private network only. QoD connects as the cluster admin `avnadmin`. |
| | `local` | A `postgres:16.16` container (unit `qod-postgres`) listening on `127.0.0.1:5432` only, its data under `/srv/qod-data/postgres` on the same Block Storage volume. |
| `network_mode` | `public` (default) | The VM gets an Ext-Net public IP (directly routed, no floating IP), its only egress, plus a NIC on the private network for PostgreSQL. |
| | `private` | The VM has only the private NIC. An OVH Public Cloud Gateway (`gateway_model`, default `s`) gives it SNAT egress. You reach it from the vRack, a VPN or a bastion of your own. The stack creates no bastion. |

Either local mode creates the Block Storage volume. Cloud-init formats it only when it carries no filesystem, so a replaced VM mounts the previous VM's data untouched. `terraform destroy` deletes it.

What the single-node stack creates (names use `name_prefix`, default `qod`):

| Module | Resources and defaults |
|---|---|
| `network` | Private network `qod-private` (vRack VLAN `142`), subnet `qod-subnet` `10.42.0.0/24` with DHCP. In private mode, also the Public Cloud Gateway `qod-gateway`. |
| `security` | Security group `qod-edge`, default rules deleted: ingress is only what the stack adds (see [Network and security](#network-and-security)), egress open. |
| `postgres` (managed only) | Cluster `qod-catalog`: plan `essential` (one node, no HA), flavor `db1-4`, PostgreSQL `16`, `db_deletion_protection = true`, create timeout 40 min. The `avnadmin` password is reset at create. Database `qod` for the control plane. No connection pool. |
| `s3` (s3 only) | The bucket, a Public Cloud user with role `objectstore_operator`, its S3 credential and a bucket-scoped S3 policy. |
| `volume` (either local mode) | Block Storage volume `qod-data`. |
| `instance` | VM `qod-manager`: flavor `b3-16` (4 vCPU, 16 GB, no local NVMe), image `Ubuntu 24.04`, key pair `qod-key`. In private mode the user data rides a config drive. |

Two OVH specifics are handled at boot. API-created PostgreSQL users cannot be granted CREATEDB, and QoD creates one database per tenant database, so QoD uses `avnadmin`. OVH clusters ship only `defaultdb`, so the `qod-ensure-admin-db` step of the unit creates the `postgres` maintenance database QoD creates tenant databases from.

The default `b3-16` flavor puts DuckDB spill on the root disk, which is fine for evaluation. For analytics, choose an `i1-*` flavor (`instance_flavor = "i1-45"` in the example tfvars): cloud-init mounts its local NVMe disks (RAID0 when there are several) at `/mnt/nvme` for spill.

### Fleet

```diagram
title: QoD fleet on OVHcloud, VMs on a private network behind an Octavia load balancer
zones:
  ovh: {label: OVHcloud Public Cloud project}
  net: {label: Private network, detail: "10.43.0.0/24, no public IPs", in: ovh}
nodes:
  clients: {label: SQL clients, kind: client, detail: flightsql_allowed_cidrs}
  operator: {label: Operator, kind: person, detail: operator_cidr}
  lb: {label: Public Cloud Load Balancer, kind: balancer, in: ovh, detail: ["Octavia, flavor small", "VIP .5, floating IP from Ext-Net (public)", ":31338 FlightSQL, :9494 DuckDB", ":20900 REST (optional), :22 SSH to manager 0"]}
  vm0: {label: VM 0, kind: server, accent: true, in: net, detail: [".10 qodfleet-w0", "qod-manager, qod-worker", "qod-haproxy 127.0.0.1:20990"]}
  vm1: {label: VM 1, kind: server, accent: true, in: net, detail: [".11 qodfleet-w1", "qod-manager, qod-worker", "qod-haproxy 127.0.0.1:20990"]}
  vm2: {label: VM 2 and up, kind: server, accent: true, in: net, detail: [".12 qodfleet-w2", qod-worker, "qod-haproxy 127.0.0.1:20990"]}
  pg: {label: Managed PostgreSQL, kind: database, in: ovh, detail: ["essential, db1-15", "catalog, HA leader election"]}
  s3: {label: Object Storage bucket, kind: bucket, in: ovh, detail: DuckLake data}
  gw: {label: Public Cloud Gateway, kind: gateway, in: ovh, detail: the only egress}
edges:
  - clients -> lb
  - operator -> lb
  - "lb -> vm0: 31338, 9494, 20900"
  - lb -> vm1
  - "vm2 -> vm0: 20900 heartbeats, GET /health"
  - vm2 -> vm1
  - vm0 -> pg
  - vm1 -> pg
  - vm0 -> s3
  - vm1 -> s3
  - "vm2 -.-> gw: image pulls and packages, every VM"
```

Every VM runs three containers under systemd:

| Container (unit) | On | Role |
|---|---|---|
| `qod-manager` (`quack-on-demand`) | The first `manager_count` VMs | A manager replica with `QOD_RUNTIME_TYPE=fleet` and `QOD_HA_ENABLED=true`; leadership is elected through PostgreSQL. Its own `QOD_INTERNAL_URL` is `http://<its ip>:20901`, for node callbacks. |
| `qod-worker` (`qod-worker`) | Every VM | `qod fleet join` in the same image: one query node on port `21900`, named `qodfleet-w<i>`. |
| `qod-haproxy` (`qod-haproxy`) | Every VM | HAProxy `haproxy:3.0.31` on `127.0.0.1:20990`, balancing over every manager's port `20900`, health-checked on `GET /health` every 2 s. The worker heartbeats to it, so it keeps a live manager when one dies. |

Defaults:

| Variable | Default | Notes |
|---|---|---|
| `worker_count` | `3` | 2 to 90. Every VM runs a worker. |
| `manager_count` | `2` | At least 2, at most `worker_count` (a plan-time precondition). |
| `instance_flavor` | `b3-16` | Every VM. `i1-*` adds local NVMe spill. |
| `db_plan` / `db_flavor` | `essential` / `db1-15` | About 375 connections (OVH allows about 100 per 4 GB). `db1-4` is too small for a fleet. |
| `lb_flavor` | `small` | Octavia flavor (`small`, `medium`, `large`, `xl`). |
| `network_mode` | `public` | `public`: a floating IP on the load balancer. `private`: the private VIP only. The VMs never have public IPs. |
| `duckdb_memory_fraction` | `0.5` | Node `memory_limit` as a share of VM RAM (`0.6` on the single node). Manager VMs share their RAM with a node and the manager JVM. |
| `name_prefix` / `vlan_id` / `private_network_cidr` | `qodfleet` / `143` / `10.43.0.0/24` | Differ from the single node (`qod` / `142` / `10.42.0.0/24`) so both stacks fit in one project. |

The fleet always uses managed PostgreSQL and Object Storage: a node can land on any VM, so the data path must be an object-store URL. The managers' default data path is `s3://<bucket>/qod`.

**Credentials on workers.** A worker's only secret is the join token, in `/etc/qod/worker.env` (root, mode 600). It holds no PostgreSQL or storage credential: the manager sends those in each node assignment. Only servers whose heartbeat comes from the private subnet are approved on join (`QOD_FLEET_AUTO_APPROVE=<private_network_cidr>`, see [Join approval](./deploy-fleet.md#join-approval)).

**Fixed addresses.** VM `i` is host `10 + i` of the subnet (`10.43.0.10`, `10.43.0.11`, ...), the load balancer VIP is host `5`, and DHCP hands out `.100` and up (gateway, database nodes, load balancer ports). Hence a `/24` or larger subnet and at most 90 VMs. The rendered cloud-init of each VM embeds its own address and the manager addresses, so an address never moves.

**Load balancer.** One L4 TCP Octavia load balancer, `LEAST_CONNECTIONS`, with a 1 hour idle timeout on client and member data so long FlightSQL and DuckDB sessions are not cut at Octavia's 50 s default. The FlightSQL, DuckDB and REST pools are the manager VMs, health-checked with `GET /health` on port 20900. The SSH pool is manager 0 only, with a TCP check.

### Network and security

| Port | Service | Single node | Fleet |
|---|---|---|---|
| 31338 | FlightSQL, TLS | Security group rule per CIDR in `flightsql_allowed_cidrs`. Empty by default: closed. | Load balancer listener with `allowed_cidrs = flightsql_allowed_cidrs`. No listener at all while the list is empty. |
| 9494 | DuckDB quack front door | Not opened. | Load balancer listener, same CIDRs as 31338 (`duckdb_endpoint` output). |
| 20900 | REST API and admin UI | Closed. `rest_ui_public = true` opens it to `operator_cidr`. Otherwise an SSH tunnel. | Listener only with `rest_ui_public = true`, limited to `operator_cidr`. Otherwise an SSH tunnel to manager 0. Also the heartbeat and health-check port inside the subnet. |
| 22 | SSH | `operator_cidr`. | Load balancer listener to manager 0, limited to `operator_cidr`. VM to VM inside the subnet for `ssh -J`. |
| 20901 | Node verdict callbacks (HA) | Not opened. | Private subnet only. |
| 21900 | Fleet node | Not opened. | Private subnet only: manager to node. |
| 5432 | PostgreSQL | Local mode: `127.0.0.1:5432` only. Managed mode: the cluster's own port (OVH allocates it per cluster, not 5432), private network only. | Managed cluster port, private network only. |

**Where filtering happens.** On the single node, the security group `qod-edge` filters client addresses directly. On the fleet, the Octavia amphora does not preserve client addresses, so the VMs only ever see traffic from the private subnet. The fleet security group `qodfleet-fleet` therefore admits only the subnet, on ports 22, 9494, 20900, 20901, 21900 and 31338, and client filtering happens on each listener's `allowed_cidrs`. An Octavia listener with an empty `allowed_cidrs` admits everyone, which is why the stack creates no client listener until you list a range.

**SSH path.** Single node, public mode: `ssh ubuntu@<manager_public_ip>`. Single node, private mode: from a host that reaches the private network, `ssh ubuntu@<manager_private_ip>`. Fleet: `ssh ubuntu@<lb_address>` lands on manager 0; every other VM is `ssh -J ubuntu@<lb_address> ubuntu@<ip>`. If manager 0 is down, the load balancer has no SSH path to the fleet.

**Secrets.** No secret is a Terraform output. The manager settings, including `QOD_ADMIN_PASSWORD`, `QOD_PG_PASSWORD` and the `QOD_S3_*` keys, live in `/etc/quack-on-demand.env` (root, mode 600), written with a quoted heredoc so no value is shell-expanded. The fleet join token is also in `/etc/qod/worker.env` on every VM, and the local PostgreSQL password in `/etc/qod-postgres.env`. Docker hands the values to the containers with `--env-file`. They do sit in the Terraform state, so protect the state file. A preflight step refuses to start the manager when the admin password is shorter than 12 characters or a default-like value.

**Instance metadata.** OpenStack user data, which carries these secrets, can be re-read from `http://169.254.169.254` by any local process. Cloud-init first installs an nftables rule that drops traffic to `169.254.169.254` from every non-root uid, which covers the containers too since they run as uid 1000 on the host network. Fleet VMs and private-mode single nodes read their user data from a config drive instead of the metadata service. Docker runs with `"bridge": "none"` and `"iptables": false`, so no container port is published around the host filter.

**Plain HTTP inside the fleet.** Workers reach the managers over `http://127.0.0.1:20990` with `QOD_FLEET_INSECURE=true`, so heartbeats and the assignments that carry database and storage credentials cross the private subnet unencrypted. The subnet holds only the fleet VMs, the load balancer, the gateway and the database. [Fleet deployment](./deploy-fleet.md#secure-in-production) recommends HTTPS for production; weigh that before you put other machines on this network.

See also [Hardening](./hardening.md), [TLS](./tls.md) and [Authenticating](../connecting/authenticating.md).

### Kubernetes (MKS)

The stack [`terraform/ovhcloud/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/ovhcloud/kubernetes) creates an MKS cluster on a vRack private network, a private managed PostgreSQL and an Object Storage bucket with its own S3 user, then installs QoD with the shared module [`qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes). Metrics go to Prometheus and Grafana in the cluster. Logs go to Logs Data Platform when you give it a stream, otherwise to Loki in the cluster. The stack's [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/ovhcloud/kubernetes/README.md) is the full reference, with the [full architecture diagram](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/ovhcloud/kubernetes/architecture.svg).

```diagram
title: QoD on OVH Managed Kubernetes, with managed PostgreSQL for the catalogs, Object Storage for the DuckLake files and in-cluster telemetry
zones:
  vrack: {label: vRack private network, detail: "192.168.144.0/24, VLAN 144"}
  mks: {label: MKS cluster, detail: "Free plan, GRA9", in: vrack}
  sys: {label: System pool, detail: 1 x c3-8, in: mks}
  query: {label: Query pool, detail: "1 x c3-32, tainted", in: mks}
nodes:
  clients: {label: SQL clients, detail: flightsql_allowed_cidrs, kind: client}
  op: {label: Operator, detail: kubectl, kind: person}
  lb: {label: Octavia load balancer, detail: [floating IP, filters the client ranges], kind: balancer, in: vrack}
  mgr: {label: QoD managers, detail: [2 replicas, HA], kind: service, accent: true, in: sys}
  pods: {label: Query pods, detail: [one DuckDB node each, spill on the root disk], kind: service, accent: true, in: query}
  otel: {label: OTel Collector, detail: DaemonSet on every node, kind: metrics, in: mks}
  prom: {label: "Prometheus, Grafana, Loki", detail: [namespace qod-telemetry, Loki without telemetry_ldp], kind: metrics, in: mks}
  pg: {label: Managed PostgreSQL 16, detail: [private, accepts the subnet only], kind: database, in: vrack}
  s3: {label: Object Storage bucket, detail: [io endpoint, or perf with high_performance], kind: bucket}
  ldp: {label: Logs Data Platform, detail: [telemetry_ldp, syslog over TLS], kind: metrics, dashed: true}
edges:
  - "clients -> lb: 31338, 9494 Flight SQL, Quack, TLS"
  - "lb -> mgr: from an address in the subnet"
  - "op -> mgr: 20900 kubectl port-forward"
  - "op -.-> prom: 3000 Grafana, kubectl port-forward"
  - "mgr -> pods: 8080 started through the API"
  - "mgr -> pg: catalog, TLS"
  - "pods -> pg: catalog, TLS"
  - "pods -> s3: 443 S3 vhost, static keys"
  - "otel -> prom: metrics, logs"
  - "otel -.-> ldp: 6514 logs, when set"
```

What the stack creates, with the defaults:

| Part | Resources and defaults |
|---|---|
| Network | A vRack private network, subnet `192.168.144.0/24` (`network_cidr`), VLAN 144 (`vlan_id`), and a Public Cloud Gateway of size `s` (`gateway_model`). The stack owns them, so `terraform destroy` removes them. |
| Cluster | MKS on that subnet, region `GRA9` (`region`), Free plan (`plan`), the latest Kubernetes (`kubernetes_version`). Canal enforces NetworkPolicy. |
| System pool | 1 x `c3-8` (4 vCPU, 8 GB; `system_pool`): the managers, Prometheus, Grafana, and Loki without Logs Data Platform. Both managers share the node: QoD survives the loss of a manager pod, not of that node. |
| Query pool | 1 x `c3-32` (16 vCPU, 32 GB, 400 GB root disk; `query_pool`), tainted `qod.starlake.ai/query=true:NoSchedule` and labelled `qod.starlake.ai/pool=query`. Query pods spill to the node's root disk, so the pool refuses the `-flex` and i1 flavors (50 GB root disk). |
| Catalog | OVH managed PostgreSQL 16, plan `essential`, flavor `db1-15`, private only, databases `qod` and `postgres`. Its node goes to the datacenter of `region` (GRA for GRA9), or `db_region`. It accepts the subnet only (`ip_restrictions`). Deletion protection is on (`db_deletion_protection`). |
| DuckLake data | A bucket in `s3_region` (`gra`), and an S3 user with keys whose policy covers that bucket only. QoD reaches it with virtual-host URLs and static keys from the `qod-s3` Secret. |
| QoD | The QoD 0.16.1 Helm chart (`qod_version`), 2 managers in HA (`manager_replicas`), TLS on Flight SQL and Quack, the chart's and the module's NetworkPolicies. |
| Telemetry | `ovh` (default): an OpenTelemetry Collector DaemonSet, Prometheus and Grafana with QoD's dashboard in the cluster, and Logs Data Platform or Loki for the logs. |

Network and security, as the stack sets it:

- **Load balancer**: Octavia, a floating IP on a VIP in the subnet. It does not keep the client IP: the pods see the load balancer's address in the subnet. `lb_snat_cidrs` therefore defaults to the subnet, so the client NetworkPolicy admits it, and `loadBalancerSourceRanges` (`flightsql_allowed_cidrs`) filters the clients at the load balancer. The trade-off: any machine in the subnet reaches 31338 and 9494 past that allow-list, so keep the subnet to this stack.
- **PROXY protocol**: do not set `loadbalancer.openstack.org/proxy-protocol`. It carries the client IP, but QoD does not parse PROXY headers.
- **Kubernetes API egress**: the managers reach the API at the `kubernetes` endpoint, `10.3.0.1:6443` on the Free plan, narrowed to that address on 443 and 6443.
- **Catalog**: no public endpoint; the pods' PostgreSQL egress is narrowed to the subnet. The OVH API keeps listing the `ip_restrictions` entry as `CREATING` on a private cluster, long after the cluster is `READY`; the nodes in the subnet connect all the same.
- **Secrets**: the S3 keys live in a Kubernetes Secret. Terraform state holds the database password, the S3 keys and the kubeconfig: keep it local and out of Git, or in an encrypted remote backend. The kubeconfig is never an output: `kubeconfig_command` reads it from the state.

## How to

### Prerequisites

- **Terraform 1.7 or later** (`required_version = ">= 1.7"`), with the providers `ovh/ovh ~> 2.0`, `terraform-provider-openstack/openstack ~> 3.0` and `hashicorp/random ~> 3.0`. `terraform init` installs them from the committed lock file.
- **An OVHcloud Public Cloud project.** `service_name` is its 32-character hex id (Control Panel, Public Cloud, project id), not its display name. The private networks are vRack VLANs (142 and 143), so the project must be able to create private networks.
- **OVH API credentials in the environment**, never in tfvars: `OVH_ENDPOINT`, `OVH_APPLICATION_KEY`, `OVH_APPLICATION_SECRET`, `OVH_CONSUMER_KEY` (or `OVH_ENDPOINT` plus `OVH_ACCESS_TOKEN`).
- **OpenStack credentials in the environment**: the OpenRC file of a Public Cloud OpenStack user (`source openrc.sh`, which sets `OS_AUTH_URL`, `OS_USERNAME`, `OS_PASSWORD`, `OS_TENANT_ID` or `OS_PROJECT_ID`, `OS_REGION_NAME`).
- **A region with the services you need.** Defaults: `region = "GRA11"` for compute, network, load balancer and database, `s3_region = "gra"` for Object Storage. Keep both in the same location. `data_volume_type` availability depends on the region.
- **On your workstation**: an SSH key pair, `jq` for the fleet checks, and the `qod` CLI (`uv tool install qod`) for the first-use steps. No OVH CLI is needed.

The MKS stack has prerequisites of its own: see [Deploy on Kubernetes (MKS)](#deploy-on-kubernetes-mks).

### Deploy a single node

1. Get the code and enter the stack:

   ```bash
   git clone https://github.com/starlake-ai/qod-deployment.git
   cd qod-deployment/terraform/ovhcloud/single-node
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars`. The required variables, with the three setup options commented at their defaults:

   ```hcl
   service_name            = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"  # Public Cloud project id
   operator_cidr           = "203.0.113.4/32"                    # your workstation, for SSH
   flightsql_allowed_cidrs = ["203.0.113.4/32"]                  # empty list = FlightSQL closed
   ssh_public_key          = "ssh-ed25519 AAAA... you@host"
   admin_password          = "change-me-to-a-real-passphrase"    # >= 12 chars, never "admin"

   # ducklake_storage    = "s3"       # or "local": Block Storage volume at /srv/qod-data
   # postgres_mode       = "managed"  # or "local": PostgreSQL container on the VM, 127.0.0.1 only
   # network_mode        = "public"   # or "private": no public IP, egress through a Public Cloud Gateway
   # data_volume_size_gb = 100        # created when either local mode is used
   # rest_ui_public      = false      # true opens 20900 to operator_cidr
   ```

   `*.tfvars` is git-ignored in the repository; keep it that way, it holds the admin password.

3. Load the credentials and apply. Managed PostgreSQL is the long pole of the apply.

   ```bash
   source openrc.sh
   export OVH_ENDPOINT=... OVH_APPLICATION_KEY=... OVH_APPLICATION_SECRET=... OVH_CONSUMER_KEY=...
   terraform init
   terraform apply
   ```

4. Wait for cloud-init and check the service:

   ```bash
   IP=$(terraform output -raw manager_public_ip)    # network_mode = "private": manager_private_ip
   ssh ubuntu@"$IP" 'sudo cloud-init status --wait && systemctl is-active quack-on-demand'
   ssh ubuntu@"$IP" 'curl -s http://127.0.0.1:20900/health; curl -s http://127.0.0.1:20900/ready'
   ```

   The container image has no curl; the host has it. `terraform output -raw flightsql_endpoint` prints `<host>:31338`, and `terraform output rest_ui_tunnel` prints the SSH tunnel command for the REST/UI. Then follow [First use](#first-use).

### Deploy a fleet

1. Enter the stack and create the tfvars:

   ```bash
   cd qod-deployment/terraform/ovhcloud/fleet
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars`:

   ```hcl
   service_name            = "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
   operator_cidr           = "203.0.113.4/32"   # SSH to manager 0, and REST with rest_ui_public
   flightsql_allowed_cidrs = ["203.0.113.4/32"] # 31338 and 9494; empty = no client listener
   ssh_public_key          = "ssh-ed25519 AAAA... you@host"
   admin_password          = "change-me-to-a-real-passphrase"

   # worker_count    = 3         # VMs; every VM runs a fleet worker
   # manager_count   = 2         # >= 2, <= worker_count; managers on the first VMs
   # network_mode    = "public"  # "private": the load balancer keeps only its private VIP
   # instance_flavor = "b3-16"   # i1-* for local NVMe spill
   # db_flavor       = "db1-15"  # db1-4 is too small for a fleet
   ```

3. Apply with the same environment as the single node:

   ```bash
   terraform init
   terraform apply
   ```

4. Wait for every VM through the load balancer's SSH listener (manager 0) and jumps from there:

   ```bash
   LB=$(terraform output -raw lb_address)
   ssh ubuntu@"$LB" 'sudo cloud-init status --wait'                   # manager 0
   for ip in $(terraform output -json worker_ips | jq -r '.[]'); do   # every VM
     ssh -J ubuntu@"$LB" ubuntu@"$ip" 'sudo cloud-init status --wait && systemctl is-active qod-haproxy qod-worker'
   done
   ```

   `terraform output manager_ips` lists the manager VMs. In private mode, run this from a host that reaches the private network.

5. Check the fleet from inside a manager container. The fleet commands are superuser-only.

   ```bash
   ssh -t ubuntu@"$LB" sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900   # user admin
   ssh -t ubuntu@"$LB" sudo docker exec -it qod-manager qod fleet servers
   ```

   Every VM should appear as `qodfleet-w<i>`, `reachable` and `approved`. Clients use `terraform output -raw flightsql_endpoint` (TLS, self-signed by default) or `terraform output -raw duckdb_endpoint` (`quack:<lb_address>:9494`). Then follow [First use](#first-use), running the container commands on manager 0.

### First use

A fresh install has no tenant: FlightSQL refuses with `missing tenant scope ... 'tenant' header required` until a tenant, a database and a pool exist. Authentication is the admin user (`admin`, or `admin@localhost.local`) with the `admin_password` from your tfvars. For automation, create a personal access token with `qod auth pat create` after logging in.

1. On the VM (on the fleet: manager 0), inside the manager container, which runs the same `qod` version as the server:

   ```bash
   sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900          # user admin, password = admin_password
   sudo docker exec -it qod-manager qod tenant create acme --display-name Acme
   sudo docker exec -it qod-manager qod database create --tenant acme --name lake   # -> database acme_lake
   sudo docker exec -it qod-manager qod pool create --tenant acme --db acme_lake --pool bi --size 1 --dual 1
   ```

   `--display-name` is required on `tenant create` in 0.14.2. Where the data lands:

   | Setup | Default data path in the env file | Data of `acme_lake` |
   |---|---|---|
   | `ducklake_storage = "local"` | `/srv/qod-data/ducklake/qod` | `/srv/qod-data/ducklake/acme_lake` on the Block Storage volume |
   | `ducklake_storage = "s3"`, and every fleet | `s3://<bucket>/qod` | Expected under `s3://<bucket>/acme_lake` (`terraform output -raw ducklake_bucket`); not yet observed on OVHcloud |

2. From your workstation, log in to the REST API and query over FlightSQL. The REST port must be reachable: either `rest_ui_public = true`, or an SSH tunnel. Forwarding 31338 in the same tunnel keeps FlightSQL working if the edge address `qod login` stores is `localhost`.

   ```bash
   ssh -f -N -L 20900:localhost:20900 -L 31338:localhost:31338 ubuntu@"$IP"   # fleet: ubuntu@"$LB"
   qod login --url http://localhost:20900
   qod sql --tenant acme --pool bi --superuser "SELECT 42"
   ```

   `qod sql` asks for the SQL password, or reads `QOD_PASSWORD`. The certificate is self-signed unless `tls_mode = "provided"` (then set `tls_cert_pem` and `tls_key_pem`); other clients must skip verification against a self-signed edge. See [Clients](../connecting/clients.md), [Tenants and databases](./tenants-databases.md) and [Pools and cohorts](./pools-cohorts.md).

### Operate

**Logs.** QoD itself, then the unit (preflight, database wait, `postgres` database creation, image pull):

```bash
sudo journalctl CONTAINER_NAME=qod-manager -f
```

```bash
sudo journalctl -u quack-on-demand
```

On a local-PostgreSQL single node, `sudo journalctl CONTAINER_NAME=qod-postgres`. On fleet VMs, the same pattern for `CONTAINER_NAME=qod-worker` and `CONTAINER_NAME=qod-haproxy`, and `journalctl -u qod-worker` and `journalctl -u qod-haproxy` for the units.

**Upgrade in place (single node).** Set `QOD_VERSION=<new>` in `/etc/quack-on-demand.env`, then `sudo systemctl restart quack-on-demand`; the unit pulls the new tag once. Set the same `qod_version` in `terraform.tfvars` too: a later rebuild runs whatever tag Terraform renders into cloud-init. Changing `qod_version` there changes the user data and replaces the VM on the next `terraform apply`. Read [Upgrading](../upgrading/to-0-11.md) before a version jump.

**Rolling upgrade (fleet).** Managers one at a time first, then the other VMs: set `QOD_VERSION=<new>` in `/etc/quack-on-demand.env` (managers) and in `/etc/qod/worker.env` (every VM), then `sudo systemctl restart quack-on-demand` and `sudo systemctl restart qod-worker`. Set the same `qod_version` in `terraform.tfvars`, or a later replacement brings back the old tag. Changing it there changes every VM's cloud-init: the next `terraform apply` replaces all VMs, managers included, in one go.

**Rebuild (single node).**

```bash
terraform apply -replace=module.instance.openstack_compute_instance_v2.qod
```

The public IP changes (Ext-Net addresses are not stable across rebuilds; use the Terraform output or DNS). In local modes the Block Storage volume is reattached as is. In the default setup there is nothing on the VM to keep. On the fleet, one VM is `module.vms.openstack_compute_instance_v2.vm[<i>]`.

**Scale the fleet.** Raising `worker_count` adds VMs, which join on boot. Lowering it destroys the highest-numbered VMs without draining them: their nodes stop with them and the managers reassign what they hosted. To move nodes off cleanly first, run `qod fleet drain qodfleet-w<i>` for each VM that will go, then lower `worker_count`, then `qod fleet remove qodfleet-w<i>` (see [Operate the fleet](./deploy-fleet.md#operate-the-fleet)). Changing `manager_count` changes every VM's HAProxy backend list, hence every VM's cloud-init: it replaces all VMs.

**Backups.** In the default setup the catalog is in managed PostgreSQL and the data in Object Storage; the VM holds no state. In either local mode nothing backs the Block Storage volume up: snapshot it yourself.

### Tear down

1. The managed PostgreSQL cluster has deletion protection on by default, so `terraform destroy` refuses it. Set `db_deletion_protection = false`, run `terraform apply`, then `terraform destroy`.
2. The bucket is created without any force-destroy option. Whether OVH refuses to delete a non-empty bucket has not been checked against a real account; if `destroy` fails on it, empty the bucket and run `destroy` again.
3. The Block Storage volume (local modes) is destroyed with no snapshot. Take one first if you need the data.

### Deploy on Kubernetes (MKS)

The stack is [`terraform/ovhcloud/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/ovhcloud/kubernetes); its [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/ovhcloud/kubernetes/README.md) lists every variable and output, and its troubleshooting.

#### MKS prerequisites

- Terraform 1.12 or later, kubectl and jq.
- An OVH Public Cloud project with a vRack (Control Panel, Public Cloud, Private Network; `GET /cloud/project/{serviceName}/vrack` answers).
- OVH API credentials with GET, POST, PUT and DELETE on `/cloud/project/<your project>/*`, in the environment: `OVH_ENDPOINT`, `OVH_APPLICATION_KEY`, `OVH_APPLICATION_SECRET`, `OVH_CONSUMER_KEY`. The MKS stack needs no OpenStack credentials.
- **Room in the region's quotas.** A new project's GRA9 quota is 44 GB of RAM, 34 vCPU and 8 instances, and MKS refuses a node pool that does not fit (`412 InsufficientRAMQuota`). The stack also takes 1 gateway (quota 4), and 1 load balancer and 1 floating IP per exposed Service (quotas 10 and 15).

  | Node pools | RAM | vCPU | Fits 44 GB |
  |---|---|---|---|
  | 1 x c3-8 + 1 x c3-32 (default) | 40 GB | 20 | yes |
  | 1 x c3-8 + 1 x c3-16 (200 GB root disk) | 24 GB | 12 | yes |
  | 2 x c3-8 + 1 x c3-32 (managers on two machines) | 48 GB | 24 | no: raise the quota |
  | 1 x c3-8 + 1 x b3-64 (64 GB of RAM for query pods) | 72 GB | 20 | no: raise the quota |

  To keep a manager when a node goes, raise the quota (Control Panel, Public Cloud, Quota and Regions) and set `system_pool = { nodes = 2 }`.

- **A region and plan.** MKS regions vary per project: `GET /cloud/project/{serviceName}/capabilities/kube/regions`. The Free plan (validated in GRA9) runs in GRA9, SBG5, DE1, UK1, WAW1 and BHS5; its nodes have a public IP, which stays their default route. The Standard plan (`plan = "standard"`, not yet validated by the stack's live test) runs in RBX-A, EU-WEST-PAR, EU-SOUTH-MIL and AP-SOUTH-MUM-1: its nodes have no public IP and egress through the gateway, and the stack gives each query node a floating IP so its S3 traffic uses the node's own bandwidth. Pair `region` and `s3_region`: GRA9 `gra`, SBG5 `sbg`, DE1 `de`, UK1 `uk`, WAW1 `waw`, BHS5 `bhs`, RBX-A `rbx`, EU-WEST-PAR `eu-west-par`, EU-SOUTH-MIL `eu-south-mil`.

#### Configure and apply

1. Go to the stack and write the tfvars. Keep the project id out of files:

   ```bash
   cd qod-deployment/terraform/ovhcloud/kubernetes
   cp terraform.tfvars.example terraform.tfvars
   export TF_VAR_service_name=<project id>
   ```

   ```hcl
   # Who may reach Flight SQL (31338) and DuckDB Quack (9494). Empty = nobody.
   flightsql_allowed_cidrs = ["198.51.100.0/24"]

   # region              = "GRA9"
   # plan                = "free"      # "standard" in RBX-A, EU-WEST-PAR, EU-SOUTH-MIL, AP-SOUTH-MUM-1
   # system_pool         = { flavor = "c3-8", nodes = 1 }    # nodes = 2 once the RAM quota allows
   # query_pool          = { flavor = "c3-32", nodes = 1 }   # never -flex: 50 GB root disk
   # s3_region           = "gra"
   # object_storage_tier = "standard"  # "high_performance": the perf endpoint, 1-AZ regions
   # telemetry_ldp       = { host = "gra1.logs.ovh.com" }   # and TF_VAR_telemetry_ldp_token
   ```

   | Variable | Default | What it does |
   |---|---|---|
   | `service_name` | required | Public Cloud project id. |
   | `flightsql_allowed_cidrs` | `[]` | Who reaches 31338 and 9494. Empty: nobody. |
   | `region` / `plan` | `GRA9` / `free` | MKS region and plan. |
   | `availability_zone` | empty | In a 3-AZ region (EU-WEST-PAR, EU-SOUTH-MIL), for example `eu-west-par-a`: both pools go there. |
   | `system_pool` / `query_pool` | `c3-8` x 1 / `c3-32` x 1 | Node pools; see the quotas above. |
   | `s3_region` | `gra` | Object Storage region, lower case, same location as `region`. |
   | `object_storage_tier` | `standard` | `high_performance`: the `perf` endpoint. |
   | `db_region` | empty | Empty: the datacenter of `region` (GRA for GRA9). |
   | `db_flavor` / `db_version` | `db1-15` / `16` | Managed PostgreSQL flavor and version. |
   | `db_deletion_protection` | `true` | Set `false` before `terraform destroy`. |
   | `lb_snat_cidrs` | null (the subnet) | Address the load balancer delivers clients from. |
   | `rest_ui_public` / `operator_cidr` | `false` / empty | Opens 20900 to `operator_cidr` through a second load balancer. |
   | `qod_version` | `0.16.1` | QoD chart and images. |
   | `manager_replicas` | `2` | Managers in HA mode. |
   | `admin_password` | empty | Empty: generated; read it with `admin_password_command`. |
   | `query_default_cpu` / `query_default_memory` | `2` / `8Gi` | Requests of a query pod that declares none. |
   | `telemetry_destination` | `ovh` | Prometheus and Grafana in the cluster; logs to Logs Data Platform or Loki. Or `in_cluster`, `otlp`, `remote_write`, `none`. |
   | `telemetry_ldp` | null | Logs Data Platform input, with `telemetry_ldp_token`. |

2. Create the stack. It takes about 30 minutes.

   ```bash
   terraform init
   terraform apply
   ```

   The validation runs applied in one pass. If the first apply fails in the Kubernetes or Helm resources (no host, or connection refused) because their providers read a cluster that does not exist yet, create the cluster and its node pools first, then the rest:

   ```bash
   terraform apply -target=ovh_cloud_project_kube_nodepool.system -target=ovh_cloud_project_kube_nodepool.query
   terraform apply
   ```

**Upgrading an existing state.** In December 2026 the OVH API stopped accepting the private subnet's `pn-` network id and the lower-case bucket region the modules used to send. New applies are not affected. A state written before must be migrated once with the repository's `state-migration.jq`, for the MKS stack and for the single-node and fleet stacks alike, before any plan is applied: see [Upgrading an existing state](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/ovhcloud/README.md#upgrading-an-existing-state), which also covers recovering an empty `avnadmin` password.

#### First use on MKS

`kubeconfig_command` writes `./kubeconfig` (gitignored) from the Terraform state: the kubeconfig holds the cluster's admin credentials and is never an output. Then read the admin password from its Secret:

```bash
eval "$(terraform output -raw kubeconfig_command)"
export KUBECONFIG=$PWD/kubeconfig
kubectl -n qod get pods

ADMIN_PASSWORD=$(eval "$(terraform output -raw admin_password_command)")
```

Create a tenant, a database and a pool from a manager pod. The user is `admin`.

```bash
POD=$(kubectl -n qod get pod -l app.kubernetes.io/name=quack-on-demand -o jsonpath='{.items[0].metadata.name}')
# One pod for every call: qod login keeps its session in that pod.
echo "$ADMIN_PASSWORD" | kubectl -n qod exec -i "$POD" -- qod login --url http://127.0.0.1:20900 --password-stdin
kubectl -n qod exec -i "$POD" -- qod tenant create acme --display-name Acme
kubectl -n qod exec -i "$POD" -- qod database create --tenant acme --name lake
kubectl -n qod exec -i "$POD" -- qod pool create --tenant acme --db acme_lake --pool bi --size 1 --dual 1
```

The first query pod pulls its image: the pool answers after a minute or two. The admin UI is behind a port-forward: run `$(terraform output -raw admin_ui_command)`, then open `http://127.0.0.1:20900/ui/`.

**Flight SQL.** The manager image has no ADBC driver, so `qod sql` runs on your machine. Log in through the port-forward; `qod sql` then reaches the load balancer, `lb_address`, from an address in `flightsql_allowed_cidrs`.

```bash
eval "$(terraform output -raw admin_ui_command)" &       # port-forward 20900
sleep 3
qod login --url http://127.0.0.1:20900 --password-stdin <<< "$ADMIN_PASSWORD"
echo "$ADMIN_PASSWORD" | qod sql --tenant acme --pool bi --superuser "SELECT 42"
kill %1
```

**DuckDB** connects through the load balancer on 9494 and pins the self-signed certificate:

```bash
terraform output -raw lb_address
terraform output -raw tls_cert_pem | openssl x509 -noout -fingerprint -sha256 | cut -d= -f2
```

```sql
ATTACH 'quack:<lb_address>:9494' AS qod (TYPE quack,
  TOKEN 'tenant=acme&pool=bi&user=admin&password=<password>&superuser=true',
  SSL_FINGERPRINT '<fingerprint>');
```

**Pin pools to the query nodes.** A pool runs its query pods anywhere until its cohort carries a placement. The `query_pool_placement` output is the placement of the query node pool:

```bash
terraform output -raw query_pool_placement      # the placement block
kubectl -n qod exec "$POD" -- qod manifest export > manifest.yaml
# under the pool, add:
#   cohorts:
#     - placement: <the block above>
#       distribution: { writeonly: 0, readonly: 0, dual: 1 }
kubectl -n qod exec -i "$POD" -- qod manifest import - < manifest.yaml
```

**Warm queries.** QoD 0.16.1 opens every query node with DuckDB's external file cache off, so a query pod reads the Parquet files from Object Storage again on every query. Only a superuser can turn the cache on, per pool, through its initSql; see [Warm queries on GCS](./deploy-cloud-gcp.md#warm-queries-on-gcs) for the command and the trade-off.

#### `high_performance`: the perf endpoint

| `object_storage_tier` | Endpoint | Class of the files QoD writes |
|---|---|---|
| `standard` | `https://s3.<s3_region>.io.cloud.ovh.net` | Standard |
| `high_performance` | `https://s3.<s3_region>.perf.cloud.ovh.net` | High Performance |

High Performance is a class of each object, not a kind of bucket: the same bucket, user and keys serve both endpoints. DuckDB sends no storage class, so the endpoint decides it: an object written through `perf` lands in High Performance, and reads back through `io` as `EXPRESS_ONEZONE`.

- OVH keeps the `perf` endpoint "for backward compatibility purposes only" and recommends `io`. If OVH retires it, `high_performance` will need a client that asks for `EXPRESS_ONEZONE` through `io`, which DuckDB does not do today.
- High Performance does not exist in eu-west-par and eu-south-mil: the plan refuses it there.

#### Telemetry: Prometheus, Grafana and Logs Data Platform

With `telemetry_destination = "ovh"` (the default), metrics go to Prometheus in the cluster, with Grafana and QoD's dashboard: OVH offers no metrics ingestion for customer workloads yet. Logs go to Logs Data Platform when you configure a stream, otherwise to Loki in the cluster.

```bash
$(terraform output -raw grafana_command)          # then http://127.0.0.1:3000, user admin
eval "$(terraform output -raw grafana_password_command)"
```

The QoD dashboard is in the QoD folder. With Loki, logs are in Explore, data source Loki, label `k8s_namespace_name="qod"`. To send the logs to Logs Data Platform instead:

1. Order a Logs Data Platform service in the OVHcloud Control Panel (Terraform cannot create the service itself).
2. Create a data stream for QoD (Control Panel, or the `ovh_dbaas_logs_output_graylog_stream` resource). Copy its write token (`X-OVH-TOKEN`) and the cluster host from its connection info, for example `gra1.logs.ovh.com`.
3. Set `telemetry_ldp = { host = "gra1.logs.ovh.com" }`, export `TF_VAR_telemetry_ldp_token=<write token>`, and apply.

The collector then ships the container logs as RFC 5424 syslog over TLS (port 6514), with the token in the structured data, and Loki is not installed. Search them in your Logs Data Platform's Graylog or OpenSearch Dashboards; Grafana keeps the Prometheus data source only. For the QoD metrics themselves, see [Observability](./observability.md).

#### Tear down the MKS stack

```bash
terraform apply -var db_deletion_protection=false   # with the default true
terraform destroy
```

This deletes the catalog and every file in the bucket (the provider empties it first). Destroy goes in this order: the QoD Services, with their Octavia load balancers and floating IPs, and the namespaces; a 90-second wait so the Cinder driver deletes the released volumes; the node pools and the cluster; the database; the bucket and its user; then the gateway, the subnet and the network.

A load balancer can get stuck in PROVISIONING or ERROR (an OVH-side conflict was seen during validation), and its Service then never goes: the cloud controller's finalizer cannot delete such a load balancer. Delete the load balancer and its floating IP through the OVH API or the Control Panel; the finalizer then clears by itself, and `terraform destroy` can finish. Do not remove the finalizer by hand.

### Status

As of QoD 0.14.2, both OVHcloud stacks are tested with mocks only.

| Check | Single node | Fleet |
|---|---|---|
| `terraform validate` | Passes | Passes |
| `terraform test` against mock providers | 11 runs pass (setup options, input guards) | 11 runs pass (fleet shape, listeners, private mode, size guards, input guards) |
| Rendered cloud-init through `bash -n` and shellcheck | Not reported | Passes for a manager VM and a worker-only VM |
| Real `terraform apply` on OVHcloud | Not run | Not run |

Not yet proven by a real apply:

- Single node: the Block Storage device discovery, the private-mode gateway and config drive, the Docker daemon settings, the `avnadmin` password reset and the creation of the `postgres` database.
- Fleet: Octavia `allowed_cidrs` on OVH, the floating IP on the load balancer VIP through the Public Cloud Gateway's router, the `db1-15` flavor on the `essential` plan, the HA failover of the managers in fleet mode, and the `/health` path of the health checks.

The first-use sequence above was verified end to end on another cloud with the same image (Google Cloud, single node, 2026-11-25). Treat the single-node and fleet stacks as ready for a first real apply, not as a validated production deployment.

**MKS.** `terraform test` runs against mocked providers. The stack's live test, `tests/smoke.sh`, creates the whole stack in a real project, runs its checks, destroys everything and proves through the OVH API that nothing is left. It passed on 2026-12-02 in GRA9 (Free plan, Kubernetes v1.36.6, 1 x c3-8 + 1 x c3-32), once per `object_storage_tier`, in about 30 minutes each:

| Item | `standard` | `high_performance` |
|---|---|---|
| Apply in one pass; query node tainted, with a 415 GB root disk | passed | passed |
| Managers' Kubernetes API egress narrowed to `10.3.0.1/32` on 443 and 6443 | passed | passed |
| Catalog: node in region GRA, private, `ip_restrictions` exactly the subnet | passed | passed |
| Address the pods see behind Octavia | an address in the subnet, not the gateway's | same |
| Flight SQL creates and counts a table, and DuckDB over Quack with TLS, through the load balancer | passed | passed |
| Storage class of the files QoD writes | Standard | `EXPRESS_ONEZONE` (High Performance) |
| Prometheus and Loki receive data, both Grafana data sources work, a foreign pod is refused | passed | passed |
| Loss of a manager, allow-list refusal, client NodePorts closed on the nodes' public IPs | passed | passed |
| Teardown: the OVH API lists nothing the run created | passed | passed |

Logs Data Platform was not part of these runs. The runs also prove, live, the shared OVH modules that the single-node and fleet stacks use: the subnet on the network's OpenStack UUID, the bucket in the upper-case region, and the `avnadmin` password reset at creation. Not verified: the single-node and fleet stacks pass their OpenStack region (`GRA11`) as the database node's region, while the API lists PostgreSQL per datacenter (`GRA`, `SBG`...); the MKS stack maps its region to the datacenter for that reason, and the other two may need the same mapping.
