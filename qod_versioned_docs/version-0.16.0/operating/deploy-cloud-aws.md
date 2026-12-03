---
id: deploy-cloud-aws
title: "AWS: single node, fleet and EKS with Terraform"
sidebar_label: AWS
description: "Deploy quack-on-demand on AWS with Terraform: one EC2 instance on RDS and S3, a fleet of EC2 workers with active-active managers behind a Network Load Balancer, or an EKS cluster with the QoD Helm chart, Pod Identity and CloudWatch."
keywords: ["aws", "terraform", "ec2", "rds", "s3", "network load balancer", "duckdb deployment", "fleet", "single node", "eks", "kubernetes", "helm", "s3 express one zone", "cloudwatch", "pod identity"]
---

Audience: platform engineer who deploys on AWS with Terraform.
Scenario: one EC2 instance for a team or an evaluation, a fleet of EC2 instances with two or more managers for high availability, or an EKS cluster, each created with one `terraform apply`.

QoD runs on AWS in three shapes:

- **Single node**: one EC2 instance runs the manager, which spawns its DuckDB nodes as child processes inside its container (the local runtime).
- **Fleet**: `worker_count` EC2 instances each run a fleet worker (one DuckDB node), and the first `manager_count` of them also run a manager, behind a Network Load Balancer.
- **Kubernetes (EKS)**: an EKS cluster runs two managers in HA, which start one pod per DuckDB node (the Kubernetes runtime), behind a Network Load Balancer.

The single-node and fleet shapes run the Docker image `starlakeai/quack-on-demand` under systemd, on the host network, with no Kubernetes; nothing is built on the instances. The EKS shape installs the published QoD Helm chart. The Terraform lives in the [`starlake-ai/qod-deployment`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/aws) repository, folder `terraform/aws/`: [`single-node/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/aws/single-node), [`fleet/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/aws/fleet), [`kubernetes/`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/aws/kubernetes), and the shared `modules/`. The EKS stack installs QoD with the shared module [`terraform/modules/qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes).

For the runtimes themselves, see [Single-server production deployment](./deploy-single-server.md), [Fleet deployment](./deploy-fleet.md) and [Kubernetes deployment](./deploy-kubernetes.md). This page covers what the AWS stacks create and how to run them.

## Architecture

### Single node

The default setup keeps the DuckLake data on S3, the catalog on RDS, and the instance on a public subnet with an Elastic IP.

```diagram
title: QoD on a single EC2 instance, with DuckLake data on S3 and the catalog on RDS
zones:
  vpc: {label: VPC, detail: 10.42.0.0/16}
  pub: {label: Public subnets, detail: 2 AZs, in: vpc}
nodes:
  op: {label: Operator, detail: operator_cidr, kind: person}
  clients: {label: SQL clients, detail: flightsql_allowed_cidrs, kind: client}
  ec2:
    label: EC2 t3.large
    kind: server
    accent: true
    in: pub
    detail: [Ubuntu 22.04, Elastic IP, systemd unit quack-on-demand, qod-manager and local nodes]
  rds:
    label: RDS PostgreSQL 16
    kind: database
    in: pub
    detail: [db.t3.medium, not publicly accessible, control plane and DuckLake catalogs]
  gw: {label: S3 gateway endpoint, kind: gateway, in: vpc}
  s3: {label: S3 bucket, detail: [qod-ducklake-xxxxxxxx, DuckLake Parquet files], kind: bucket}
edges:
  - "op -> ec2: 22 SSH"
  - "clients -> ec2: 31338 FlightSQL, TLS"
  - "op -.-> ec2: 20900 REST and UI, when rest_ui_public"
  - "ec2 -> rds: 5432"
  - ec2 -> gw
  - gw -> s3
```

Three variables pick the rest of the setup:

| Variable | Values (default first) | What it changes on AWS |
|---|---|---|
| `ducklake_storage` | `s3`, `local` | `s3`: a dedicated S3 bucket (public access blocked, AES256 encryption) and a scoped IAM user whose access key reaches the instance. `local`: no bucket; the parquet files go to an encrypted EBS volume (`gp3`, `data_volume_size_gb`, default 100) mounted at `/srv/qod-data`, under `/srv/qod-data/ducklake`. |
| `postgres_mode` | `managed`, `local` | `managed`: RDS PostgreSQL 16, database `qod`, generated master password, reachable only from the instance's security group. `local`: no RDS; a `postgres:16.16` container (`local_postgres_image`) runs as the `qod-postgres` systemd unit on `127.0.0.1:5432`, with its data on the EBS volume under `/srv/qod-data/postgres`. |
| `network_mode` | `public`, `private` | `public`: public subnet and an Elastic IP. `private`: the instance and RDS move to two private subnets, no public IP, egress through a NAT gateway (about USD 35 a month plus per-GB processing, per the stack's README). S3 traffic skips the NAT through the gateway endpoint in both modes. |

The EBS data volume exists as soon as either local mode is on. It is a separate resource from the instance, so it survives an instance replacement: cloud-init formats it as ext4 only when it carries no filesystem yet, and a new instance mounts the old data as is.

When the instance type has instance-store NVMe (`r6id.*`, `i4i.*`, `i3.*`, the `*d` types), cloud-init assembles the drives (RAID0 when there are several), mounts them at `/mnt/nvme` and uses them for DuckDB spill only. Without them, spill goes to the root disk. Instance store never holds DuckLake data or the catalog.

What gets created (`terraform/aws/single-node/main.tf`, about 26 resources with the defaults):

| Module | Resources and defaults |
|---|---|
| `network` | VPC `10.42.0.0/16` (`vpc_cidr`), 2 public subnets in 2 AZs (RDS needs two), internet gateway, route table, S3 gateway endpoint. `private` adds 2 private subnets, a NAT gateway and its Elastic IP. |
| `security` | Instance security group (22, 20900, 31338) and RDS security group (5432 from the instance security group only). |
| `rds` | `managed` only: `aws_db_instance` `qod-pg`, PostgreSQL 16, `db_instance_class` `db.t3.medium`, 20 GiB `gp3` (`db_allocated_storage`), encrypted, single AZ, master user `qodadmin` (`db_username`). |
| `s3` | `s3` only: bucket `qod-ducklake-<random hex>`, IAM user `qod-ducklake` with list/get/put/delete on that bucket, an access key. `s3_access_logging = true` adds a logs bucket. |
| `data-volume` | Either local mode: encrypted EBS volume, `gp3` (`data_volume_type`), 100 GiB (`data_volume_size_gb`, at least 10). |
| `instance` | EC2 `t3.large` (`instance_type`), latest Canonical Ubuntu 22.04 amd64 AMI, 30 GiB encrypted `gp3` root disk, key pair `qod-key`, the rendered cloud-init as user data. `public` adds the Elastic IP. |

The manager reads its settings from `/etc/quack-on-demand.env`. The DuckLake data path is `s3://<ducklake_bucket>/qod` with S3, or `/srv/qod-data/ducklake/qod` with `local`. On a GCP run of the same template layout, a database `acme_lake` created through the CLI landed in `/srv/qod-data/ducklake/acme_lake`, next to `qod`, not inside it. Expect the same on AWS (`s3://<ducklake_bucket>/acme_lake/` with S3); this has not been checked on AWS.

### Fleet

```diagram
title: QoD fleet on AWS, three VMs behind a Network Load Balancer
zones:
  vpc: {label: VPC, detail: 10.42.0.0/16}
  priv: {label: Private subnets, detail: 10.42.2.0/24 and 10.42.3.0/24, in: vpc}
nodes:
  clients: {label: SQL clients, detail: flightsql_allowed_cidrs, kind: client}
  op: {label: Operator, detail: operator_cidr, kind: person}
  nlb:
    label: Network Load Balancer
    kind: balancer
    detail: [internet-facing, or internal when private, "TCP 31338, 9494, 22", and 20900 when rest_ui_public]
  vm0:
    label: VM 0
    kind: server
    accent: true
    in: priv
    detail: [10.42.2.10, qod-manager, "qod-worker, one node", qod-haproxy 127.0.0.1:20990]
  vm1:
    label: VM 1
    kind: server
    accent: true
    in: priv
    detail: [10.42.3.11, qod-manager, "qod-worker, one node", qod-haproxy 127.0.0.1:20990]
  vm2:
    label: VM 2
    kind: server
    accent: true
    in: priv
    detail: [10.42.2.12, "qod-worker, one node", qod-haproxy 127.0.0.1:20990]
  rds: {label: RDS PostgreSQL 16, detail: "db.t3.medium, private", kind: database, in: vpc}
  gw: {label: S3 gateway endpoint, kind: gateway, in: vpc}
  nat: {label: NAT gateway, detail: "egress: Docker Hub, apt", kind: gateway, in: vpc}
  s3: {label: S3 bucket, detail: DuckLake Parquet files, kind: bucket}
edges:
  - "clients -> nlb: 31338, 9494"
  - "op -> nlb: 22"
  - "nlb -> vm0: client ports"
  - "nlb -> vm1: client ports"
  - "nlb -> vm0: 22 manager 0 only"
  - "vm2 -> vm0: 20900 heartbeats, through local HAProxy"
  - "vm2 -> vm1: 20900 heartbeats"
  - "vm0 -> rds: 5432"
  - "vm1 -> rds: 5432"
  - vm0 -> gw
  - vm1 -> gw
  - gw -> s3
  - vm2 -> nat
```

How it fits together (`terraform/aws/fleet/`):

- **Managers** run on VMs `0 .. manager_count-1` in the fleet runtime with HA on (`QOD_RUNTIME_TYPE=fleet`, `QOD_HA_ENABLED=true`). They share the control plane in RDS and elect a leader there; any manager serves any client. Nodes call each manager back on its own private address (`QOD_INTERNAL_URL=http://<vm ip>:20901`), never through the load balancer.
- **Workers** run on every VM, managers included: the image's `worker` role (`qod fleet join`), one node each, node port 21900. A worker heartbeats to `http://127.0.0.1:20990`, the local HAProxy, which health-checks every manager's `GET /health` on 20900 every 2 s and forwards to a live one. Losing a manager does not strand a worker.
- **Credentials**: a worker's env file, `/etc/qod/worker.env`, holds only the join token. The manager sends the PostgreSQL and S3 credentials with each node assignment. Joins are approved automatically only from the two private subnets (`QOD_FLEET_AUTO_APPROVE`).
- **Fixed addresses**: VM `i` is host `10 + i` of private subnet `i % 2` (`10.42.2.0/24` or `10.42.3.0/24` with the default `vpc_cidr`). Every VM's cloud-init therefore knows every manager's address before anything exists.
- **Load balancer**: one Network Load Balancer, TCP passthrough, cross-zone on. Listeners on 31338 and 9494 (and 20900 when `rest_ui_public = true`) forward to the manager VMs; their target groups health-check `GET /health` on 20900. A listener on 22 forwards to manager 0 only.
- **No public IPs** on any VM, in either network mode. `network_mode = "public"` makes the NLB internet-facing; `"private"` makes it internal.

| Variable | Default | Notes |
|---|---|---|
| `worker_count` | `3` | Fleet VMs; at least 2. Every VM runs a worker. |
| `manager_count` | `2` | At least 2, at most `worker_count` (checked at plan time). |
| `instance_type` | `m6i.xlarge` | Every VM, 4 vCPU and 16 GiB per the stack's README. Ubuntu 24.04 AMI, 30 GiB encrypted `gp3` root disk. |
| `db_instance_class` | `db.t3.medium` | About 400 connections; the managers and every node hold catalog connections. |
| `qod_version` | `0.14.2` | Exact versions only; `latest` is refused. |
| `haproxy_image` | `haproxy:3.0.31` | Exact versions only. |
| `duckdb_memory_fraction` | `0.5` | Node `memory_limit` as a fraction of VM RAM. |
| `admin_password` | none, required | At least 12 characters, not `admin`. The managers' preflight refuses default-like values. |
| `tls_mode` | `self-signed` | Or `provided`, with `tls_cert_pem` and `tls_key_pem` installed on every manager. |
| `maintenance_enabled` | `true` | QoD maintenance scheduler; `maintenance_min_interval_min` defaults to 30. |

The fleet stack always uses RDS and S3: it has no `ducklake_storage` or `postgres_mode` variable.

### Network and security

| Port | Service | Single node, `public` | Single node, `private` | Fleet |
|---|---|---|---|---|
| 31338 | FlightSQL edge, TLS | `flightsql_allowed_cidrs` (empty by default) | VPC CIDR + `private_access_cidrs` | NLB listener; VM security group admits `flightsql_allowed_cidrs` (empty by default) and the VPC CIDR |
| 9494 | DuckDB quack front door | not opened | not opened | NLB listener; same sources as 31338 |
| 20900 | REST API and admin UI, plain HTTP | `operator_cidr` when `rest_ui_public = true`, else closed (SSH tunnel) | VPC CIDR + `private_access_cidrs` | VPC CIDR (heartbeats, NLB health checks); `operator_cidr` through the NLB only when `rest_ui_public = true` |
| 22 | SSH | `operator_cidr` | VPC CIDR + `private_access_cidrs` | NLB port 22 to manager 0 from `operator_cidr`; VPC CIDR for `ssh -J` hops between VMs |
| 20901 | Manager internal URL (HA, node verdict calls) | not opened | not opened | VPC CIDR |
| 21900 | Fleet node port, manager to node | not opened | not opened | VPC CIDR |
| 5432 | PostgreSQL | RDS: from the instance security group only. Local: `127.0.0.1` only | same | RDS: from the fleet VM security group only |

In `network_mode = "public"` the single-node security group adds no rule for a port whose list is empty: with the defaults only SSH from `operator_cidr` is open. The REST API and admin UI are plain HTTP, so prefer the SSH tunnel to `rest_ui_public = true`.

**Where filtering happens.** The fleet NLB has no security group. With instance targets it preserves the client IP, so the source filtering happens on the VMs' security group (`qod-fleet-vm`), against the real client address. Inside the VPC every fleet port is open to the VPC CIDR, so in private mode any host in the VPC reaches 31338, 9494 and 20900 whatever `flightsql_allowed_cidrs` says.

**SSH path.** Single node: straight to the Elastic IP (`public`), or to `manager_private_ip` from a host that reaches the VPC (`private`). Fleet: `ssh ubuntu@<lb_address>` lands on manager 0; every other VM is one hop further, `ssh -J ubuntu@<lb_address> ubuntu@<private ip>`. The login user is `ubuntu`.

**Secrets.** Every secret lives in root-only (`0600`) env files on the instances: `/etc/quack-on-demand.env` on managers (PostgreSQL password, S3 access key, admin password, session secret, join token), `/etc/qod/worker.env` on every fleet VM (join token only), `/etc/qod-postgres.env` with a local PostgreSQL. Docker hands the values to the containers. The fleet stack has no secret outputs. The single-node stack echoes `admin_password` (your own tfvars value) as a sensitive output for scripts. Both stacks render the secrets into the instances' user data, so they also sit in the local `terraform.tfstate`: keep it out of git, or move it to an encrypted remote backend.

**Instance metadata.** Both stacks require IMDSv2 with a hop limit of 1, and cloud-init installs an nftables rule that drops TCP 80 to `169.254.169.254` for every non-root user. Containers run on the host network as uid 1000, so the rule keeps them, and the DuckDB nodes, away from the user data, which holds the database password and the S3 key.

Docker runs with `"iptables": false` and no bridge network, so it publishes nothing on its own. For the QoD-side controls, see [Hardening](./hardening.md) and [TLS](./tls.md).

### Kubernetes (EKS)

The stack [`terraform/aws/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/aws/kubernetes) creates a VPC, an EKS cluster with two node groups, RDS PostgreSQL for the catalogs and an S3 bucket for the DuckLake files, then installs QoD with the shared module [`qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes). QoD and the collector reach S3 and CloudWatch through EKS Pod Identity: no access key exists anywhere. The stack's [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/aws/kubernetes/README.md) is the full reference, with the [full architecture diagram](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/aws/kubernetes/architecture.svg).

```diagram
title: QoD on Amazon EKS, with RDS for the catalogs, S3 for the DuckLake files and CloudWatch for telemetry
zones:
  vpc: {label: VPC, detail: 10.42.0.0/16}
  eks: {label: EKS cluster, detail: private subnets, in: vpc}
  sys: {label: System node group, detail: 2 x m6i.xlarge, in: eks}
  query: {label: Query node group, detail: "2 x r5d.2xlarge, tainted", in: eks}
nodes:
  clients: {label: SQL clients, detail: flightsql_allowed_cidrs, kind: client}
  op: {label: Operator, detail: operator_cidr, kind: person}
  api: {label: EKS API, detail: [public endpoint, operator_cidr only], kind: gateway}
  nlb: {label: Network Load Balancer, detail: [Service qod-client, keeps the client IP], kind: balancer, in: vpc}
  mgr: {label: QoD managers, detail: [2 replicas, HA], kind: service, accent: true, in: sys}
  pods: {label: Query pods, detail: [one DuckDB node each, spill on NVMe RAID0], kind: service, accent: true, in: query}
  otel: {label: OTel Collector, detail: DaemonSet on every node, kind: metrics, in: eks}
  rds: {label: RDS PostgreSQL 16, detail: [db.t3.medium, control plane and catalogs], kind: database, in: vpc}
  gw: {label: S3 gateway endpoints, detail: S3 and S3 Express, kind: gateway, in: vpc}
  s3: {label: S3 bucket, detail: [DuckLake Parquet files, or S3 Express One Zone], kind: bucket}
  cw: {label: CloudWatch, detail: [Logs, EMF metrics], kind: metrics}
edges:
  - "clients -> nlb: 31338, 9494 Flight SQL, Quack, TLS"
  - "nlb -> mgr"
  - "op -> api: 443 kubectl, port-forward 20900"
  - "op -.-> mgr: 20900 second NLB, when rest_ui_public"
  - "mgr -> pods: 8080 started through the API"
  - "mgr -> rds: 5432"
  - "pods -> rds: 5432"
  - "pods -> gw: Pod Identity, no keys"
  - gw -> s3
  - "otel -> cw: Pod Identity"
```

What the stack creates, with the defaults:

| Part | Resources and defaults |
|---|---|
| Network | VPC `10.42.0.0/16` (`vpc_cidr`), public subnets for the NLB and a NAT gateway, private subnets for the nodes and RDS, an S3 gateway endpoint. Service range `172.20.0.0/16` (`service_cidr`). |
| Cluster | EKS 1.35 (`kubernetes_version`), authentication mode API: the identity running Terraform gets `AmazonEKSClusterAdminPolicy`, and so do `cluster_admin_arns`. Amazon VPC CNI with network policy on, CoreDNS, the EBS CSI driver, the Pod Identity agent. |
| System node group | 2 x `m6i.xlarge` (`system_instance_type`, `system_node_count`): the managers, CoreDNS, the EBS CSI controller. |
| Query node group | 2 x `r5d.2xlarge` (`query_instance_type`, `query_node_count`), tainted `qod.starlake.ai/query=true:NoSchedule` and labelled `qod.starlake.ai/pool=query`. At boot, nodeadm builds a RAID0 from every instance-store NVMe disk and puts the kubelet, containerd and pod logs on it, so a query pod's spill lands on NVMe. The type must have instance store (`r5d`, `m5d`, `c5d`, `i4i`...). |
| Catalog | RDS PostgreSQL 16, `db.t3.medium` (`db_instance_class`, about 400 connections), accepting 5432 from the cluster security group only. QoD uses the RDS master user, which has `CREATEDB` through `rds_superuser`, not a true superuser. |
| DuckLake data | `standard`: an S3 bucket, data path `s3://<bucket>/qod`. `high_performance`: an S3 Express One Zone directory bucket (see [below](#high_performance-s3-express-one-zone)). |
| QoD | The QoD 0.16.1 Helm chart (`qod_version`), 2 managers in HA (`manager_replicas`), TLS on Flight SQL and Quack, the chart's and the module's NetworkPolicies. |
| Telemetry | `cloudwatch` (default): an OpenTelemetry Collector DaemonSet ships metrics and logs to CloudWatch. |

Security, as the stack sets it:

- **EKS API**: a private endpoint for the nodes, and a public endpoint for `operator_cidr` only. No `aws-auth` ConfigMap.
- **No keys**: three EKS Pod Identity roles, each trusting this cluster and its own namespace and service account only. QoD's role (the managers and the query pods share the `qod-quack-on-demand` service account) reaches the DuckLake bucket and nothing else. The collector's role writes to the QoD log groups only. The EBS CSI driver has its own.
- **Instance metadata**: IMDSv2 only, hop limit 1, so no pod reaches a node's role. Query pods run user SQL.
- **NetworkPolicies**: enforced by the Amazon VPC CNI network policy agent. The agent filters before kube-proxy's DNAT, so the managers reach the API server through the `kubernetes` Service ClusterIP on 443. Query pods also reach the Pod Identity agent, `169.254.170.23:80`. PostgreSQL egress is limited to the VPC.
- **Load balancer**: the in-tree AWS cloud provider creates an internet-facing NLB with instance targets (the `lb_annotations` default), which keeps the client IP for the NetworkPolicy, and turns `loadBalancerSourceRanges` into rules on the cluster security group. The default Classic LB would hide the client IP and drop every client.
- **Secrets**: the RDS password lives in Terraform state and in the `qod-postgres` Secret. Secrets are never outputs: the `*_command` outputs read them from the cluster.

## How to

### Prerequisites

- Terraform 1.5 or later for `single-node/`, 1.7 or later for `fleet/` (`terraform version`). The AWS provider is `hashicorp/aws ~> 5.0`.
- The AWS CLI, to check credentials, empty buckets and take snapshots. `jq` for the fleet loops below.
- AWS credentials from the environment, never in tfvars. Any one of:
  - `export AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... AWS_REGION=eu-west-3`
  - a named or SSO profile: `export AWS_PROFILE=...`, or set `aws_profile` in `terraform.tfvars`
  - check with `aws sts get-caller-identity`
- Permission to create VPCs, EC2 instances, EBS volumes, Elastic IPs, NAT gateways, RDS instances, S3 buckets, IAM users and access keys, and (fleet) load balancers.
- Room in your EC2 vCPU quota for the instances: with the fleet defaults, 3 x `m6i.xlarge`.
- An SSH key pair. A dedicated one keeps the deployment apart from your personal keys:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/qod-aws -N "" -C "qod-aws"
cat ~/.ssh/qod-aws.pub          # goes into ssh_public_key
curl -4 -s ifconfig.me ; echo   # your public IPv4: use it as <ip>/32 in operator_cidr
```

There is no API to enable on AWS. The default region is `eu-west-3`.

The EKS stack has prerequisites of its own: see [Deploy on Kubernetes (EKS)](#deploy-on-kubernetes-eks).

### Deploy a single node

1. Get the code and go to the stack:

   ```bash
   git clone https://github.com/starlake-ai/qod-deployment.git
   cd qod-deployment/terraform/aws/single-node
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars`. `operator_cidr`, `ssh_public_key` and `admin_password` are required. `admin_password` needs at least 12 characters and no default-like value: Terraform rejects it at plan, and the instance's preflight refuses it at boot. `qod_version` defaults to `0.14.2`.

   ```hcl
   region         = "eu-west-3"
   operator_cidr  = "203.0.113.10/32"            # your IPv4 /32: SSH in public mode
   ssh_public_key = "ssh-ed25519 AAAA... qod-aws"
   admin_password = "change-me-to-a-real-passphrase"   # 12+ characters, required

   flightsql_allowed_cidrs = ["203.0.113.10/32"] # FlightSQL is closed until you list ranges
   # rest_ui_public        = true                # REST/UI to operator_cidr; default: SSH tunnel only

   # Setup options (defaults shown):
   # ducklake_storage = "s3"        # or "local": EBS volume at /srv/qod-data
   # postgres_mode    = "managed"   # or "local": PostgreSQL container on 127.0.0.1
   # network_mode     = "public"    # or "private": no public IP, NAT egress
   # private_access_cidrs = []      # private mode: VPN or peered ranges (the VPC is always allowed)
   # data_volume_size_gb  = 100     # created when either local mode is on
   ```

   `operator_cidr` is required even in private mode, where it is not used. `terraform.tfvars` is gitignored.

3. Create the stack. RDS takes most of the time, about 5 to 10 minutes.

   ```bash
   terraform init
   terraform plan      # about 26 resources with the defaults
   terraform apply
   ```

4. Wait for cloud-init. The instance answers SSH before the bootstrap is done: Docker and the PostgreSQL client install, the data volume is formatted and mounted when a local mode needs it, then systemd pulls the image (about 1 GB) and starts it.

   ```bash
   IP=$(terraform output -raw manager_public_ip)    # private mode: manager_private_ip, from inside the VPC
   ssh -i ~/.ssh/qod-aws ubuntu@"$IP" 'sudo cloud-init status --wait'
   ```

5. Check the service:

   ```bash
   ssh -i ~/.ssh/qod-aws ubuntu@"$IP" 'sudo systemctl is-active quack-on-demand'          # active
   ssh -i ~/.ssh/qod-aws ubuntu@"$IP" 'curl -s http://127.0.0.1:20900/health; echo'
   ssh -i ~/.ssh/qod-aws ubuntu@"$IP" 'curl -s http://127.0.0.1:20900/ready; echo'
   ```

   With `postgres_mode = "local"`, also check `sudo systemctl is-active qod-postgres`. The image has no curl: run health checks on the host, as above.

6. Continue with [First use](#first-use). The endpoints are outputs:

   | Output | Meaning |
   |---|---|
   | `setup` | The three setup options, as applied |
   | `manager_public_ip` | Elastic IP; `null` in private mode |
   | `manager_private_ip` | VPC address; the client address in private mode |
   | `rest_ui_url` | `http://<ip>:20900`, REST and UI, plain HTTP |
   | `flightsql_endpoint` | `<ip>:31338`, FlightSQL, TLS |
   | `rds_host` | RDS endpoint; `null` with a local PostgreSQL |
   | `ducklake_bucket` | S3 bucket; `null` with local storage |
   | `data_volume_id` | EBS data volume; `null` when neither local mode is on |
   | `admin_password` | Sensitive: your tfvars value, echoed for scripts |

   The Elastic IP survives instance stop, start and replacement; only `terraform destroy` releases it. In private mode the private IP changes when the instance is replaced.

### Deploy a fleet

1. Go to the stack and write the tfvars:

   ```bash
   cd qod-deployment/terraform/aws/fleet
   cp terraform.tfvars.example terraform.tfvars
   ```

   ```hcl
   operator_cidr  = "203.0.113.4/32"              # SSH through the NLB to manager 0
   ssh_public_key = "ssh-ed25519 AAAA... qod-aws"
   admin_password = "change-me-to-a-real-passphrase"   # 12+ characters, required

   # Who reaches FlightSQL (31338) and DuckDB quack (9494). Empty = nobody.
   flightsql_allowed_cidrs = ["203.0.113.4/32"]

   # worker_count   = 3              # fleet VMs, each runs a worker
   # manager_count  = 2              # >= 2 and <= worker_count
   # instance_type  = "m6i.xlarge"
   # network_mode   = "public"       # or "private": internal NLB
   # rest_ui_public = false          # true: NLB port 20900 open to operator_cidr
   # qod_version    = "0.14.2"       # exact versions only
   ```

2. Create the stack:

   ```bash
   terraform init
   terraform apply
   ```

3. Wait for every VM through the SSH path. `ssh -J` does not pass `-i` to the jump host, so load the key into your agent first. In private mode the NLB is internal: run this from a host inside the VPC or behind a VPN or peering.

   ```bash
   ssh-add ~/.ssh/qod-aws
   LB=$(terraform output -raw lb_address)
   ssh ubuntu@"$LB" 'sudo cloud-init status --wait && systemctl is-active quack-on-demand qod-worker qod-haproxy'
   for ip in $(terraform output -json worker_ips | jq -r '.[]'); do
     ssh -J ubuntu@"$LB" ubuntu@"$ip" 'sudo cloud-init status --wait; systemctl is-active qod-worker qod-haproxy'
   done
   ```

   The first command lands on manager 0; `worker_ips` lists every VM, manager 0 included.

4. Check the fleet from manager 0, with the CLI inside the manager container. Log in as `admin` with `admin_password`:

   ```bash
   ssh -t ubuntu@"$LB" 'sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900'
   ssh -t ubuntu@"$LB" 'sudo docker exec -it qod-manager qod fleet servers'
   ```

   Every VM should be listed as reachable and approved. To use the CLI or the admin UI from your workstation instead, open the tunnel that the `rest_ui` output prints (`ssh -N -L 20900:localhost:20900 ubuntu@<lb_address>`, then `http://localhost:20900`), or set `rest_ui_public = true`.

5. Continue with [First use](#first-use), against a manager. The outputs:

   | Output | Meaning |
   |---|---|
   | `setup` | `network_mode`, `worker_count`, `manager_count` |
   | `lb_address` | NLB DNS name, the one address clients use |
   | `lb_internal`, `lb_client_ports` | Whether the NLB is internal; its client ports |
   | `flightsql_endpoint` | `<lb_address>:31338`, TLS |
   | `duckdb_endpoint` | `quack:<lb_address>`, port 9494 |
   | `rest_ui` | The NLB URL when `rest_ui_public`, else the SSH tunnel command |
   | `ssh_manager0` | `ssh ubuntu@<lb_address>` |
   | `manager_ips`, `worker_ips` | Private IPs, in VM order |
   | `pg_host`, `pg_port`, `ducklake_bucket` | RDS endpoint and S3 bucket |

### First use

A fresh install has no tenant. Until a tenant, a database and a pool exist, FlightSQL refuses connections with `missing tenant scope ... 'tenant' header required`. Create them with the CLI inside the manager container, which runs the same QoD version as the server. Log in as `admin` (or `admin@localhost.local`) with `admin_password`.

On the single node, SSH to the instance first; on the fleet, SSH to manager 0 (`ssh ubuntu@<lb_address>`).

```bash
sudo docker exec -it qod-manager qod login --url http://127.0.0.1:20900          # user admin, password = admin_password
sudo docker exec -it qod-manager qod tenant create acme --display-name Acme
sudo docker exec -it qod-manager qod database create --tenant acme --name lake   # creates database acme_lake
sudo docker exec -it qod-manager qod pool create --tenant acme --db acme_lake --pool bi --size 1 --dual 1
```

`--display-name` is required on `tenant create` in 0.14.2. Then query from your workstation over FlightSQL (TLS, self-signed by default). `qod login` needs the REST port:

```bash
# single node, public mode with rest_ui_public = true
qod login --url "$(terraform output -raw rest_ui_url)"
# single node, otherwise: tunnel both ports first
#   ssh -i ~/.ssh/qod-aws -f -N -L 20900:localhost:20900 -L 31338:localhost:31338 ubuntu@"$IP"
#   qod login --url http://localhost:20900
# fleet: through the tunnel from the rest_ui output, or the NLB with rest_ui_public = true
qod login --url http://localhost:20900

qod sql --tenant acme --pool bi --superuser "SELECT 42"
```

`qod sql` prompts for the SQL password, or reads `QOD_PASSWORD`. `qod login` stores the FlightSQL edge settings the manager reports. Behind the fleet tunnel, point the CLI at the load balancer with `QOD_HOST=$(terraform output -raw lb_address)` if it does not reach the edge; this has not been tested on AWS.

The admin credentials are for setup. For automation, create a personal access token with `qod auth pat create` (see the [CLI reference](../cli/reference.md)). For client settings (JDBC, ADBC, BI tools, the `tenant`, `pool` and `superuser` parameters), see [Authenticating](../connecting/authenticating.md) and [Clients](../connecting/clients.md). The admin UI generates ready connection strings on each pool's "Client connection" tab.

### Operate

**Logs.** The containers log to the journal by container name; the systemd units log under their own names. Run these on the instance (single node) or on the VM in question (fleet):

```bash
sudo journalctl CONTAINER_NAME=qod-manager -f
```

```bash
sudo journalctl -u quack-on-demand --no-pager | tail -40
```

On fleet VMs, also `sudo journalctl CONTAINER_NAME=qod-worker -f`, `sudo journalctl CONTAINER_NAME=qod-haproxy -f` and `sudo journalctl -u qod-worker`. On a single node with a local PostgreSQL, `sudo systemctl status qod-postgres`.

**Upgrade in place, single node.** Edit the version in the env file and restart; the unit pulls the new tag once:

```bash
sudo sed -i 's/^QOD_VERSION=.*/QOD_VERSION=<new>/' /etc/quack-on-demand.env
sudo systemctl restart quack-on-demand
```

**Upgrade in place, fleet.** One VM at a time, managers one after the other so one always stays up: set `QOD_VERSION=<new>` in `/etc/qod/worker.env` and, on managers, in `/etc/quack-on-demand.env`, then `sudo systemctl restart qod-worker` (and `sudo systemctl restart quack-on-demand` on managers).

In both stacks, set the same `qod_version` in `terraform.tfvars` afterwards. Changing `qod_version` in Terraform changes the user data, and any user data change replaces the instance (`user_data_replace_on_change`): on the fleet, every VM at once. Read the [upgrade notes](../upgrading/to-0-11.md) before a version jump.

**Rebuild.** Changing `qod_version`, `ssh_public_key` or the cloud-init template replaces the instance on the next `apply`. To rebuild on purpose:

```bash
terraform apply -replace=module.instance.aws_instance.manager      # single node
terraform apply -replace='module.vms.aws_instance.vm[2]'           # fleet, VM 2
```

On a single node, the Elastic IP and the EBS data volume stay. The first-boot marker lives on the data volume when there is one, so a replacement does not re-run the first-boot seeding. A fleet VM keeps its fixed private IP. Rebuilding manager 0 cuts the SSH path until it is back.

**Scale the fleet.** Raise `worker_count` and apply: the new VMs boot, join through their HAProxy and get nodes. Lowering it destroys the highest-numbered VMs without draining them: their nodes are reassigned after the fleet heartbeat timeout and the sessions on them fail. Drain a server first with `qod fleet drain` if that matters. Changing `manager_count` changes every VM's HAProxy backend list, so every VM is replaced: plan it as a full restart.

**Back up local data, single node.** In the local modes nothing backs up the EBS volume. Snapshot it:

```bash
aws ec2 create-snapshot --volume-id "$(terraform output -raw data_volume_id)"
```

With RDS, `db_skip_final_snapshot` defaults to `true`; set it to `false` to keep a final snapshot at destroy.

### Tear down

Neither stack enables deletion protection on RDS or the load balancer. Before `terraform destroy`:

1. Empty the S3 bucket. It is not `force_destroy`, and the destroy stops on `BucketNotEmpty` otherwise. With `s3_access_logging = true`, empty the logs bucket too.

   ```bash
   aws s3 rm "s3://$(terraform output -raw ducklake_bucket)" --recursive
   ```

2. Snapshot what you want to keep. RDS is dropped with no final snapshot by default (`db_skip_final_snapshot = true`). On a single node, the EBS data volume (local DuckLake data, local PostgreSQL) is destroyed with no snapshot.

3. Destroy:

   ```bash
   terraform destroy
   ```

### Deploy on Kubernetes (EKS)

The stack is [`terraform/aws/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/aws/kubernetes); its [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/aws/kubernetes/README.md) lists every variable and output.

#### EKS prerequisites

- Terraform 1.12 or later and kubectl.
- The AWS CLI v2 on `PATH`: the Terraform kubernetes and helm providers, and kubectl, authenticate with `aws eks get-token`. Credentials come from the environment or `aws_profile`, as for the other stacks.
- Permission to create VPC, EKS, EC2, RDS, S3, IAM and CloudWatch Logs resources.
- Quotas in the region: "Running On-Demand Standard instances" of at least 24 vCPU with the defaults (2 x `m6i.xlarge`, 2 x `r5d.2xlarge`), and one Elastic IP for the NAT gateway.
- One stack per `name_prefix` in an account. The IAM role names derive from it and IAM is global, so two stacks with the same prefix collide even in different regions. The single-node and fleet stacks default to the same prefix, `qod`: give each stack its own.

#### Configure and apply

1. Go to the stack and write the tfvars:

   ```bash
   cd qod-deployment/terraform/aws/kubernetes
   cp terraform.tfvars.example terraform.tfvars
   ```

   ```hcl
   region      = "eu-west-3"
   name_prefix = "qod"

   # The only public range that reaches the EKS API (Terraform, kubectl),
   # and 20900 with rest_ui_public.
   operator_cidr = "203.0.113.4/32"

   # Who reaches Flight SQL (31338) and Quack (9494) through the NLB.
   # Empty: no load balancer at all.
   flightsql_allowed_cidrs = ["198.51.100.0/24"]

   # Query nodes: an instance-store ("d") type, NVMe RAID0 under the kubelet.
   query_instance_type = "r5d.2xlarge"
   query_node_count    = 2

   object_storage_tier   = "standard"     # or "high_performance": S3 Express One Zone
   telemetry_destination = "cloudwatch"   # or "in_cluster", "otlp", "remote_write", "none"

   # cluster_admin_arns = ["arn:aws:iam::111122223333:role/platform-admin"]
   ```

   | Variable | Default | What it does |
   |---|---|---|
   | `operator_cidr` | required | The only public range that reaches the EKS API endpoint (and 20900 with `rest_ui_public`). Run Terraform from it. |
   | `flightsql_allowed_cidrs` | `[]` | Who reaches 31338 and 9494 through the NLB. Empty: no load balancer, nobody. |
   | `name_prefix` | `qod` | Prefix of every name; the cluster name. |
   | `kubernetes_version` | `1.35` | EKS version. |
   | `vpc_cidr` / `service_cidr` | `10.42.0.0/16` / `172.20.0.0/16` | Must not overlap. |
   | `system_instance_type` / `system_node_count` | `m6i.xlarge` / `2` | Managers, CoreDNS, the EBS CSI controller. |
   | `query_instance_type` / `query_node_count` | `r5d.2xlarge` / `2` | Query nodes; an instance-store type. |
   | `object_storage_tier` | `standard` | `high_performance`: S3 Express One Zone. |
   | `express_subnet_index` | `0` | Which private subnet's AZ holds the directory bucket and the query nodes. |
   | `bucket_force_destroy` | `false` | Let destroy delete a bucket that still holds DuckLake files. |
   | `db_instance_class` | `db.t3.medium` | RDS class. |
   | `db_skip_final_snapshot` | `true` | `false` keeps a final RDS snapshot at destroy. |
   | `qod_version` | `0.16.1` | QoD chart and images. |
   | `manager_replicas` | `2` | Managers in HA mode. |
   | `admin_password` | empty | Empty: generated; read it with `admin_password_command`. |
   | `rest_ui_public` | `false` | Opens 20900 to `operator_cidr` through a second NLB. |
   | `telemetry_destination` | `cloudwatch` | `in_cluster`, `otlp`, `remote_write` or `none`. |
   | `cloudwatch_retention_days` | `30` | Retention of the QoD log groups. |
   | `cluster_admin_arns` | `[]` | More cluster admins, besides the identity running Terraform. |
   | `tls_mode` | `self-signed` | `provided` with `tls_cert_pem` and `tls_key_pem`. |

2. Create the stack. It takes about 20 minutes.

   ```bash
   terraform init
   terraform apply
   ```

   If the first apply fails in the kubernetes or helm resources (the cluster's endpoint does not exist yet when Terraform plans them), create the cluster and what QoD needs on it first, then apply everything:

   ```bash
   terraform apply \
     -target=aws_eks_node_group.system -target=aws_eks_node_group.query \
     -target=aws_eks_addon.coredns -target=aws_eks_addon.ebs_csi \
     -target=aws_eks_access_policy_association.admin
   terraform apply
   ```

   Changing `service_cidr` or `name_prefix` later replaces the cluster while the kubernetes and helm providers still point at the old one: `terraform destroy` first, then apply with the new values.

With the defaults in eu-west-3 the stack costs about USD 2.10 an hour (about 1,500 a month) before data transfer, S3 and CloudWatch usage, per the stack's README. The query nodes are the bulk of it: size `query_node_count` to your pools.

#### First use on EKS

Write a kubeconfig to its own file in the stack directory (gitignored), never to `~/.kube/config`, and read the admin password from its Secret:

```bash
eval "$(terraform output -raw kubeconfig_command)"
export KUBECONFIG=$PWD/$(terraform output -raw cluster_name).kubeconfig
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

**Flight SQL.** The manager image has no ADBC driver, so `qod sql` runs on your machine. Log in through the port-forward; `qod sql` then reaches the NLB, `lb_address`, from an address in `flightsql_allowed_cidrs`. The NLB takes 1 to 2 minutes to resolve and pass its health checks after the first apply.

```bash
eval "$(terraform output -raw admin_ui_command)" &       # port-forward 20900
sleep 3
qod login --url http://127.0.0.1:20900 --password-stdin <<< "$ADMIN_PASSWORD"
echo "$ADMIN_PASSWORD" | qod sql --tenant acme --pool bi --superuser "SELECT 42"
kill %1
```

**DuckDB** connects through the NLB on 9494 and pins the self-signed certificate:

```bash
terraform output -raw lb_address
terraform output -raw tls_cert_pem | openssl x509 -noout -fingerprint -sha256 | cut -d= -f2
```

```sql
ATTACH 'quack:<lb_address>:9494' AS qod (TYPE quack,
  TOKEN 'tenant=acme&pool=bi&user=admin&password=<password>&superuser=true',
  SSL_FINGERPRINT '<fingerprint>');
```

**Pin pools to the query nodes.** A pool runs its query pods anywhere, the system nodes included, until its cohort carries a placement. The `query_pool_placement` output is the placement of the query node group:

```bash
terraform output -raw query_pool_placement      # the placement block
kubectl -n qod exec "$POD" -- qod manifest export > manifest.yaml
# under the pool, add:
#   cohorts:
#     - placement: <the block above>
#       distribution: { writeonly: 0, readonly: 0, dual: 1 }
kubectl -n qod exec -i "$POD" -- qod manifest import - < manifest.yaml
```

**Warm queries.** QoD 0.16.1 opens every query node with DuckDB's external file cache off, so a query pod reads the Parquet files from S3 again on every query. Only a superuser can turn the cache on, per pool, through its initSql; see [Warm queries on GCS](./deploy-cloud-gcp.md#warm-queries-on-gcs) for the command and the trade-off.

#### `high_performance`: S3 Express One Zone

`object_storage_tier = "high_performance"` replaces the bucket with an S3 Express One Zone directory bucket, `<name>-ducklake-<suffix>--<az-id>--x-s3`, in the AZ of the private subnet `express_subnet_index`, and pins the query node group to that subnet. Managers stay in both AZs. The stack sets what S3 Express needs:

- the zonal endpoint, `s3express-<az-id>.<region>.amazonaws.com`, with virtual-host style URLs (`url_style = "vhost"`): path style fails, since the endpoint has no DNS name without the bucket prefix;
- a DuckLake data path ending in `/`, `s3://<bucket>/qod/`: a directory bucket only lists prefixes that end in `/`;
- a gateway VPC endpoint for S3 Express on the private route tables, so that traffic skips the NAT gateway;
- a QoD role that may only call `s3express:CreateSession` on that bucket, which authorizes every zonal operation.

Caveats:

- **Globs in user SQL.** In a glob, the text before the first wildcard must end in `/`. `s3://b/dir/*.parquet` and `s3://b/dir/**/*.parquet` work; `s3://b/dir/part_*.parquet` and `s3://b/t*/x.parquet` fail with `400 InvalidRequest`. DuckLake itself never sends such a prefix.
- **One AZ.** The data lives in one AZ and is not replicated: losing the AZ loses access. Pods outside the AZ work but pay cross-AZ latency and transfer, hence the pinned query nodes.
- **AZ support.** S3 Express One Zone is offered in some AZs only. If the bucket fails to create, try `express_subnet_index = 1`.
- **Price.** Storage costs several times S3 Standard per GB; requests cost less. Size the tier to the hot working set.

#### Telemetry: CloudWatch

With `telemetry_destination = "cloudwatch"` (the default), the collector DaemonSet ships QoD's metrics as CloudWatch embedded metric format, namespace `QoD` (`cloudwatch_metrics_namespace`), and the QoD pods' logs to CloudWatch Logs, log group `/qod/<name_prefix>`, one stream per pod. The stack creates both log groups, `/qod/<name_prefix>` and `/qod/<name_prefix>/metrics`, with `cloudwatch_retention_days`, so destroy removes them. The collector signs with its own Pod Identity role, which may only create log streams and put log events in those two groups.

```bash
terraform output telemetry_console_url     # CloudWatch console links: logs and metrics
```

CloudWatch bills log ingestion per GB, and every metric and dimension set as a custom metric. The module sends an allow-list of series only (QoD's series by tenant, pool and manager; the QoD pods' CPU and memory) and drops the rest in the collector: see the module [README, "Telemetry"](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/modules/qod-kubernetes/README.md#telemetry). Metrics already sent stay in CloudWatch after destroy (AWS keeps them up to 15 months and offers no delete); they stop costing once no new data points arrive.

With `in_cluster`, Prometheus, Loki and Grafana run in the cluster on gp3 volumes: `$(terraform output -raw grafana_command)`, then `http://127.0.0.1:3000`, user `admin`, password from `grafana_password_command`. For the QoD metrics themselves, see [Observability](./observability.md).

#### Tear down the EKS stack

```bash
terraform destroy
```

The module's LoadBalancer Services go first, and their NLBs with them, then the cluster, RDS and the network. Before you run it:

- A bucket that still holds DuckLake files makes the destroy fail, unless `bucket_force_destroy = true`. Empty it first, or set the variable and apply.
- RDS keeps a final snapshot only with `db_skip_final_snapshot = false`.

### Status

What has been validated on AWS, as of 2026-11-25:

| Item | Single node | Fleet |
|---|---|---|
| `terraform test` against mock providers | 9 runs: default setup, closed FlightSQL and REST by default, allow-lists open only the listed ranges, IMDSv2 required, default admin password refused, local modes drop RDS and the bucket, private mode uses the private subnet, the removed `nvme` storage value and the old run-jar version modes are refused | 9 runs: topology, network modes, listeners, plan-time guards |
| cloud-init render checks | s3/managed and local/local renders pass `bash -n`; the preflight refuses `admin` | manager and worker-only renders pass `bash -n` and shellcheck |
| Real `terraform apply` of the current stack | not run | not run |
| NLB health checks, joins through HAProxy, HA failover between managers | n/a | not proven |
| IMDS lockdown (Ubuntu 22.04 single node, 24.04 fleet) | not proven | not proven |
| First-use sequence above | checked on a GCP single node with QoD 0.14.2, not on AWS | not run |
| Data path of a new database | not checked on AWS | not checked |

Treat the single-node and fleet stacks as unverified on AWS until a real apply has been run end to end.

The EKS stack, as of 2026-12-02. `terraform test` runs against mocked providers. The stack's live test, `tests/smoke.sh`, creates the whole stack in an account, runs its checks, destroys it and checks that nothing is left. It passed in eu-west-3 once per tier:

| Item | `standard` | `high_performance` |
|---|---|---|
| Apply, then a second plan with no changes | passed | passed |
| Managers ready, their API egress narrowed to the `kubernetes` ClusterIP on 443 | passed | passed |
| NLB with the client IP: Flight SQL creates and counts a table, DuckDB over Quack with TLS | passed | passed |
| Query node group: label, taint, NVMe RAID0 under the kubelet; a gp3 volume through the EBS CSI driver | passed | passed |
| Pool placed on the query nodes with `query_pool_placement`, query pods signing with Pod Identity, no S3 key anywhere | passed | passed, query nodes in the directory bucket's AZ |
| A DuckLake write lands in the bucket | S3 bucket | S3 Express One Zone directory bucket |
| CloudWatch logs and metrics | found | found |
| Loss of a manager, allow-list refusal, Pod Security dry run of `restricted` | passed (the managers miss only `seccompProfile`) | passed |
| Teardown: no cluster, VPC, RDS, bucket, log group, IAM role, launch template, volume or Elastic IP left | passed | passed |
