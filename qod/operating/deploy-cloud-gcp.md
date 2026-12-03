---
id: deploy-cloud-gcp
title: "Google Cloud: single node, fleet and GKE with Terraform"
sidebar_label: Google Cloud
description: "Deploy quack-on-demand on Google Cloud with Terraform: one VM with Cloud SQL and a GCS bucket, a fleet of VMs with active-active managers behind a passthrough load balancer, or a GKE cluster with the QoD Helm chart, Anywhere Cache and Cloud Monitoring."
keywords: ["google cloud", "gcp", "terraform", "compute engine", "cloud sql", "gcs", "iap", "duckdb deployment", "fleet", "gke", "kubernetes", "helm", "anywhere cache", "cloud monitoring", "workload identity"]
---

Audience: platform engineer deploying quack-on-demand (QoD) into a Google Cloud project.
Scenario: one VM for evaluation or a small team, a fleet of VMs with at least two managers for high availability, or a GKE cluster, each built with one `terraform apply`.

The Terraform lives in the [`starlake-ai/qod-deployment`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/gcp) repository, folder `terraform/gcp/`. QoD runs on Google Cloud in three shapes, one stack each:

| Stack | Folder | What you get |
|---|---|---|
| Single node | [`terraform/gcp/single-node`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/gcp/single-node) | One Compute Engine VM running the manager and its nodes (local runtime) |
| Fleet | [`terraform/gcp/fleet`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/gcp/fleet) | `worker_count` VMs, each running a fleet worker, with managers on the first `manager_count` of them, behind a passthrough Network Load Balancer |
| Kubernetes (GKE) | [`terraform/gcp/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/gcp/kubernetes) | A GKE cluster running two managers in HA, which start one pod per DuckDB node (the Kubernetes runtime), behind a passthrough load balancer |

The single-node and fleet stacks run the pinned `starlakeai/quack-on-demand` Docker image under systemd, on the host network, with no Kubernetes. They share the modules in `terraform/gcp/modules/` (network, postgres, storage, instance, disk, fleet-vm, fleet-lb, fleet-firewall). The GKE stack installs the published QoD Helm chart with the shared module [`terraform/modules/qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes); see [Kubernetes deployment](./deploy-kubernetes.md) for the runtime.

## Architecture

### Single node

The default setup is `ducklake_storage = "s3"`, `postgres_mode = "managed"`, `network_mode = "public"`:

```diagram
title: QoD on a single Google Cloud VM, with Cloud SQL and a GCS bucket
zones:
  project: {label: Google Cloud project}
  vpc: {label: VPC qod-vpc, detail: subnet 10.42.0.0/24, in: project}
nodes:
  clients: {label: SQL clients, kind: client, detail: flightsql_allowed_cidrs}
  operator: {label: Operator, kind: person, detail: operator_cidr}
  vm: {label: qod-manager VM, kind: server, accent: true, in: vpc, detail: ["e2-standard-4, Ubuntu 24.04", "static external IP, no service account", "quack-on-demand.service (Docker)", ":31338 FlightSQL, TLS", ":20900 REST and UI, closed by default"]}
  sql: {label: Cloud SQL for PostgreSQL 16, kind: database, in: project, detail: ["private IP only, TLS required", control plane and DuckLake catalogs]}
  gcs: {label: GCS bucket, kind: bucket, in: project, detail: [qod-ducklake-xxxx, S3-compatible XML API, HMAC key of a bucket-scoped account]}
edges:
  - "clients -> vm: 31338"
  - "operator -> vm: 22 SSH, tunnel to 20900"
  - "vm -> sql: 5432 Private Service Access"
  - "vm -> gcs: HTTPS storage.googleapis.com"
```

In this setup the VM holds no durable state: the catalog is in Cloud SQL and the data is in the bucket. Only scratch (DuckDB spill) lives on the VM.

Three variables change the shape of the stack. Defaults come first:

| Variable | Value | What it changes on Google Cloud |
|---|---|---|
| `ducklake_storage` | `s3` (default) | Creates a GCS bucket `<name_prefix>-ducklake-<random>` (uniform bucket-level access, public access prevention enforced, not `force_destroy`), a service account `<name_prefix>-ducklake` with `roles/storage.objectAdmin` on that bucket only, and an HMAC key for it. QoD reaches the bucket through `https://storage.googleapis.com` with that key. Default data path: `gs://<bucket>/qod`. |
| | `local` | No bucket. Creates a persistent disk `<name_prefix>-data` (`data_volume_type`, default `pd-balanced`, `data_volume_size_gb`, default 100), attached as device `qod-data` and mounted at `/srv/qod-data` (ext4). DuckLake data goes under `/srv/qod-data/ducklake`. |
| `postgres_mode` | `managed` (default) | Creates Cloud SQL for PostgreSQL 16 (Enterprise edition, zonal, `db_tier` default `db-custom-1-3840`, `db_disk_size_gb` default 10 with autoresize, automated backups on), private IP only through Private Service Access, `ssl_mode = ENCRYPTED_ONLY`. A `qod` database and a `qod` user are created through the API. |
| | `local` | No Cloud SQL. A `postgres:16.16` container (`local_postgres_image`) runs as the `qod-postgres` systemd unit, listens on 127.0.0.1:5432 only, and keeps its data in `/srv/qod-data/postgres` on the persistent disk. |
| `network_mode` | `public` (default) | The VM gets a static external IP (`<name_prefix>-manager`). |
| | `private` | No external IP. A Cloud Router and Cloud NAT give the VM egress. You reach it through IAP, a VPN or a peered network. |

Either local mode creates the persistent disk. It is a separate resource from the VM, so it survives a VM replacement. It is destroyed by `terraform destroy`.

What the stack creates:

| Resource | Default | Notes |
|---|---|---|
| Project services | Compute; plus Cloud SQL Admin and Service Networking for `managed`; plus Storage and IAM for `s3` | Left enabled on destroy |
| VPC and subnet | `<name_prefix>-vpc`, `<name_prefix>-subnet`, `subnet_cidr = "10.42.0.0/24"` | Custom VPC, no auto subnets, Private Google Access on |
| Firewall rules | `<name_prefix>-ssh`, `<name_prefix>-flightsql`, `<name_prefix>-rest-ui` | The last two exist only when enabled (see [Network and security](#network-and-security)) |
| VM | `<name_prefix>-manager`, `machine_type = "e2-standard-4"`, image `ubuntu-os-cloud/ubuntu-2404-lts-amd64` | 30 GB `pd-balanced` boot disk, Shielded VM (secure boot, vTPM, integrity monitoring), no service account |
| Local SSDs | `local_ssd_count = 0` | 375 GB NVMe each, RAID0 when several, mounted at `/mnt/nvme` for DuckDB spill. e2 types cannot carry local SSDs: pick an n2, n2d or c3 type |
| Cloud SQL | `<name_prefix>-pg-<random>`, `db-custom-1-3840` | `postgres_mode = "managed"` only |
| GCS bucket, service account, HMAC key | | `ducklake_storage = "s3"` only |
| Persistent disk | `<name_prefix>-data`, 100 GB `pd-balanced` | Either local mode |

`name_prefix` defaults to `qod`. The VM runs QoD `qod_version = "0.14.2"`. DuckDB gets `duckdb_memory_fraction = 0.6` of the VM's RAM as `memory_limit`; the JVM manager gets most of the rest.

### Fleet

```diagram
title: QoD fleet on Google Cloud, VMs behind a passthrough load balancer
zones:
  subnet: {label: Subnet, detail: "10.42.0.0/24, no external IPs"}
nodes:
  clients: {label: SQL clients, kind: client, detail: flightsql_allowed_cidrs}
  operator: {label: Operator, kind: person, detail: IAP 35.235.240.0/20}
  lb: {label: Passthrough Network Load Balancer, kind: balancer, detail: ["external IP (public) or internal .5 (private)", ":31338 FlightSQL, :9494 DuckDB", ":20900 when rest_ui_public", "health check GET /health on :20900"]}
  vm0: {label: VM 0, kind: server, accent: true, in: subnet, detail: ["qod-w0, 10.42.0.10", qod-manager, "qod-worker, node :21900", "qod-haproxy 127.0.0.1:20990"]}
  vm1: {label: VM 1, kind: server, accent: true, in: subnet, detail: ["qod-w1, 10.42.0.11", qod-manager, "qod-worker, node :21900", "qod-haproxy 127.0.0.1:20990"]}
  vm2: {label: VM 2 and up, kind: server, accent: true, in: subnet, detail: ["qod-w2, 10.42.0.12", "qod-worker, node :21900", "qod-haproxy 127.0.0.1:20990"]}
  nat: {label: Cloud NAT, kind: gateway, detail: egress}
  sql: {label: Cloud SQL for PostgreSQL 16, kind: database, detail: "private IP, TLS required"}
  gcs: {label: GCS bucket, kind: bucket, detail: "HMAC key, bucket-scoped"}
edges:
  - clients -> lb
  - "lb -> vm0: client ports"
  - "lb -> vm1: client ports"
  - "operator -> vm0: 22 IAP"
  - "vm2 -> vm0: 20900 heartbeats"
  - vm2 -> vm1
  - vm0 -> sql
  - vm1 -> sql
  - vm0 -> gcs
  - vm1 -> gcs
  - "vm2 -.-> nat: egress, every VM"
```

- **qod-manager** runs on VMs `0 .. manager_count-1` with `QOD_RUNTIME_TYPE=fleet` and `QOD_HA_ENABLED=true`. Every replica serves clients. The leader, elected through PostgreSQL, runs reconciliation and maintenance. Each replica advertises its own `QOD_INTERNAL_URL` (`http://<its IP>:20901`) for node verdict calls. See [High availability](./deploy-fleet.md#high-availability).
- **qod-worker** runs on every VM: `qod fleet join`, one fleet server named `<name_prefix>-w<i>` and one quack node on `<VM IP>:21900`.
- **qod-haproxy** runs on every VM: a local TCP proxy on `127.0.0.1:20990` over every manager's REST port 20900, health-checked on `/health`. The worker's `QOD_MANAGER_URL` is this proxy, so heartbeats keep reaching a live manager when one is down.
- Only the manager VMs sit behind the load balancer (an unmanaged instance group in one zone; every fleet VM shares that zone).

Defaults:

| Variable | Default | Rule |
|---|---|---|
| `worker_count` | `3` | 2 to 200. Every VM runs a worker. |
| `manager_count` | `2` | At least 2, at most `worker_count`. Managers run on the first VMs. |
| `machine_type` | `e2-standard-4` | Every VM (4 vCPU, 16 GB). |
| `local_ssd_count` | `0` | Per VM, for DuckDB spill. |
| `db_tier` | `db-custom-2-7680` | 2 vCPU, 7.5 GB. |
| `db_max_connections` | `400` | At least 200, or `null` for the tier default. Every node holds its own catalog connections. |
| `duckdb_memory_fraction` | `0.5` | Lower than on a single node: on manager VMs the node shares RAM with the JVM. |
| `haproxy_image` | `haproxy:3.0.31` | Exact patch versions only. |
| `network_mode` | `public` | `public`: the load balancer has a regional external IP. `private`: internal load balancer at host 5 of the subnet. The VMs never have external IPs and always use Cloud NAT. |

The fleet always uses Cloud SQL and a GCS bucket: it has no `ducklake_storage` or `postgres_mode` variable and no data disk. The VMs hold no durable state.

**Credentials on the VMs.** Only manager VMs receive the PostgreSQL password, the HMAC key, the admin password and the TLS material. A worker-only VM holds the join token (`QOD_FLEET_JOIN_TOKEN` in `/etc/qod/worker.env`) and nothing else: the manager sends the PostgreSQL and storage settings and keys in each assignment (see [Object-store keys come from the manager](./deploy-fleet.md#object-store-keys-come-from-the-manager)). Joins are auto-approved from the fleet subnet only (`QOD_FLEET_AUTO_APPROVE=<subnet_cidr>`).

**Deterministic addresses.** VM `i` gets the fixed internal IP of host `10+i` of `subnet_cidr` (10.42.0.10, 10.42.0.11, ...), managers first. Cloud-init can therefore name every manager before any VM exists. In private mode the internal load balancer takes host 5 (10.42.0.5).

### Network and security

Both stacks create a custom VPC, which denies all ingress by default. The firewall rules below are the only way in. They target the network tag `qod-manager` (single node) or `qod-fleet` (fleet).

| Port | Service | Single node | Fleet |
|---|---|---|---|
| 31338 | FlightSQL, TLS | `flightsql_allowed_cidrs` (rule `<name_prefix>-flightsql`). No rule at all while the list is empty. | Forwarded by the load balancer to the managers. Rule `<name_prefix>-fleet-clients` admits `flightsql_allowed_cidrs`, plus the fleet subnet and Google's health-check ranges. |
| 9494 | DuckDB `quack:` front door | Not opened. | Same as 31338. |
| 20900 | REST API and admin UI | Closed. With `rest_ui_public = true`, open to `operator_cidr` (rule `<name_prefix>-rest-ui`). | Fleet subnet (worker heartbeats), Google's health-check ranges (load balancer health check). Forwarded by the load balancer and open to `operator_cidr` only when `rest_ui_public = true`. |
| 22 | SSH | `operator_cidr` | IAP range `35.235.240.0/20` only. |
| 20901 | Manager internal listener (HA, node verdicts) | Not used. | Fleet subnet only. |
| 21900 | Fleet node port, dialed by the managers | Not used. | Fleet subnet only. |
| 20990 | Local heartbeat proxy | Not used. | 127.0.0.1 only. |
| 5432 | PostgreSQL | Cloud SQL private IP over Private Service Access, TLS required; or the local container on 127.0.0.1. | Cloud SQL private IP, TLS required. |

Google's health-check ranges are `35.191.0.0/16`, `130.211.0.0/22`, `209.85.152.0/22` and `209.85.204.0/22` (rule `<name_prefix>-fleet-health-checks`, ports 20900, 31338 and 9494).

**Where source filtering happens.** The fleet load balancer is a passthrough (L4) Network Load Balancer: the client connection reaches a manager with its source address unchanged. Filtering therefore happens in the VPC firewall rules on the VMs, not on the load balancer.

**SSH path.** On a public single node, SSH to the external IP from `operator_cidr`. On a private single node, set `operator_cidr = "35.235.240.0/20"` and SSH through IAP (`gcloud compute ssh ... --tunnel-through-iap`), or reach the internal IP from a VPN or peered network. On the fleet, SSH always goes through IAP. The SSH key is set in instance metadata for the `ubuntu` user; project-wide SSH keys are blocked and OS Login is off.

**Secrets.** Terraform never outputs a secret. On the host they live in root-only (mode 600) env files that Docker hands to the containers:

| File | Where | Holds |
|---|---|---|
| `/etc/quack-on-demand.env` | Single node; every manager VM | `QOD_ADMIN_PASSWORD`, `QOD_PG_PASSWORD`, `QOD_S3_ACCESS_KEY_ID` and `QOD_S3_SECRET_ACCESS_KEY` (HMAC key), `QOD_SESSION_JWT_SECRET`, `QOD_FLEET_JOIN_TOKEN` (fleet) |
| `/etc/qod-postgres.env` | Single node with `postgres_mode = "local"` | Local PostgreSQL superuser password |
| `/etc/qod/worker.env` | Every fleet VM | `QOD_FLEET_JOIN_TOKEN` |

The env file also carries a generated `QOD_API_KEY`. QoD 0.14.2 no longer accepts a static API key (it logs a warning at boot), so do not use it to sign in. Sign in as the admin user with `admin_password` (see [First use](#first-use)).

The same secrets travel in the instance's `user-data` metadata. Anyone who can read the instance in the project (for example with `roles/viewer`, through the console or `gcloud compute instances describe`) can see them. Run the stack in a project whose readers you trust with these secrets.

**Metadata lockdown.** On the VM, cloud-init installs an nftables rule that drops TCP port 80 to `169.254.169.254` for every process that is not root. Container processes run as non-root uids on the host network, so the rule covers them too. DNS (53) and NTP (123) on the same address stay open, because non-root daemons (systemd-resolved, chrony) need them. The VMs carry no Google service account, so there is no access token to steal from the metadata server either.

**Docker.** The daemon runs with `"bridge": "none"`, `"iptables": false` and logs to journald. Every container uses the host network, so Docker publishes nothing that could bypass the host filter.

For the node-side controls that apply on every deployment, see [Hardening](./hardening.md). For TLS certificates, see [TLS](./tls.md).

### Kubernetes (GKE)

The stack [`terraform/gcp/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/gcp/kubernetes) creates a VPC, a zonal GKE Standard cluster with two node pools, Cloud SQL for the catalogs and a GCS bucket for the DuckLake files, then installs QoD with the shared module [`qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes). Only the telemetry collector has a Google identity; QoD reaches the bucket with an HMAC key scoped to it. The stack's [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/gcp/kubernetes/README.md) is the full reference, with the [full architecture diagram](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/gcp/kubernetes/architecture.svg).

```diagram
title: QoD on GKE, with Cloud SQL for the catalogs, GCS for the DuckLake files and Cloud Monitoring and Logging for telemetry
zones:
  vpc: {label: VPC, detail: "private nodes, Cloud NAT"}
  gke: {label: GKE Standard, detail: "zonal, Dataplane V2", in: vpc}
  sys: {label: System pool, detail: 2 x e2-standard-4, in: gke}
  query: {label: Query pool, detail: "1 x c3-standard-4-lssd, tainted", in: gke}
nodes:
  clients: {label: SQL clients, detail: flightsql_allowed_cidrs, kind: client}
  op: {label: Operator, detail: [operator_cidr, through the GKE API], kind: person}
  lb: {label: Passthrough load balancer, detail: [Service qod-client, keeps the client IP], kind: balancer}
  mgr: {label: QoD managers, detail: [2 replicas, HA], kind: service, accent: true, in: sys}
  pods: {label: Query pods, detail: [one DuckDB node each, spill on local SSD], kind: service, accent: true, in: query}
  otel: {label: OTel Collector, detail: [DaemonSet, Workload Identity], kind: metrics, in: gke}
  sql: {label: Cloud SQL PostgreSQL 16, detail: [private IP only, TLS required], kind: database}
  cache: {label: Anywhere Cache, detail: [query zone, high_performance], kind: service, dashed: true}
  gcs: {label: GCS bucket, detail: DuckLake Parquet files, kind: bucket}
  mon: {label: Cloud Monitoring and Logging, detail: [Managed Service for Prometheus, log qod], kind: metrics}
edges:
  - "clients -> lb: 31338, 9494 Flight SQL, Quack, TLS"
  - "lb -> mgr"
  - "op -> mgr: 20900 kubectl port-forward"
  - "mgr -> pods: 8080 started through the API"
  - "mgr -> sql: 5432 Private Service Access"
  - "pods -> sql: 5432"
  - "pods -> gcs: 443 S3 XML API, HMAC key"
  - "pods -.-> cache: reads"
  - cache -.-> gcs
  - "otel -> mon: metrics, logs"
```

What the stack creates, with the defaults:

| Part | Resources and defaults |
|---|---|
| Network | A VPC with one subnet for the nodes (`10.10.0.0/20`, `subnet_cidr`) and named ranges for the Pods (`10.20.0.0/14`) and Services (`10.24.0.0/20`). Cloud NAT for image pulls, Private Google Access for GCS and Google's APIs, and a Private Service Access peering for Cloud SQL. |
| Cluster | A zonal GKE Standard cluster in `<region>-b` (`zone`), `REGULAR` channel: Dataplane V2 (NetworkPolicy enforced), Workload Identity, private nodes, and a public control-plane endpoint that only `operator_cidr` and `api_authorized_cidrs` reach. No default node pool, which needs GKE 1.36.4-gke.1469000 or later. GKE's own agent ships system logs only. |
| System pool | 2 x `e2-standard-4` (`system_machine_type`, `system_node_count`): the managers, the collector, GKE's own pods. |
| Query pool | 1 x `c3-standard-4-lssd` (`query_machine_type`, `query_node_count`), tainted `qod.starlake.ai/query=true:NoSchedule` and labelled `qod.starlake.ai/pool=query`. Its container layers and `emptyDir` volumes, where query pods spill, are on the local SSD (`query_local_ssd_count`, the count the `-lssd` type carries). |
| Catalog | Cloud SQL for PostgreSQL 16, `db-custom-2-7680` (`db_tier`) with `max_connections` 400 (`db_max_connections`), private IP only, TLS required. The `qod` user is in `cloudsqlsuperuser` (CREATEDB and CREATEROLE, never SUPERUSER). |
| DuckLake data | A GCS bucket, a service account allowed on that bucket only, and an HMAC key for it. QoD reaches the bucket through GCS's S3-compatible XML API: data path `s3://<bucket>/qod/`, endpoint `storage.googleapis.com`, region `auto`, path-style URLs. With `high_performance`, an Anywhere Cache in the query pool's zone. |
| QoD | The QoD 0.16.1 Helm chart (`qod_version`), 2 managers in HA (`manager_replicas`), TLS on Flight SQL and Quack, the chart's and the module's NetworkPolicies. |
| Telemetry | `google_cloud` (default): an OpenTelemetry Collector DaemonSet ships metrics to Managed Service for Prometheus and logs to Cloud Logging. |

Security, as the stack sets it:

- **Kubernetes API**: private nodes, and a public endpoint that answers `operator_cidr` and `api_authorized_cidrs` only. The managers reach the API at the control plane's private endpoint and the `kubernetes` ClusterIP, on 443 only.
- **Identities**: pods see the GKE metadata server, never the node's service account, which holds only `roles/container.defaultNodeServiceAccount`. Only the collector has a Google identity. QoD's Kubernetes service account, which the query pods share and which run user SQL, has none: GCS access is the bucket-scoped HMAC key, and query pods never reach the metadata server.
- **Why HMAC**: keyless access is not possible with QoD 0.16.1. DuckDB 2.0's httpfs signs GCS requests with HMAC keys only, and the query pods would share any Google identity given to QoD. The data path is `s3://`, not `gs://`: chart 0.16.1 passes the key to QoD only for an `s3://` path. A database's data sits at the bucket root next to `qod/`, which is why the service account holds `roles/storage.objectAdmin` on the whole bucket.
- **Catalog**: Cloud SQL has no public IP. The managers' and query pods' egress on 5432 is narrowed to its private IP.
- **Clients**: nothing is reachable from outside until `flightsql_allowed_cidrs` is set. GKE turns the Services' `loadBalancerSourceRanges` into `k8s-fw-*` firewall rules within about 15 seconds, and the load balancer keeps the client IP for the NetworkPolicy.
- **Secrets**: the Terraform state holds the HMAC secret and every generated password; the HMAC key is also in the `qod-s3` Secret. Keep the state local and out of Git, or in an encrypted remote backend.

## How to

### Prerequisites

- Terraform 1.7 or later (`required_version = ">= 1.7"`, provider `hashicorp/google ~> 6.0`).
- The `gcloud` CLI, for SSH through IAP and for reading outputs from the VMs. The fleet's wait loop also uses `jq`.
- The `qod` CLI on your workstation, at the server's version: `uv tool install qod==0.14.2`.
- A Google Cloud project and an identity allowed to enable services and to create Compute Engine, Cloud SQL, Storage and IAM resources in it.
- Credentials from the environment, never from tfvars: Application Default Credentials (`gcloud auth application-default login`), or a key file named by `GOOGLE_APPLICATION_CREDENTIALS`.
- To SSH through IAP (private single node, every fleet), your account must be allowed to use IAP TCP forwarding in the project.

The stacks enable the APIs they need themselves (Compute; Cloud SQL Admin and Service Networking; Storage and IAM) and leave them enabled on destroy. Check your regional CPU quota before a fleet: the default is 3 x e2-standard-4, 12 vCPUs.

The GKE stack has prerequisites of its own: see [Deploy on Kubernetes (GKE)](#deploy-on-kubernetes-gke).

### Deploy a single node

1. Get the code and go to the stack:

   ```bash
   git clone https://github.com/starlake-ai/qod-deployment.git
   cd qod-deployment/terraform/gcp/single-node
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars`. The required variables have no default:

   ```hcl
   project                 = "my-project-id"
   operator_cidr           = "203.0.113.4/32"     # your IP; 35.235.240.0/20 for IAP in private mode
   flightsql_allowed_cidrs = ["203.0.113.4/32"]   # empty = nobody reaches FlightSQL
   ssh_public_key          = "ssh-ed25519 AAAA... you@host"
   admin_password          = "change-me-to-a-real-passphrase"   # >= 12 chars, never "admin"

   # region = "europe-west1"   # zone defaults to "<region>-b"

   # Setup options (defaults shown)
   # ducklake_storage    = "s3"       # or "local": persistent disk at /srv/qod-data
   # postgres_mode       = "managed"  # or "local": PostgreSQL container on 127.0.0.1
   # network_mode        = "public"   # or "private": no external IP, Cloud NAT egress
   # data_volume_size_gb = 100        # created when either local mode is used

   # rest_ui_public = false           # true opens 20900 to operator_cidr
   ```

   For production, set `tls_mode = "provided"` with `tls_cert_pem` and `tls_key_pem`; the default `self-signed` makes clients skip certificate verification.

3. Apply:

   ```bash
   terraform init
   terraform apply
   ```

   With `postgres_mode = "managed"`, Cloud SQL is the longest part of the apply.

4. Wait for cloud-init and check the service:

   ```bash
   IP=$(terraform output -raw manager_public_ip)     # private mode: manager_private_ip
   ssh ubuntu@"$IP" 'sudo cloud-init status --wait && systemctl is-active quack-on-demand'
   ssh ubuntu@"$IP" 'curl -s http://127.0.0.1:20900/health; curl -s http://127.0.0.1:20900/ready'
   ```

   In private mode, SSH through IAP instead:

   ```bash
   gcloud compute ssh ubuntu@$(terraform output -raw manager_instance) --tunnel-through-iap
   ```

5. Get the client endpoints:

   ```bash
   terraform output -raw flightsql_endpoint   # <ip>:31338, TLS
   terraform output -raw rest_ui_tunnel       # ssh -L 20900:localhost:20900 ubuntu@<ip>
   ```

6. Continue with [First use](#first-use).

With `ducklake_storage = "local"` there is no bucket: DuckLake data goes under `/srv/qod-data/ducklake/<database>`.

### Deploy a fleet

1. Go to the stack and copy the example:

   ```bash
   cd qod-deployment/terraform/gcp/fleet
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars`:

   ```hcl
   project                 = "my-project-id"
   operator_cidr           = "203.0.113.4/32"     # REST/UI through the LB when rest_ui_public; SSH always uses IAP
   flightsql_allowed_cidrs = ["203.0.113.4/32"]   # who reaches 31338 and 9494 through the LB
   ssh_public_key          = "ssh-ed25519 AAAA... you@host"
   admin_password          = "change-me-to-a-real-passphrase"   # the same on every manager

   # worker_count  = 3          # fleet VMs; each runs a worker
   # manager_count = 2          # at least 2, at most worker_count
   # network_mode  = "public"   # or "private": internal load balancer
   # rest_ui_public = false     # true forwards 20900 on the LB, open to operator_cidr
   ```

   With `tls_mode = "provided"` the certificate should name the load balancer address.

3. Apply:

   ```bash
   terraform init
   terraform apply
   ```

4. Wait for cloud-init on every VM, through IAP (use the zone you deployed to, `<region>-b` by default):

   ```bash
   for vm in $(terraform output -json vm_names | jq -r '.[]'); do
     gcloud compute ssh "ubuntu@$vm" --zone europe-west1-b --tunnel-through-iap -- 'sudo cloud-init status --wait'
   done
   ```

5. Get the client endpoints:

   ```bash
   terraform output -raw lb_address
   terraform output -raw flightsql_endpoint   # <lb>:31338, TLS
   terraform output -raw duckdb_endpoint      # quack:<lb>:9494, for ATTACH 'quack:<lb>:9494'
   terraform output -raw ssh_manager0         # gcloud compute ssh ... --tunnel-through-iap
   ```

6. Check that every VM joined. On manager 0:

   ```bash
   $(terraform output -raw ssh_manager0)
   sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900   # user admin, password = admin_password
   sudo docker exec -it qod-manager qod fleet servers
   ```

   Every VM should be listed as `<name_prefix>-w<i>`, `reachable` and `approved`. See [Operate the fleet](./deploy-fleet.md#operate-the-fleet) for the fields.

7. Continue with [First use](#first-use), run against a manager.

In `network_mode = "private"` the load balancer address is internal: reach it from the VPC, a VPN or a peered network.

### First use

A fresh install has no tenant. FlightSQL refuses every query with `missing tenant scope ... 'tenant' header required` until a tenant, a database and a pool exist. Create them from inside the manager container, which ships the `qod` CLI at the server's version:

```bash
# on the VM (single node) or on a manager VM (fleet)
sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900          # user admin, password = admin_password
sudo docker exec -it qod-manager qod tenant create acme --display-name Acme
sudo docker exec -it qod-manager qod database create --tenant acme --name lake   # -> database acme_lake
sudo docker exec -it qod-manager qod pool create --tenant acme --db acme_lake --pool bi --size 1 --dual 1
```

`--display-name` is required on `tenant create` in 0.14.2. Where the database's data lands:

| Storage | Data path |
|---|---|
| `ducklake_storage = "local"` | `/srv/qod-data/ducklake/acme_lake` (no path to name) |
| `ducklake_storage = "s3"`, and the fleet | `gs://<bucket>/acme_lake/`, at the bucket root next to the `qod/` prefix of `QOD_DUCKLAKE_DATA_PATH`, not under it (checked on GCS with QoD 0.14.2). |

Then query from your workstation over FlightSQL. `qod login` needs the REST port, and it stores the FlightSQL host it will use for `qod sql`. When the manager does not advertise one, that host is the one in `--url`.

- With `rest_ui_public = true` (single node: the VM's IP; fleet: the load balancer address):

  ```bash
  qod login --url http://<address>:20900
  qod sql --tenant acme --pool bi --superuser "SELECT 42"
  ```

- Without it, tunnel both ports, so `qod sql` reaches FlightSQL on `localhost` as well:

  ```bash
  # single node, public
  ssh -f -N -L 20900:localhost:20900 -L 31338:localhost:31338 ubuntu@"$IP"
  # fleet: $(terraform output -raw ssh_manager0) -- -N -L 20900:localhost:20900 -L 31338:localhost:31338 &
  qod login --url http://localhost:20900
  qod sql --tenant acme --pool bi --superuser "SELECT 42"
  ```

`qod sql` needs the SQL password: it prompts, or reads `QOD_PASSWORD`. The self-signed certificate is not verified by default.

Other clients (JDBC, ADBC, DBeaver, BI tools) connect to `flightsql_endpoint` with the `tenant` and `pool` headers: see [Clients](../connecting/clients.md) and [Authenticating](../connecting/authenticating.md). For automation, create a personal access token (`qod auth pat create`) rather than reusing the admin password. To add tenants and pools, see [Tenants and databases](./tenants-databases.md) and [Pools and cohorts](./pools-cohorts.md).

### Operate

**Logs.** QoD logs go to the journal through Docker's journald driver. QoD itself:

```bash
sudo journalctl CONTAINER_NAME=qod-manager -f
```

The systemd unit (preflight, database wait, image pull):

```bash
sudo journalctl -u quack-on-demand
```

On a single node with `postgres_mode = "local"`, the local PostgreSQL:

```bash
sudo journalctl CONTAINER_NAME=qod-postgres
```

On a fleet VM, the worker and the heartbeat proxy:

```bash
sudo journalctl CONTAINER_NAME=qod-worker
```

```bash
sudo journalctl CONTAINER_NAME=qod-haproxy
```

```bash
sudo journalctl -u qod-worker
```

**Health.** The container image has no curl; use the host's: `curl -s http://127.0.0.1:20900/health` and `curl -s http://127.0.0.1:20900/ready`.

**Upgrade in place** (no rebuild). The units read `QOD_IMAGE` and `QOD_VERSION` from the env file and pull a missing tag once.

- Single node: set `QOD_VERSION=<new>` in `/etc/quack-on-demand.env`, then `sudo systemctl restart quack-on-demand`.
- Fleet, one VM at a time, managers one at a time: set `QOD_VERSION=<new>` in `/etc/qod/worker.env` on every VM and in `/etc/quack-on-demand.env` on manager VMs. Then run `sudo systemctl restart quack-on-demand qod-worker` on a manager VM, and `sudo systemctl restart qod-worker` on a worker-only VM (it has no `quack-on-demand` unit).

Set the same `qod_version` in `terraform.tfvars`. A later rebuild runs whatever tag Terraform renders into cloud-init, and changing `qod_version` there replaces the VM (every VM on a fleet). Read [Upgrading](../upgrading/to-0-11.md) for the release notes.

**Rebuild and replacement.** Google Cloud applies a metadata change to a running VM in place, and cloud-init would not run again. The stacks therefore tie each VM to a hash of its rendered cloud-init script: **any change that alters the script replaces the VM** (for example `qod_version`, `admin_password`, `tls_mode` or the maintenance settings). Run `terraform plan` and read it before every apply.

```bash
# single node
terraform apply -replace=module.instance.google_compute_instance.qod
# fleet, one VM
terraform apply -replace='module.fleet_vm.google_compute_instance.vm[<i>]'
```

On a single node the data disk (local modes) is reattached as is: cloud-init formats it only when it has no filesystem. The static external IP survives, but the VM gets a new SSH host key: run `ssh-keygen -R <ip>` before the next SSH. On a fleet, a replaced VM keeps its fixed internal IP and rejoins on boot.

**Scale the fleet.** Raise `worker_count` and apply: the new VMs join on boot. Lowering it destroys the highest-numbered VMs, and Terraform does not drain them first. Their nodes go away with them, and QoD reassigns their slots after `reassignAfterSec` (600 s by default). To avoid failed statements, drain those servers before the apply and remove them after:

```bash
# example: worker_count 5 -> 4 removes qod-w4
sudo docker exec -it qod-manager qod fleet drain qod-w4
terraform apply
sudo docker exec -it qod-manager qod fleet remove qod-w4
```

Changing `manager_count` re-renders every VM's HAProxy backend list, so **every VM is replaced**. Plan it as a maintenance window.

**Backups.** With Cloud SQL, automated backups are on (`backup_configuration.enabled = true`). The bucket has no versioning set by the stack. In either local mode, nothing backs up the persistent data disk: snapshot it yourself, for example:

```bash
gcloud compute disks snapshot qod-data --zone europe-west1-b
```

### Tear down

1. **Deletion protection.** Cloud SQL has deletion protection on by default (`db_deletion_protection = true`), so `terraform destroy` refuses it. Set `db_deletion_protection = false`, run `terraform apply`, then destroy.
2. **Non-empty bucket.** The bucket is not `force_destroy`. Empty it first, or the destroy stops on it:

   ```bash
   gcloud storage rm -r gs://$(terraform output -raw ducklake_bucket)/**
   ```

3. **Destroy:**

   ```bash
   terraform destroy
   ```

The persistent data disk (local modes) is destroyed with no snapshot: take one first if you need the data. The project services stay enabled. Cloud SQL instance names stay reserved for a week after deletion; the stack adds a random suffix, so a new apply with the same `name_prefix` still works.

### Deploy on Kubernetes (GKE)

The stack is [`terraform/gcp/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/gcp/kubernetes); its [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/gcp/kubernetes/README.md) lists every variable and output.

#### GKE prerequisites

- Terraform 1.12 or later and kubectl.
- A Google Cloud project with billing. The stack enables the APIs it needs (Compute, Kubernetes Engine, Cloud SQL Admin, Service Networking, Storage, IAM, Monitoring, Logging) and leaves them on at destroy. The project needs no default VPC.
- Rights to create all of it, including project IAM bindings: Owner, or Editor plus Project IAM Admin.
- Quota in the zone: 4 C3 vCPUs and 375 GB of local SSD per query node (`C3_CPUS`, `LOCAL_SSD_TOTAL_GB`), and 8 E2 vCPUs for the system pool.
- `gcloud` with `gke-gcloud-auth-plugin` (`gcloud components install gke-gcloud-auth-plugin`), logged in twice: `gcloud auth login` for gcloud and `gcloud auth application-default login` for Terraform.
- Run Terraform from an address in `operator_cidr` (or `api_authorized_cidrs`): Terraform installs QoD through the cluster's API.

#### Configure and apply

1. Go to the stack and write the tfvars:

   ```bash
   cd qod-deployment/terraform/gcp/kubernetes
   cp terraform.tfvars.example terraform.tfvars
   ```

   ```hcl
   project = "my-project"

   # With api_authorized_cidrs, the only range that reaches the Kubernetes API.
   # Terraform calls the API too, so run it from here.
   operator_cidr = "203.0.113.4/32"

   # Who may reach Flight SQL (31338) and DuckDB quack: (9494). Empty = nobody.
   flightsql_allowed_cidrs = ["198.51.100.0/24"]

   # region              = "europe-west1"
   # zone                = ""                    # "<region>-b"
   # query_machine_type  = "c3-standard-4-lssd"  # c4-highmem-8-lssd, c3d-highmem-8-lssd
   # object_storage_tier = "standard"            # "high_performance": Anywhere Cache, read below first
   # telemetry_destination = "google_cloud"      # "in_cluster", "otlp", "remote_write" or "none"
   ```

   | Variable | Default | What it does |
   |---|---|---|
   | `project` | required | Google Cloud project id. |
   | `operator_cidr` | required | With `api_authorized_cidrs`, the only range that reaches the Kubernetes API; also the admin UI's with `rest_ui_public`. |
   | `flightsql_allowed_cidrs` | `[]` | Who reaches 31338 and 9494. Empty: nobody outside the cluster. |
   | `api_authorized_cidrs` | `[]` | More ranges allowed on the Kubernetes API, for example a CI runner's. |
   | `region` / `zone` | `europe-west1` / `<region>-b` | The zone holds the cluster and its node pools, and the Anywhere Cache. It must offer `query_machine_type`. |
   | `name_prefix` | `qod-gke` | Prefix of every resource name. |
   | `release_channel` | `REGULAR` | GKE release channel. |
   | `system_machine_type` / `system_node_count` | `e2-standard-4` / `2` | The managers, the collector and GKE's own pods. |
   | `query_machine_type` / `query_node_count` | `c3-standard-4-lssd` / `1` | 4 vCPU, 16 GB, one 375 GiB local SSD: enough for one query pod with the default 8 GiB. For real workloads: `c4-highmem-8-lssd`, `c3d-highmem-8-lssd`, or `n2-highmem-16` with `query_local_ssd_count = 2`. |
   | `query_local_ssd_count` | `1` | The count the `-lssd` type carries. |
   | `db_tier` / `db_max_connections` | `db-custom-2-7680` / `400` | Cloud SQL tier; query pods hold their own catalog connections. |
   | `object_storage_tier` | `standard` | `high_performance`: an Anywhere Cache in front of the bucket. |
   | `deletion_protection` | `true` | Refuses to destroy the cluster and Cloud SQL. |
   | `qod_version` | `0.16.1` | QoD chart and images. |
   | `manager_replicas` | `2` | Managers in HA mode. |
   | `admin_password` | empty | At least 12 characters. Empty: generated; read it with `admin_password_command`. |
   | `query_default_cpu` / `query_default_memory` | `2` / `8Gi` | Requests of a query pod that declares none. |
   | `rest_ui_public` | `false` | Exposes 20900 to `operator_cidr`. False: `kubectl port-forward`. |
   | `telemetry_destination` | `google_cloud` | `in_cluster`, `otlp`, `remote_write` or `none`. |

2. Create the stack:

   ```bash
   terraform init
   terraform apply
   ```

   Plan for about 20 minutes; Cloud SQL is the slowest part. The validation run took about 10: cluster 3m45s, node pools 1m45s, Cloud SQL 4m47s in parallel, QoD release 51s. The cluster needs GKE 1.36.4-gke.1469000 or later, which the `REGULAR` channel served on 2026-12-02; on an older version the create fails, so use the `RAPID` channel or wait.

#### First use on GKE

`kubeconfig_command` writes `./kubeconfig` in the stack directory, never `~/.kube/config`. Then read the admin password from its Secret:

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

**Pin pools to the query nodes.** Query pods run on the system pool until their pool's cohort carries a placement. The `query_pool_placement` output is the placement of the query pool:

```bash
terraform output -raw query_pool_placement      # the placement block
kubectl -n qod exec "$POD" -- qod manifest export > manifest.yaml
# under the pool, add:
#   cohorts:
#     - placement: <the block above>
#       distribution: { writeonly: 0, readonly: 0, dual: 1 }
kubectl -n qod exec -i "$POD" -- qod manifest import - < manifest.yaml
```

Query pods declare no `ephemeral-storage` request, so the scheduler does not count the local SSD: size `query_default_memory` and the pool so the spill fits.

#### Warm queries on GCS

QoD 0.16.1 opens every query node with DuckDB's external file cache off, so a query pod reads the Parquet files from the bucket again on every query. On GCS a second reason adds to it: GCS answers authenticated reads with `Cache-Control: private, max-age=0`, which DuckDB 2.0 treats as not reusable unless the cache setting is set explicitly. To keep what a node has read in its memory, set it in the pool's initSql, from the manager pod you logged in to:

```bash
kubectl -n qod exec "$POD" -- qod pool set-init-sql --tenant acme --db acme_lake --pool bi \
  --init-sql 'SET enable_external_file_cache = true;'
```

- Only a superuser can set it: QoD refuses it in a tenant admin's initSql.
- It takes effect on the pool's next node spawn.
- The cache is node-wide and keyed by file path. QoD turns it off because one session could then be served bytes that another session's keys fetched. Turn it on for pools whose users read the bucket through QoD's own key, not for pools where users bring their own storage credentials.

Measured on three reads of a 3-million-row table: with the setting, on a `c3-standard-4-lssd` query node, 1165, 808 and 839 ms and 50 cache entries; without it, on an `e2-standard-4` system node, 1498, 1187 and 1089 ms and no entry. The machines differ, so take the gap as a rough indication.

#### `high_performance`: Anywhere Cache

`object_storage_tier = "high_performance"` adds an Anywhere Cache (Google now calls it Rapid Cache) on the bucket, in the query pool's zone. Reads from that zone are served from SSD capacity next to the nodes; writes still go to the bucket. Google documents the cache as transparent to applications without naming the XML API or HMAC keys; measured live, QoD's XML API reads signed with the HMAC key are served by the cache (see [Status](#status)). Before choosing it:

- **Creation needs capacity, and can take up to 48 hours.** Google creates the cache when it has capacity in the zone. `terraform apply` waits `anywhere_cache_create_timeout` (default 240 minutes); live, the cache was created in 6 to 15 minutes. If the apply times out, Google keeps creating the cache but Terraform does not record it: import it once it runs, then apply again.

  ```bash
  gcloud storage buckets anywhere-caches describe "$(terraform output -raw ducklake_bucket)/$(terraform output -raw zone)"
  terraform import 'google_storage_anywhere_cache.query[0]' "b/$(terraform output -raw ducklake_bucket)/anywhereCaches/$(terraform output -raw zone)"
  ```

  The Terraform providers reach the cluster with a one-hour access token: an apply that waits long for the cache may need a second `terraform apply` for the Kubernetes resources.

- **Destroy waits about 75 minutes.** The bucket cannot be deleted while it has a cache, and a deleted cache lingers, disabled, for Google's 1-hour grace period, which ran longer when measured (up to about 66 minutes). `terraform destroy` therefore waits 75 minutes (4500 s) between the cache and the bucket. If the bucket delete still fails with "Error trying to delete bucket ... without `force_destroy` set to true" on an empty bucket, the cache is still there: check with `gcloud storage buckets anywhere-caches list gs://<bucket>`, and run `terraform destroy` again once it lists nothing.
- **Cost.** Cache storage, ingest and operations, on top of the bucket. Within one region Google's stated gain is bandwidth and latency, not egress; no speed-up was measured on QoD at the tested size (see [Status](#status)). Check the [Cloud Storage pricing](https://cloud.google.com/storage/pricing) page.
- **Warm reads.** The cache sits between the nodes and the bucket. A query node still reads the files again on every query while its external file cache is off: see [Warm queries on GCS](#warm-queries-on-gcs).
- Rapid Bucket (zonal buckets) is not offered: it refuses HMAC keys and XML multipart uploads, which DuckDB needs.

#### Telemetry: Cloud Monitoring and Cloud Logging

With `telemetry_destination = "google_cloud"` (the default):

- **Metrics** go to Cloud Monitoring (Managed Service for Prometheus). Query them in Metrics Explorer with PromQL, starting from `terraform output -raw metrics_query`. Managed Service for Prometheus refuses a selector without an exact metric name (`{job="quack-on-demand"}` alone fails): replace `process_uptime_seconds` in that query by the series you want, for example `pool_nodes`, `node_in_flight` or `flightsql_sessions_active`.
- **Logs** go to Cloud Logging, log `qod`. Read them with `eval "$(terraform output -raw logs_command)"`, or in Logs Explorer with `logName="projects/<project>/logs/qod" AND resource.labels.namespace_name="qod"`. GKE's own events for the namespace are in `logs/events`.
- The collector's Kubernetes service account holds `roles/monitoring.metricWriter` and `roles/logging.logWriter` through direct principal IAM (`terraform output collector_principal`). If your organization's policy refuses `principal://` members, bind those roles to a Google service account instead, allow the collector to impersonate it (`roles/iam.workloadIdentityUser`), and pass `telemetry_service_account_annotations = { "iam.gke.io/gcp-service-account" = "<gsa email>" }` to the module.
- That principal names the project's workload identity pool, the namespace and the Kubernetes service account, not the cluster. Two stacks in one project with the same `namespace` share it, and destroying one removes the other's telemetry roles: give each stack in a project its own `namespace`.

With `in_cluster`, Prometheus, Loki and Grafana run in the cluster on `standard-rwo` volumes: `$(terraform output -raw grafana_command)`, then `http://127.0.0.1:3000`, user `admin`, password from `grafana_password_command`. For the QoD metrics themselves, see [Observability](./observability.md).

#### Tear down the GKE stack

```bash
terraform apply -var deletion_protection=false         # the cluster and Cloud SQL
eval "$(terraform output -raw empty_bucket_command)"   # deletes every DuckLake file
terraform destroy -var deletion_protection=false
```

The QoD release and its load balancers go first, then the node pools, the cluster, Cloud SQL, the bucket and the network. With `high_performance` the destroy waits 75 minutes between the cache and the bucket. Cloud SQL keeps the instance name reserved for a week; the random suffix lets you apply again at once.

### Status

**Single node.** `terraform validate` and `terraform test` (10 runs against mock providers, covering the setup options and the input guards) pass.

One real apply ran on 2026-11-25 with QoD 0.14.2, in `europe-west1`, on `e2-standard-4`, with `ducklake_storage = "local"`, `postgres_mode = "managed"`, `network_mode = "public"` and `rest_ui_public = true`:

- The apply created 22 resources. Cloud-init completed.
- QoD was healthy about 15 seconds after the container started.
- The data disk was mounted at `/srv/qod-data` (ext4).
- The [First use](#first-use) sequence worked from a laptop over FlightSQL. A 1000-row table was written as Parquet under `/srv/qod-data/ducklake/`.
- The metadata server was blocked for non-root users.
- Port 9494 is not opened on the single node.
- The VM was then replaced with `terraform apply -replace=module.instance.google_compute_instance.qod` (1 added, 1 destroyed). Data survival is verified: the new VM came up with the same static IP, cloud-init completed and `/health` answered 200. The same Parquet file was still under `/srv/qod-data/ducklake/smoke_lake/main/smoke/`. The same query over FlightSQL from the laptop returned the same result (1000 rows, sum 999000). The SSH host key changes on a rebuild: clear the old one with `ssh-keygen -R <ip>`.

Not yet run on a real project: `ducklake_storage = "s3"` (including DuckDB's object deletes against GCS's S3-compatible XML API, which maintenance cleanup relies on), `postgres_mode = "local"`, `network_mode = "private"` and IAP access, `tls_mode = "provided"`, and local SSD discovery.

**Fleet.** `terraform validate` and `terraform test` (11 runs against mock providers, covering the topology rules, both network modes, the REST listener and the input guards) pass. No real `terraform apply` has been run. Unverified until one: fleet HA end to end on Google Cloud (heartbeats through the local proxy, node verdict calls between VMs, leader failover behind the passthrough load balancer), the load balancer health check against `/health` on every replica, DuckDB's object deletes against GCS, and local SSD discovery.

Treat the single node as validated for the one setup above, and the fleet as ready for a first real apply, not as a validated production deployment.

**GKE.** `terraform validate` and `terraform test` (mocked providers) pass. The stack's live test, `tests/smoke.sh`, creates the whole stack in a project, runs its checks, destroys it and lists what is left. It passed on 2026-12-02 in europe-west1-b with `object_storage_tier = "standard"` (GKE 1.36.4-gke.2377000, `REGULAR` channel, Dataplane V2), in about 25 minutes from apply to the end of teardown:

| Item | Result |
|---|---|
| Apply | about 10 minutes: cluster 3m45s, node pools 1m45s, Cloud SQL 4m47s (in parallel), QoD release 51s |
| Managers' Kubernetes API egress | the control plane's private endpoint and the ClusterIP, each as a /32, on 443 |
| Query nodes | `c3-standard-4-lssd`, ephemeral storage on local SSD (about 281 GiB allocatable) |
| Flight SQL and DuckDB over Quack with TLS, through the load balancer | passed |
| Cloud Monitoring, Cloud Logging | QoD series and logs at the first poll; the collector's direct principal IAM was enough |
| Pool placement | a pool created with the `query_pool_placement` cohort ran on the query node and read from GCS |
| DuckLake maintenance deletes on GCS | `ducklake_cleanup_old_files` deleted 3 of 3 files through the S3 batch delete of the XML API |
| Warm reads | see [Warm queries on GCS](#warm-queries-on-gcs) |
| Failover, allow-list, teardown | queries served with one manager left; a range without the client refused TLS at once; nothing left after destroy |

`high_performance` was applied three times. On 2026-12-03 the third run passed every check, DuckLake maintenance, failover, Pod Security and the allow-list included, in about 91 minutes from apply to the end of teardown. The smoke test's own cache check found the cache `RUNNING`, then 34 `ReadObject` hits and 63 misses in Cloud Monitoring. In the two earlier runs the Anywhere Cache was created in 15 and 6 minutes, and the cluster checks passed as in the standard run up to the warm reads. In the second, the cache served QoD's reads in europe-west1-b: Cloud Storage's `anywhere_cache/request_count` metric for the bucket counted 150 `ReadObject` hits and 25 misses, all XML API requests signed with the HMAC key, before the run stopped on a check of the smoke test itself (fixed for the third run). The destroys measured the grace period behind the 75-minute wait, and the third run's teardown deleted the bucket at the first attempt. No speed-up was measured at this size: about 50 small files, where per-request latency dominates; showing one needs a larger dataset. In the third run, pool `bi` (DuckDB's cache off, so every read goes through the Anywhere Cache) read the same table in 1499, 1208 and 1068 ms, against 1498, 1187 and 1089 ms in the standard run without the cache.
