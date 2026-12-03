---
id: deploy-cloud-azure
title: "Azure: single node, fleet and AKS with Terraform"
sidebar_label: Azure
description: "Deploy quack-on-demand on Microsoft Azure with Terraform: one VM with Flexible Server and Blob Storage, a fleet of VMs with active-active managers behind a Standard load balancer, or an AKS cluster with the QoD Helm chart, Workload Identity and Azure Monitor."
keywords: ["azure", "terraform", "duckdb azure", "azure blob storage", "postgresql flexible server", "azure load balancer", "fleet", "single node", "duckdb deployment", "aks", "kubernetes", "helm", "workload identity", "azure monitor", "application insights"]
---

Audience: platform engineer who deploys on Microsoft Azure and wants QoD running from one `terraform apply`.
Scenario: one Azure VM (the single node); several VMs that each run a quack node, with two or more of them also running a manager behind an Azure Standard load balancer (the fleet); or an AKS cluster where two managers start one pod per quack node (Kubernetes).

The single node and the fleet run the pinned `starlakeai/quack-on-demand` Docker image under systemd, on the host network of Ubuntu 24.04 VMs, with no Kubernetes. One `terraform apply` creates the network, the catalog database, the object storage and the VMs, and cloud-init starts QoD on first boot. The AKS stack creates the cluster and the same kind of catalog and storage, then installs the published QoD Helm chart; see [Kubernetes deployment](./deploy-kubernetes.md) for the runtime.

The Terraform lives in the [`starlake-ai/qod-deployment`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/azure) repository, folder `terraform/azure/`:

| Folder | What it is |
|---|---|
| [`single-node/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/azure/single-node) | The single node stack (run Terraform here) |
| [`fleet/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/azure/fleet) | The fleet stack (run Terraform here) |
| [`kubernetes/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/azure/kubernetes) | The AKS stack (run Terraform here). It installs QoD with the shared module [`terraform/modules/qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes) |
| `modules/` | `network`, `postgres`, `storage`, `instance` (shared), `fleet-vm` and `fleet-lb` (fleet only) |

For what the fleet runtime does inside QoD (joining, approval, scheduling), see [Fleet deployment](./deploy-fleet.md). For the same layout without Terraform, see [Single-server production deployment](./deploy-single-server.md).

## Architecture

### Single node

The default setup is `ducklake_storage = "s3"`, `postgres_mode = "managed"`, `network_mode = "public"`:

```diagram
title: QoD on a single Azure VM, with a Flexible Server and a storage account
zones:
  RG: {label: Resource group PREFIX-rg, detail: VNet 10.42.0.0/16}
nodes:
  C: {label: Clients, kind: client, detail: flightsql_allowed_cidrs}
  O: {label: Operator, kind: person, detail: operator_cidr}
  NSG: {label: NSG on the VM subnet, kind: gateway, in: RG, detail: 10.42.1.0/24}
  VM: {label: VM PREFIX-manager, kind: server, accent: true, in: RG, detail: [Standard_D4s_v5, static public IP, "quack-on-demand.service", container qod-manager, "REST and UI 20900: SSH tunnel only"]}
  PG: {label: Azure Database for PostgreSQL, kind: database, in: RG, detail: ["Flexible Server, private access", delegated subnet 10.42.2.0/24, private DNS]}
  SA: {label: Storage account, kind: bucket, in: RG, detail: [this deployment only, Blob container ducklake]}
edges:
  - "C -> NSG: 31338 FlightSQL, TLS"
  - "O -> NSG: 22 SSH"
  - NSG -> VM
  - "VM -> PG: 5432 control plane and catalogs"
  - "VM -> SA: az://ducklake/..."
```

With the default setup the VM holds no durable state: the catalog is in Flexible Server and the data is in the Blob container. Local NVMe or the temp disk on the VM is DuckDB spill only.

Three variables shape the stack:

| Variable | Value | What it changes on Azure |
|---|---|---|
| `ducklake_storage` | `s3` (default) | DuckLake data in Azure Blob Storage: a storage account dedicated to this deployment, container `ducklake`, default data path `az://ducklake/qod`. QoD authenticates with the account connection string (`QOD_AZURE_CONNECTION_STRING`). The value keeps the name `s3` shared with the other clouds; Azure is reached through `az://`, not the S3 API. |
| | `local` | No storage account. A persistent managed disk (`data_volume_size_gb`, default 100 GB, type `data_volume_type`, default `Premium_LRS`) is attached at LUN 0, formatted ext4 only when empty, and mounted at `/srv/qod-data`. Data lands under `/srv/qod-data/ducklake/`. |
| `postgres_mode` | `managed` (default) | Azure Database for PostgreSQL Flexible Server in a subnet delegated to `Microsoft.DBforPostgreSQL/flexibleServers`, no public endpoint, resolved through the private DNS zone `<prefix>.private.postgres.database.azure.com`. |
| | `local` | No Flexible Server and no delegated subnet. A `postgres:16.16` container (unit `qod-postgres`) listens on 127.0.0.1:5432 only, with its data on the same persistent disk under `/srv/qod-data/postgres`. |
| `network_mode` | `public` (default) | The VM gets a static Standard public IP, which is also its only egress. |
| | `private` | No public IP. Egress goes through a NAT gateway with its own static public IP. You reach the VM from the VNet, a VPN or a bastion, and `operator_cidr` and `flightsql_allowed_cidrs` must be ranges that reach the VNet. |

Either local mode creates the data disk. It is a resource of its own, so it survives a VM replacement and is reattached as is. `terraform destroy` deletes it.

What `single-node/` creates (defaults in parentheses):

| Resource | Details |
|---|---|
| Resource group | `<prefix>-rg` (`name_prefix = "qod"`), in `location` (`westeurope`). It holds every resource of the stack. |
| VNet and subnets | `<prefix>-vnet` (`vnet_cidr = "10.42.0.0/16"`). VM subnet: the /24 number 1 (`10.42.1.0/24`), Azure default outbound access off. PostgreSQL subnet: the /24 number 2 (`10.42.2.0/24`), managed mode only. |
| NSG | `<prefix>-vm-nsg`, associated with the VM subnet. See [Network and security](#network-and-security). |
| VM | `<prefix>-manager`, `vm_size = "Standard_D4s_v5"` (4 vCPU, 16 GB, no temp or NVMe disk, so spill falls back to the OS disk), Ubuntu 24.04 LTS, OS disk 30 GB `Premium_LRS`, login user `ubuntu`, SSH key only. |
| Flexible Server | `<prefix>-pg-<random>`, PostgreSQL `db_version = "16"`, `db_sku = "B_Standard_B1ms"` (about 50 connections), `db_storage_mb = 32768`, administrator `qodadmin`, database `qod`. |
| Storage account | Name built from the prefix and a random suffix, StorageV2, Standard, LRS, TLS 1.2 minimum, HTTPS only, no public blobs. Container `ducklake`, private. |
| Data disk | `<prefix>-data`, local modes only. |
| NAT gateway | `<prefix>-nat` with public IP `<prefix>-nat-ip`, private mode only. |

QoD connects to Flexible Server as the administrator `qodadmin`, a member of `azure_pg_admin` with CREATEDB (QoD creates one database per tenant database) but not SUPERUSER. The `postgres` maintenance database exists on every Flexible Server, so no extra step is needed.

`B_Standard_B1ms` is enough for evaluation. Move to `B_Standard_B2s` or a General Purpose SKU when several pools or nodes run. For analytics, pick a VM size with local NVMe (`Standard_L*s_v3`) or a temp disk (`Standard_D*ds_v5`): cloud-init uses local NVMe first (RAID 0 when there are several, at `/mnt/nvme`), then the temp disk at `/mnt`, then the OS disk.

### Fleet

```diagram
title: QoD fleet on Azure, three VMs behind a Standard load balancer
zones:
  SUB: {label: VM subnet, detail: "10.42.1.0/24, no public IPs, NSG"}
nodes:
  C: {label: Clients, kind: client, detail: flightsql_allowed_cidrs}
  O: {label: Operator, kind: person, detail: operator_cidr}
  LB: {label: Azure Standard load balancer, kind: balancer, detail: [PREFIX-lb, "public IP, or private frontend .6", "31338, 9494, 20900 if rest_ui_public: every manager", "22 NAT rule: manager 0 only", "probe: HTTP GET /health on 20900"]}
  VM0: {label: vm0, kind: server, accent: true, in: SUB, detail: [10.42.1.10, "qod-manager, qod-worker", qod-haproxy]}
  VM1: {label: vm1, kind: server, accent: true, in: SUB, detail: [10.42.1.11, "qod-manager, qod-worker", qod-haproxy]}
  VM2: {label: vm2, kind: server, accent: true, in: SUB, detail: [10.42.1.12, qod-worker, qod-haproxy]}
  PG: {label: Flexible Server, kind: database, detail: ["delegated subnet, private DNS"]}
  SA: {label: Blob Storage, kind: bucket, detail: az://ducklake/qod}
  NAT: {label: NAT gateway, kind: gateway}
edges:
  - C -> LB
  - "O -> LB: 22 SSH"
  - LB -> VM0
  - LB -> VM1
  - "VM2 -.-> VM0: 20900 heartbeats via local HAProxy"
  - VM2 -.-> VM1
  - VM0 -> PG
  - VM1 -> PG
  - VM0 -> SA
  - VM1 -> SA
  - "SUB -> NAT: egress"
```

The fleet stack creates `worker_count` VMs. Every VM runs a QoD fleet worker (one quack node) and a local HAProxy. The first `manager_count` VMs also run a QoD manager. The managers are active-active, with a leader elected through PostgreSQL (`QOD_HA_ENABLED=true`, `QOD_RUNTIME_TYPE=fleet`). The fleet always uses Flexible Server and Blob Storage: it has no `ducklake_storage` or `postgres_mode` variable.

| Variable | Default | Meaning |
|---|---|---|
| `worker_count` | `3` | VMs, each with a worker (2 to 200) |
| `manager_count` | `2` | Managers on VMs `0 .. manager_count-1`: at least 2, at most `worker_count` |
| `network_mode` | `public` | `public`: the load balancer has a static public IP. `private`: a private frontend at host `.6` of the VM subnet. The VMs never have public IPs in either mode. |
| `vm_size` | `Standard_D4s_v5` | Size of every VM |
| `db_sku` | `B_Standard_B2s` | Flexible Server SKU (2 vCores, 4 GB, about 429 connections) |
| `rest_ui_public` | `false` | Also balance 20900 on the load balancer, open to `operator_cidr` |
| `duckdb_memory_fraction` | `0.5` | Share of each VM's RAM for its quack node (0.6 on the single node) |
| `qod_version` | `0.14.2` | QoD image tag, exact versions only |
| `haproxy_image` | `haproxy:3.0.31` | Heartbeat proxy image, exact versions only |
| `name_prefix` | `qodfleet` | Resource group `<prefix>-rg`, VMs `<prefix>-vm<i>` |

How the pieces fit:

- **Load balancer.** Standard SKU, layer 4. The rules `flightsql` (31338) and `duckdb` (9494), plus `rest` (20900) when `rest_ui_public`, send traffic to the backend pool `managers`. Each rule has a 30-minute idle timeout (FlightSQL sessions are long-lived gRPC streams), TCP reset on, and outbound SNAT off. The probe `manager-health` sends `GET /health` to port 20900 every 5 seconds and takes a manager out after 2 failures.
- **Heartbeats.** `qod fleet join` talks to one manager URL. Each VM's worker uses `http://127.0.0.1:20990`, where HAProxy (TCP mode, round robin) forwards to every manager's 20900 and checks `/health` every 2 seconds. The worker survives the loss of a manager.
- **Credentials on workers.** `/etc/qod/worker.env` holds only the join token, the image tag, the worker's name (`<prefix>-w<i>`), its advertised address and node port 21900. It has no PostgreSQL or storage credential: the manager sends the catalog and Blob Storage settings in each node assignment.
- **Verdict callbacks.** Each manager sets `QOD_INTERNAL_URL=http://<its VM ip>:20901`. Nodes call that address back for their statements' verdicts, never the load balancer.
- **Join approval.** `QOD_FLEET_AUTO_APPROVE` is the VM subnet CIDR: servers from the fleet's own subnet are approved on join, nothing else.
- **Deterministic addresses.** VM `i` gets the static address host `10 + i` of the VM subnet (`10.42.1.10`, `10.42.1.11`, ...). Terraform renders these addresses into every VM's cloud-init, which is why `worker_count` is capped at 200.

### Network and security

The NSG on the VM subnet is the packet filter. Azure's default rules still allow VNet-internal traffic (`AllowVnetInBound`) and load balancer probes (`AllowAzureLoadBalancerInBound`), and deny everything else inbound. The stack adds only the rules below for traffic from outside the VNet.

| Port | What | Single node | Fleet |
|---|---|---|---|
| 31338 | FlightSQL edge (TLS) | NSG: one rule per entry of `flightsql_allowed_cidrs`. Empty by default, so closed. | Load balancer rule to every manager; NSG: `flightsql_allowed_cidrs`. |
| 9494 | DuckDB `quack:` front door | No NSG rule: reachable from inside the VNet only. | Load balancer rule to every manager; NSG: `flightsql_allowed_cidrs`. |
| 20900 | REST API and admin UI | Closed. Opened to `operator_cidr` when `rest_ui_public = true`. Otherwise use an SSH tunnel. | Not on the load balancer unless `rest_ui_public = true` (then open to `operator_cidr`). Inside the VNet: HAProxy and the load balancer probe. |
| 22 | SSH | NSG: `operator_cidr`, straight to the VM. | Load balancer NAT rule `ssh-manager0`: port 22 to manager 0 only; NSG: `operator_cidr`. Other VMs: `ssh -J` through manager 0. |
| 20901 | HA and verdict listener (`QOD_INTERNAL_URL`) | Not used from outside. | VNet only: nodes call their manager back. |
| 21900 | Fleet node port | Not used. | VNet only: managers reach each worker's node. |
| 20990 | Local HAProxy | Not used. | 127.0.0.1 only. |
| 5432 | PostgreSQL | Flexible Server: private access in the delegated subnet, no public endpoint. Local mode: 127.0.0.1 only. | Flexible Server, private access. |

Source filtering happens in the NSG on both shapes. The fleet's Standard load balancer passes the client's source IP through to the VMs, so the same NSG rules filter clients that come through it. Traffic from inside the VNet is allowed by `AllowVnetInBound` whatever the allow-lists say: in `network_mode = "private"` the allow-lists matter only for sources the VNet sees as external.

Other protections the stacks apply:

- **Secrets stay off Terraform outputs.** The admin password, the storage connection string, the PostgreSQL password and the fleet join token are in root-only files (mode 600): `/etc/quack-on-demand.env` on the single node and on each manager, `/etc/qod/worker.env` on each fleet VM, `/etc/qod-postgres.env` in local PostgreSQL mode. They are also in the Terraform state: keep the state private.
- **Instance metadata lockdown.** Azure's instance metadata service at 169.254.169.254 answers any local process. It does not serve custom data, but it serves instance details and, if a managed identity is ever attached, access tokens. An nftables rule drops traffic to 169.254.169.254 from every non-root uid. QoD containers run as uid 1000 on the host network, so the rule covers them; the Azure agent and cloud-init run as root.
- **Docker cannot bypass the filter.** The Docker daemon runs with `"bridge": "none"` and `"iptables": false`, so every container uses the host network and Docker writes no NAT rules.
- **Default credentials refused.** A preflight step fails the unit when the admin password is missing, shorter than 12 characters or default-like. Terraform already refuses such an `admin_password` at plan time.
- **TLS.** `tls_mode = "self-signed"` (default) lets QoD generate a certificate at boot; clients skip verification. On the fleet each manager generates its own. `tls_mode = "provided"` installs `tls_cert_pem` and `tls_key_pem` (on every manager for the fleet; the certificate must name the load balancer address). See [TLS](./tls.md).

For QoD's own hardening (node enforcement, local files, init SQL), see [Hardening](./hardening.md).

Both stacks sign Blob Storage with the account's connection string (`QOD_AZURE_CONNECTION_STRING`). QoD can also sign with the VM's managed identity (`QOD_AZURE_CREDENTIAL_CHAIN=managed_identity`, `QOD_AZURE_ACCOUNT_NAME`, no connection string), but these stacks drop IMDS traffic from the uid QoD runs as, so that needs the nftables rule changed and a role for the identity: see [Fleet deployment](./deploy-fleet.md#object-store-keys-come-from-the-manager). On AKS, see [Azure Blob with Workload Identity](./deploy-kubernetes.md#azure-blob-with-workload-identity).

### Kubernetes (AKS)

The stack [`terraform/azure/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/azure/kubernetes) creates an AKS cluster, an Azure Database for PostgreSQL Flexible Server, a Blob Storage account and the identities, then installs QoD with the shared module [`qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes). Metrics go to an Azure Monitor workspace (managed Prometheus) and logs to Application Insights. Nothing holds a key: QoD and the collector sign in with Workload Identity. The stack's [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/azure/kubernetes/README.md) is the full reference, with the [full architecture diagram](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/azure/kubernetes/architecture.svg).

```diagram
title: QoD on AKS, with Flexible Server for the catalogs, Blob Storage for the DuckLake files and Azure Monitor for telemetry
zones:
  rg: {label: Resource group, detail: <prefix>-rg}
  vnet: {label: VNet, detail: 10.42.0.0/16, in: rg}
  aks: {label: AKS cluster, detail: "CNI Overlay, Cilium", in: vnet}
  sys: {label: System pool, detail: 2 x Standard_E2ds_v4, in: aks}
  query: {label: Query pool, detail: "1 x Standard_E4ds_v4, tainted", in: aks}
  pgsub: {label: PostgreSQL subnet, detail: "10.42.2.0/24, delegated", in: vnet}
nodes:
  clients: {label: SQL clients, detail: flightsql_allowed_cidrs, kind: client}
  op: {label: Operator, detail: [operator_cidr, through the AKS API], kind: person}
  lb: {label: Azure Standard LB, detail: [Service qod-client, keeps the client IP], kind: balancer, in: rg}
  mgr: {label: QoD managers, detail: [2 replicas, HA], kind: service, accent: true, in: sys}
  pods: {label: Query pods, detail: [one DuckDB node each, spill on the ephemeral OS disk], kind: service, accent: true, in: query}
  otel: {label: OTel Collector, detail: [DaemonSet, Workload Identity], kind: metrics, in: aks}
  pg: {label: Flexible Server PostgreSQL 16, detail: [private access only, TLS required], kind: database, in: pgsub}
  blob: {label: Storage account, detail: [container ducklake, shared keys off], kind: bucket, in: rg}
  amw: {label: Azure Monitor workspace, detail: managed Prometheus, kind: metrics, in: rg}
  appi: {label: Application Insights, detail: Log Analytics workspace, kind: metrics, in: rg}
edges:
  - "clients -> lb: 31338, 9494 Flight SQL, Quack, TLS"
  - "lb -> mgr"
  - "op -> mgr: 20900 kubectl port-forward"
  - "mgr -> pods: 8080 started through the API"
  - "mgr -> pg: 5432"
  - "pods -> pg: 5432"
  - "pods -> blob: 443 az://ducklake/qod/, Workload Identity"
  - "otel -> amw: remote write"
  - "otel -> appi: logs"
```

What the stack creates, with the defaults:

| Part | Resources and defaults |
|---|---|
| Network | Resource group `<prefix>-rg` (`name_prefix`, default `qodaks`), VNet `10.42.0.0/16` (`vnet_cidr`) with a node subnet `10.42.1.0/24` and a PostgreSQL subnet `10.42.2.0/24` delegated to Flexible Server. |
| Cluster | AKS, Free tier (`aks_sku_tier`), the region's default Kubernetes version. Azure CNI Overlay powered by Cilium, which enforces NetworkPolicy. OIDC issuer and Workload Identity on. The API server accepts `operator_cidr` and `api_server_extra_cidrs` only. |
| System pool | 2 x `Standard_E2ds_v4` (2 vCPU, 16 GiB; `system_vm_size`, `system_node_count`): the AKS add-ons and the two managers. |
| Query pool | 1 x `Standard_E4ds_v4` (4 vCPU, 32 GiB; `query_vm_size`, `query_node_count`) on an ephemeral OS disk, tainted `qod.starlake.ai/query=true:NoSchedule`. The kubelet, and with it the query pods' spill directory (an emptyDir), sit on the VM's local cache or temp disk instead of a remote managed disk. |
| Catalog | Flexible Server PostgreSQL 16, `GP_Standard_D2ds_v5` (`db_sku`, 859 connections, 844 for users), 32 GiB, private access through the delegated subnet and a private DNS zone, no public endpoint, TLS required. QoD connects as the server administrator, which has CREATEDB without SUPERUSER. |
| DuckLake data | A storage account with shared keys off and a container `ducklake`; data path `az://ducklake/qod/`. `standard`: StorageV2. `high_performance`: Premium block blob. Hierarchical namespace is off on both. |
| Identities | Managed identity `<prefix>-qod` with Storage Blob Data Contributor on the container, and `<prefix>-otel` with Monitoring Metrics Publisher on the telemetry targets, each with a federated credential for its Kubernetes service account. |
| QoD | The QoD 0.16.1 Helm chart (`qod_version`), 2 managers in HA (`manager_replicas`), TLS on Flight SQL and Quack, the chart's and the module's NetworkPolicies. |
| Telemetry | `azure_monitor` (default): an Azure Monitor workspace, a Log Analytics workspace and Application Insights, fed by an OpenTelemetry Collector DaemonSet. |

Security, as the stack sets it:

- **Clients**: nothing is reachable from outside until `flightsql_allowed_cidrs` is set. The client load balancer's allow-list becomes an NSG rule, and the client IP is kept (`externalTrafficPolicy: Local`), so the NetworkPolicies filter on it too. 20900 stays behind `kubectl port-forward` unless `rest_ui_public`.
- **Kubernetes API**: authorized IP ranges, `operator_cidr` and `api_server_extra_cidrs`. The kubeconfig uses the cluster's local accounts (client certificates).
- **No keys**: no storage key and no telemetry key. QoD's query pods get an Entra token through Workload Identity: the managers' service account carries `azure.workload.identity/client-id`, and the query pods share it. Application Insights has local auth off, so its connection string admits nothing by itself.
- **Catalog**: no public endpoint; the pods' PostgreSQL egress is narrowed to the delegated subnet. QoD's clients negotiate TLS but do not verify the server certificate.
- **Secrets**: Terraform state holds the PostgreSQL password, the TLS key and the cluster's `kube_config` (a cluster-admin client certificate and key), and so does the `kubeconfig` file that `kubeconfig_command` writes (git ignores it). Keep the state in an encrypted remote backend for team use.

## How to

### Prerequisites

- Terraform 1.7 or newer (`required_version = ">= 1.7"`, provider `hashicorp/azurerm ~> 4.0`).
- The Azure CLI (`az`), and `jq` for the fleet commands below.
- The `qod` CLI on your workstation, at the server's version: `uv tool install qod==0.14.2`.
- An SSH key pair. The public key goes in `ssh_public_key`.

Credentials come from the environment, never from tfvars. Either sign in with `az login`, or use a service principal through `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET` and `ARM_TENANT_ID`. In both cases set `ARM_SUBSCRIPTION_ID`, which azurerm 4.x requires:

```bash
az login
export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
```

Quotas: the default single node needs 4 vCPUs of the DSv5 family in the region, the default fleet 12 (three `Standard_D4s_v5`). Check your regional vCPU quota before applying, especially for L-series sizes. The stacks do not check quotas.

The AKS stack has prerequisites of its own: see [Deploy on Kubernetes (AKS)](#deploy-on-kubernetes-aks).

### Deploy a single node

1. Get the code.

   ```bash
   git clone https://github.com/starlake-ai/qod-deployment.git
   cd qod-deployment/terraform/azure/single-node
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars`. Four variables have no default:

   ```hcl
   operator_cidr           = "203.0.113.4/32"            # your workstation, for SSH
   flightsql_allowed_cidrs = ["203.0.113.4/32"]          # empty list = nobody reaches 31338
   ssh_public_key          = "ssh-ed25519 AAAA... you@host"
   admin_password          = "change-me-to-a-real-passphrase"  # 12+ characters, never "admin"

   # location         = "westeurope"
   # vm_size          = "Standard_L8s_v3"   # local NVMe for spill
   # db_sku           = "B_Standard_B2s"
   # rest_ui_public   = false                # true opens 20900 to operator_cidr

   # Setup options (defaults shown)
   # ducklake_storage = "s3"       # Azure Blob Storage, or "local": managed disk at /srv/qod-data
   # postgres_mode    = "managed"  # Flexible Server, or "local": PostgreSQL container on 127.0.0.1
   # network_mode     = "public"   # or "private": no public IP, egress through a NAT gateway
   ```

3. Apply. Flexible Server is the slowest resource of the apply.

   ```bash
   terraform init
   terraform apply
   ```

4. Wait for cloud-init and check the service. In `network_mode = "private"`, use `manager_private_ip` from a host that reaches the VNet.

   ```bash
   IP=$(terraform output -raw manager_public_ip)
   ssh ubuntu@"$IP" 'sudo cloud-init status --wait && systemctl is-active quack-on-demand'
   ssh ubuntu@"$IP" 'curl -s http://127.0.0.1:20900/health; curl -s http://127.0.0.1:20900/ready'
   ```

5. Open the REST tunnel (the REST port is closed by default) and note the FlightSQL endpoint:

   ```bash
   ssh -f -N -L 20900:localhost:20900 ubuntu@"$IP"   # then http://localhost:20900
   terraform output -raw flightsql_endpoint          # <ip>:31338, TLS
   ```

6. Continue with [First use](#first-use).

The outputs are `setup`, `resource_group`, `manager_public_ip` (null in private mode), `manager_private_ip`, `flightsql_endpoint`, `rest_ui_tunnel`, `pg_host`, `pg_port`, `storage_account`, `ducklake_container`, `data_disk_id` and `vm_id`.

### Deploy a fleet

1. Get the code and copy the example tfvars.

   ```bash
   cd qod-deployment/terraform/azure/fleet
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars`:

   ```hcl
   operator_cidr           = "203.0.113.4/32"            # SSH: load balancer port 22 -> manager 0
   flightsql_allowed_cidrs = ["203.0.113.4/32"]          # 31338 and 9494; empty list = nobody
   ssh_public_key          = "ssh-ed25519 AAAA... you@host"
   admin_password          = "change-me-to-a-real-passphrase"  # the same on every manager

   # worker_count  = 3          # VMs, each runs a worker
   # manager_count = 2          # at least 2, at most worker_count
   # network_mode  = "public"   # or "private": load balancer frontend inside the VNet
   # db_sku        = "GP_Standard_D2ds_v5"
   ```

3. Apply:

   ```bash
   terraform init
   terraform apply
   ```

4. Wait for cloud-init on every VM. Manager 0 is reached through the load balancer's SSH NAT rule, the other VMs through manager 0 as a jump host. In private mode, run this from a host that reaches the VNet.

   ```bash
   LB=$(terraform output -raw lb_address)
   ssh ubuntu@"$LB" 'sudo cloud-init status --wait && systemctl is-active quack-on-demand qod-worker qod-haproxy'
   for ip in $(terraform output -json worker_ips | jq -r '.[1:][]'); do
     ssh -J ubuntu@"$LB" ubuntu@"$ip" 'sudo cloud-init status --wait && systemctl is-active qod-worker qod-haproxy'
   done
   ```

   On VMs `1 .. manager_count-1`, also check `systemctl is-active quack-on-demand`.

5. Check that every worker joined. On manager 0, log in inside the manager container (user `admin`, password `admin_password`) and list the servers:

   ```bash
   ssh -t ubuntu@"$LB"
   sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900
   sudo docker exec -it qod-manager qod fleet servers
   ```

   Every VM appears as `<prefix>-w<i>` (default `qodfleet-w0`, `qodfleet-w1`, ...), approved, with liveness `reachable`. The same list is available from your workstation through the tunnel: `ssh -f -N -L 20900:localhost:20900 ubuntu@"$LB"`, then `qod login --url http://localhost:20900` and `qod fleet servers`.

6. Continue with [First use](#first-use), against manager 0.

Clients use `terraform output -raw flightsql_endpoint` (FlightSQL, TLS) or `ATTACH '<duckdb_endpoint>'` in DuckDB, where `terraform output -raw duckdb_endpoint` prints `quack:<lb address>`. See [DuckDB](../connecting/duckdb.md). The outputs are `setup`, `resource_group`, `lb_address`, `flightsql_endpoint`, `duckdb_endpoint`, `rest_ui`, `ssh_manager0`, `manager_ips`, `worker_ips`, `pg_host`, `pg_port`, `storage_account` and `ducklake_container`.

### First use

A fresh install has no tenant. Until a tenant, a database and a pool exist, FlightSQL refuses connections with `missing tenant scope ... 'tenant' header required`.

Sign in as the admin user: `admin` (or `admin@localhost.local`) with the `admin_password` from your tfvars. The stacks also write a `QOD_API_KEY` to the env file, but QoD 0.14.2 ignores it and logs at boot that the manager no longer accepts a static API key: do not use it. For automation, mint a personal access token with `qod auth pat create` (see [Authenticating](../connecting/authenticating.md)).

On the VM (single node) or on manager 0 (fleet), inside the manager container, which has the same `qod` version as the server:

```bash
sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900          # user admin, password = admin_password
sudo docker exec -it qod-manager qod tenant create acme --display-name Acme
sudo docker exec -it qod-manager qod database create --tenant acme --name lake   # -> database acme_lake
sudo docker exec -it qod-manager qod pool create --tenant acme --db acme_lake --pool bi --size 1 --dual 1
```

`--display-name` is required on `tenant create` in 0.14.2. Then, from your workstation over FlightSQL (TLS, self-signed by default):

```bash
qod login --url http://<rest address>:20900      # rest_ui_public, or http://localhost:20900 through the SSH tunnel
qod sql --tenant acme --pool bi --superuser "SELECT 42"
```

`qod sql` asks for the SQL password, or reads it from `QOD_PASSWORD`. Your address must be in `flightsql_allowed_cidrs`.

Where the data lands: the env file sets `QOD_DUCKLAKE_DATA_PATH` to `az://ducklake/qod` with Blob Storage (single node default and fleet), or `/srv/qod-data/ducklake/qod` with `ducklake_storage = "local"`. On a local-mode run (on GCP), a database created without a data path got `/srv/qod-data/ducklake/acme_lake`. With Blob Storage the equivalent is expected to be `az://ducklake/acme_lake`; this has not been checked on Azure.

### Operate

**Logs.** QoD writes to the journal through Docker's journald driver. Each is a separate command:

```bash
sudo journalctl CONTAINER_NAME=qod-manager -f     # QoD manager
sudo journalctl -u quack-on-demand                # the unit: preflight, database wait, image pull
sudo journalctl CONTAINER_NAME=qod-postgres       # local PostgreSQL (postgres_mode = "local")
sudo journalctl CONTAINER_NAME=qod-worker         # fleet worker
sudo journalctl CONTAINER_NAME=qod-haproxy        # fleet heartbeat proxy
sudo journalctl -u qod-worker -u qod-haproxy      # the fleet units
```

**Upgrade in place** (no rebuild). Read [Upgrading](../upgrading/to-0-11.md) for the target version first.

- Single node: set `QOD_VERSION=<new>` in `/etc/quack-on-demand.env`, then `sudo systemctl restart quack-on-demand`. The unit pulls the new tag once.
- Fleet, one VM at a time, managers one by one: set `QOD_VERSION=<new>` in `/etc/quack-on-demand.env` (managers) and in `/etc/qod/worker.env` (every VM). Then run `sudo systemctl restart quack-on-demand qod-worker` on a manager VM, and `sudo systemctl restart qod-worker` on a worker-only VM.

Set the same `qod_version` in `terraform.tfvars` afterwards. A later rebuild runs whatever tag Terraform renders into cloud-init.

**Rebuild and replace.** The VM's cloud-init is its `custom_data`: any change that re-renders it (for example `qod_version`, `admin_password`, `tls_mode`) replaces the VM on the next apply. To rebuild on purpose:

```bash
terraform apply -replace=module.instance.azurerm_linux_virtual_machine.qod        # single node
terraform apply -replace='module.vms.azurerm_linux_virtual_machine.vm[2]'         # one fleet VM
```

On the single node the static public IP is kept and, in local modes, the data disk is reattached as is. The new VM has a new SSH host key.

**Scale the fleet.** Change `worker_count` and apply. New VMs boot and join on their own, and their addresses continue the `10 + i` sequence. Lowering `worker_count` destroys the highest-numbered VMs without draining them: the nodes they host are lost until the managers reassign their slots. Drain them first with `qod fleet drain <name>` (see [Fleet deployment](./deploy-fleet.md#operate-the-fleet)). Changing `manager_count` re-renders every VM's HAProxy list, so it replaces every VM.

**Back up the data disk** (single node, local modes). Nothing backs it up. Snapshot it yourself:

```bash
az snapshot create --resource-group <a resource group of yours> --name qod-data-$(date +%F) \
  --source "$(terraform output -raw data_disk_id)"
```

With the default setup there is no data disk: the state is in Flexible Server and Blob Storage.

### Tear down

```bash
terraform destroy
```

- **No deletion protection.** The stacks set none: `terraform destroy` deletes Flexible Server with no final backup. Export what you need first.
- **Object storage goes with its data.** The storage account and its `ducklake` container are deleted, blobs included. A non-empty container does not stop the destroy.
- **The data disk is destroyed** (local modes), with no snapshot.
- **Resources you added block it.** The azurerm provider refuses by default to delete a resource group that still holds resources outside the Terraform state. Keep your own snapshots in another resource group, or delete them before `terraform destroy`.

### Deploy on Kubernetes (AKS)

The stack is [`terraform/azure/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/azure/kubernetes); its [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/azure/kubernetes/README.md) lists every variable and output, and its troubleshooting.

#### AKS prerequisites

- Terraform 1.12 or later, the Azure CLI, and kubectl.
- `az login`, and the subscription in `ARM_SUBSCRIPTION_ID`, as for the other stacks.
- **Rights to create role assignments.** The stack grants roles to its identities: Network Contributor on the node subnet, Storage Blob Data Contributor on the container, Monitoring Metrics Publisher on the telemetry targets. Contributor alone is not enough: use Owner, or Contributor plus User Access Administrator (or Role Based Access Control Administrator) on the subscription.
- **The `Microsoft.Monitor` resource provider.** azurerm registers the common providers; register the Azure Monitor workspace's provider once per subscription, or the apply fails with `MissingSubscriptionRegistration`:

  ```bash
  az provider register --namespace Microsoft.Monitor --wait
  ```

- **Quota.** The defaults need 8 vCPU of the Standard EDSv4 family, 10 while the system pool upgrades (one surge node), and about 12 while a pool is rotated through its temporary pool, which happens when you change a property that recreates its nodes. A new pay-as-you-go subscription often has 10 regional vCPU and 0 for some families (DSv5 among them). Check before applying, and raise the quota in the portal (Quotas, Compute) if needed:

  ```bash
  az vm list-usage --location francecentral \
    --query "[?name.value=='cores' || name.value=='standardEDSv4Family'].{name:name.localizedValue, used:currentValue, limit:limit}" -o table
  ```

- **Your address in `operator_cidr`.** The API server accepts only `operator_cidr` and `api_server_extra_cidrs`, and Terraform's kubernetes and helm providers talk to it directly: run Terraform from one of those ranges. A CI runner needs its egress IP in `api_server_extra_cidrs`.

#### Configure and apply

1. Go to the stack and write the tfvars:

   ```bash
   cd qod-deployment/terraform/azure/kubernetes
   cp terraform.tfvars.example terraform.tfvars
   ```

   ```hcl
   # Your range. The AKS API server accepts it (Terraform and kubectl run from it).
   operator_cidr = "203.0.113.4/32"

   # Who may reach Flight SQL (31338) and DuckDB quack: (9494). Empty = nobody.
   flightsql_allowed_cidrs = ["198.51.100.0/24"]

   location = "francecentral"
   # api_server_extra_cidrs = ["198.51.100.7/32"]   # a CI runner, a bastion
   # query_vm_size          = "Standard_E4ds_v4"    # production: Standard_E8ds_v6, Standard_L8s_v3
   # db_sku                 = "GP_Standard_D2ds_v5" # B_Standard_B2s where Burstable is offered
   # object_storage_tier    = "standard"            # "high_performance": Premium block blob
   # telemetry_destination  = "azure_monitor"       # "in_cluster", "otlp", "remote_write" or "none"
   ```

   | Variable | Default | What it does |
   |---|---|---|
   | `operator_cidr` | required | With `api_server_extra_cidrs`, the only ranges the API server accepts; also the admin UI's with `rest_ui_public`. |
   | `flightsql_allowed_cidrs` | `[]` | Who reaches 31338 and 9494. Empty: nobody. |
   | `location` | `francecentral` | Azure region. |
   | `name_prefix` | `qodaks` | Prefix of every name; resource group `<prefix>-rg`. |
   | `api_server_extra_cidrs` | `[]` | More ranges allowed on the API server. |
   | `kubernetes_version` | `null` | The region's default. |
   | `aks_sku_tier` | `Free` | `Standard` adds the API server uptime SLA. |
   | `system_vm_size` / `system_node_count` | `Standard_E2ds_v4` / `2` | Production: 2 or 3 x `Standard_E4ds_v5` or `_v6`. |
   | `query_vm_size` / `query_node_count` | `Standard_E4ds_v4` / `1` | Production: `Standard_E8ds_v6` or `Standard_L8s_v3` and up. |
   | `query_os_disk_size_gb` | `100` | Must fit the size's cache or temp disk. |
   | `query_kubelet_disk_type` | `OS` | `Temporary` moves the kubelet to the temp disk. |
   | `db_sku` | `GP_Standard_D2ds_v5` | Flexible Server SKU; see below. |
   | `object_storage_tier` | `standard` | `high_performance`: a Premium block blob account. |
   | `storage_replication_type` | `LRS` | Or `ZRS`, for production. |
   | `qod_version` | `0.16.1` | QoD chart and images. |
   | `manager_replicas` | `2` | Managers in HA mode. |
   | `admin_password` | empty | Empty: generated; read it with `admin_password_command`. |
   | `query_default_cpu` / `query_default_memory` | `1` / `4Gi` | Requests of a query pod that declares none: three fit on the default query node. |
   | `rest_ui_public` | `false` | Opens 20900 to `operator_cidr` through a second load balancer. |
   | `telemetry_destination` | `azure_monitor` | `in_cluster`, `otlp`, `remote_write` or `none`. |
   | `monitoring_reader_ids` | `[]` | Entra object ids granted Monitoring Data Reader, to query the metrics. |

   **The catalog SKU.** The default, `GP_Standard_D2ds_v5`, allows 859 connections, 844 of them for users (Azure reserves 15). Where Azure allows Burstable in your subscription and region, `B_Standard_B2s` costs less and allows 429 connections, 414 for users. Some subscriptions cannot create Burstable SKUs in francecentral even though `az postgres flexible-server list-skus` lists them: the create fails with `SkuNotAvailable`, so keep a General Purpose SKU there. `B_Standard_B1ms` (35 user connections) is too few for the managers plus one catalog connection per query pod.

2. Create the stack. It takes about 20 minutes: the cluster and the Flexible Server in parallel, then QoD.

   ```bash
   terraform init
   terraform apply
   ```

   If the first apply fails creating the cluster with a permission error on the node subnet, the control plane's Network Contributor role had not propagated yet: run `terraform apply` again.

With the defaults in francecentral, the stack costs about USD 670 a month, or USD 0.90 an hour, at pay-as-you-go list prices per the stack's README: about 245 for the system pool, 245 for the query pool, 155 for the Flexible Server and 25 for the load balancer and public IPs, plus usage. `B_Standard_B2s`, where allowed, lowers the Flexible Server line.

#### First use on AKS

`kubeconfig_command` writes `./kubeconfig` in the stack directory, never `~/.kube/config`. Then read the admin password from its Secret:

```bash
$(terraform output -raw kubeconfig_command)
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

The first query pod pulls its image: the pool answers after a minute or two. A new role assignment can take up to 30 minutes to apply: until then the first statement that writes data may fail with `AuthorizationPermissionMismatch` (403); retry it. The admin UI is behind a port-forward: run `$(terraform output -raw admin_ui_command)`, then open `http://127.0.0.1:20900/ui/`.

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

**Pin pools to the query pool.** The query pool is tainted: query pods land there only when their pool's cohort placement says so, and run on the system nodes otherwise. The `query_pool_placement` output is that placement:

```bash
terraform output -raw query_pool_placement      # the placement block
kubectl -n qod exec "$POD" -- qod manifest export > manifest.yaml
# under the pool, add:
#   cohorts:
#     - placement: <the block above>
#       distribution: { writeonly: 0, readonly: 0, dual: 1 }
kubectl -n qod exec -i "$POD" -- qod manifest import - < manifest.yaml
```

On v6 sizes with local NVMe (`Standard_E8ds_v6`, `Standard_D8ds_v6`) the ephemeral OS disk, and the spill with it, is on NVMe. L-series NVMe data disks are not used by the spill without custom node setup.

**Warm queries.** QoD 0.16.1 opens every query node with DuckDB's external file cache off, so a query pod reads the Parquet files from Blob Storage again on every query. Only a superuser can turn the cache on, per pool, through its initSql; see [Warm queries on GCS](./deploy-cloud-gcp.md#warm-queries-on-gcs) for the command and the trade-off.

#### `high_performance`: Premium block blob

`object_storage_tier = "high_performance"` creates the storage account as a Premium block blob account (`BlockBlobStorage`) instead of StorageV2: lower latency and a lower transaction price, a higher price per GB, and no access tiers. QoD reaches it the same way, `az://ducklake/qod/` through the Blob API with Workload Identity, so nothing else changes. Check that your region offers `ZRS` for Premium before you set `storage_replication_type = "ZRS"`.

#### Telemetry: Azure Monitor and Application Insights

With `telemetry_destination = "azure_monitor"` (the default):

- **Metrics** go to the Azure Monitor workspace through Prometheus remote write. Query them with PromQL at `prometheus_query_endpoint`, after granting yourself Monitoring Data Reader through `monitoring_reader_ids`, or add the workspace as a data source in Azure Managed Grafana and import QoD's [dashboard](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes/dashboards). The workspace refuses a selector without an exact metric name (`{job="quack-on-demand"}` alone fails): query a series, for example `process_uptime_seconds{job="quack-on-demand"}`, `pool_nodes` or `flightsql_sessions_active`.
- **Logs** go to Application Insights, stored in the Log Analytics workspace:

  ```bash
  az monitor log-analytics query --workspace "$(terraform output -raw log_analytics_workspace_id)" \
    --analytics-query "AppTraces | where TimeGenerated > ago(1h) | take 20" -o table
  ```

- The collector signs both with its own identity, which holds Monitoring Metrics Publisher on the workspace's data collection rule and on Application Insights. Right after apply, the role assignments can take up to 30 minutes to apply: no metrics until then.

With `in_cluster`, Prometheus, Loki and Grafana run in the cluster on `managed-csi` volumes: `$(terraform output -raw grafana_command)`, then `http://127.0.0.1:3000`, user `admin`, password from `grafana_password_command`. For the QoD metrics themselves, see [Observability](./observability.md).

#### Tear down the AKS stack

```bash
terraform destroy
```

The module's LoadBalancer Services go first, while the nodes still run, so the Azure load balancer rules and public IPs are released before the cluster. The resource group goes last, with anything Azure added to it (the Application Insights Smart Detection action group). The Flexible Server, its catalogs, the storage account and its blobs are deleted with it.

### Status

On Azure, both stacks are tested only without a cloud:

- `terraform validate` and `terraform test` pass: 10 runs against mock providers for the single node (setup options and input guards), 10 for the fleet (topology, both network modes, the REST/UI rule and input guards).
- The fleet cloud-init, rendered for a manager VM and a worker-only VM in both TLS modes, passes `bash -n` and shellcheck.

No `terraform apply` has been run on a real Azure subscription. Unverified until one:

| Stack | Not yet proven on Azure |
|---|---|
| Single node | Data disk device paths (`/dev/disk/azure/scsi1/lun0`, `/dev/disk/azure/data/by-lun/0`), scratch disk detection, Flexible Server private access, NAT gateway egress, the Docker daemon settings |
| Fleet | Fleet join and HA handover, HAProxy's `/health` checks against the managers, the load balancer probe and SSH NAT rule, scratch disk detection |

What has been verified elsewhere applies to the QoD image, not to the Azure resources: on 2026-11-25 a real single-node run of the GCP twin of this stack (QoD 0.14.2) booted QoD, mounted its data disk at `/srv/qod-data`, and passed the [First use](#first-use) sequence from a laptop over FlightSQL. Treat the single-node and fleet stacks as ready for a first real apply, not as a validated production deployment.

**AKS.** `terraform test` runs against mocked providers. The stack's live test, `tests/smoke.sh`, applies the stack in a subscription, runs its checks, destroys it and checks that no resource group of the stack is left. It passed on 2026-12-02 in francecentral with `object_storage_tier = "high_performance"` (a Premium block blob account), in about 25 minutes from apply to the end of teardown. Earlier runs with `standard` passed the checks through Workload Identity, the query pool, Azure Monitor and Application Insights; the failover, Pod Security and allow-list checks ran in the `high_performance` run.

| Item | Result |
|---|---|
| Apply, both managers ready | passed |
| Managers' Kubernetes API egress | the module default kept, the instance metadata address excluded |
| Flight SQL creates and counts a table, and DuckDB over Quack with TLS, through the load balancer | passed |
| Workload Identity | the query pods carry a federated token; Blob writes signed with Entra ID show in the storage account's metrics; no storage key |
| PostgreSQL egress | narrowed to the delegated subnet |
| Query pool | ephemeral OS disk; a pool placed with `query_pool_placement` runs there and reads its table from Blob |
| Metrics in the Azure Monitor workspace | QoD series at the workspace's PromQL endpoint |
| Logs in Application Insights | QoD log rows in `AppTraces` |
| Failover, Pod Security, allow-list | queries served with one manager left; the QoD namespace passes `restricted`; a range without the client is refused at the TLS handshake |
| Teardown | no resource group of the stack left (the stack's, its `MC_` and `MA_` groups) |
