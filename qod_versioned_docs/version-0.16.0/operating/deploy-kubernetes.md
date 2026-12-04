---
id: deploy-kubernetes
title: Kubernetes deployment
description: "Deploy QoD on Kubernetes: the manager as a pod that spawns DuckDB node pods on demand, per pool, with highly available managers."
keywords: ["duckdb kubernetes", "k8s", "helm", "deployment", "pods"]
---

## When to use

Use the Kubernetes backend when you need multi-node, production-grade deployments. In this mode the manager process runs as a single pod inside your cluster and spawns Quack node pods on demand via the Kubernetes API. Each pool's nodes are independent pods, so they scale and fail independently of the manager.

For single-machine development and testing, use the local backend (`runtimeType=local`) instead.

If you have several servers but no Kubernetes cluster, the [fleet runtime](deploy-fleet.md) (`runtimeType=fleet`) runs one node per server, joined with `qod fleet join`, with the same pools, routing and HA support.

## Install with Terraform

The [`starlake-ai/qod-deployment`](https://github.com/starlake-ai/qod-deployment) repository installs QoD on Kubernetes with one `terraform apply`, secured by default and with telemetry. Every Kubernetes stack there uses the same module, [`terraform/modules/qod-kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/modules/qod-kubernetes). It installs the [Helm chart](#helm-chart) with two managers in HA, TLS on Flight SQL and Quack, the client load balancer, per-port NetworkPolicies and an OpenTelemetry Collector that ships metrics and logs to the cluster or to a cloud backend. It creates nothing outside the cluster: the calling stack brings PostgreSQL, the object store and any cloud identity. See its [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/modules/qod-kubernetes/README.md) and its [architecture diagram](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/modules/qod-kubernetes/architecture.svg).

```diagram
title: The qod-kubernetes module, on any Kubernetes cluster
zones:
  k8s: {label: Kubernetes cluster, detail: "EKS, GKE, AKS, OVH MKS, k3s or your own"}
  ns: {label: QoD namespace, in: k8s}
nodes:
  clients: {label: SQL clients, detail: Flight SQL and Quack clients, kind: client}
  op: {label: Operator, detail: kubectl and the REST UI, kind: person}
  api: {label: Kubernetes API, detail: 443 or 6443, kind: gateway, in: k8s}
  lb: {label: qod-client Service, detail: [LoadBalancer or NodePort], kind: balancer, in: ns}
  mgr: {label: QoD managers, detail: [Helm release qod, 2 replicas, HA], kind: service, accent: true, in: ns}
  pods: {label: Query pods, detail: [one DuckDB node each, started by the managers], kind: service, accent: true, in: ns}
  otel: {label: OTel Collector, detail: [DaemonSet on every node, metrics and logs], kind: metrics, in: k8s}
  pg: {label: PostgreSQL, detail: [control plane and catalogs, brought by the stack], kind: database}
  obj: {label: Object store, detail: ["S3, GCS or Azure Blob", brought by the stack], kind: bucket}
  dest: {label: Telemetry destination, detail: ["in_cluster, otlp, remote_write", "cloudwatch, google_cloud,", "azure_monitor or ovh"], kind: metrics}
edges:
  - "clients -> lb: 31338, 9494 Flight SQL, Quack, TLS"
  - "lb -> mgr"
  - "op -> api: kubectl, port-forward 20900"
  - "mgr -> api: creates the query pods"
  - "mgr -> pods: 8080"
  - "mgr -> pg: 5432"
  - "pods -> pg: 5432"
  - "pods -> obj: DuckLake Parquet files"
  - "otel -> dest: telemetry_destination"
```

| Where | Stack | What it adds around QoD | Guide |
|---|---|---|---|
| Your own cluster or k3s | [`terraform/onprem/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/onprem/kubernetes) | CloudNativePG and SeaweedFS in the cluster, or your own PostgreSQL and S3 store; Prometheus, Loki and Grafana in the cluster | its [README](https://github.com/starlake-ai/qod-deployment/blob/main/terraform/onprem/kubernetes/README.md) |
| AWS | [`terraform/aws/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/aws/kubernetes) | EKS, RDS, S3 or S3 Express One Zone, Pod Identity, CloudWatch | [AWS: Kubernetes (EKS)](./deploy-cloud-aws.md#kubernetes-eks) |
| Google Cloud | [`terraform/gcp/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/gcp/kubernetes) | GKE, Cloud SQL, GCS with an optional Anywhere Cache, Cloud Monitoring and Cloud Logging | [Google Cloud: Kubernetes (GKE)](./deploy-cloud-gcp.md#kubernetes-gke) |
| Azure | [`terraform/azure/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/azure/kubernetes) | AKS, Flexible Server, Blob Storage with Workload Identity, Azure Monitor and Application Insights | [Azure: Kubernetes (AKS)](./deploy-cloud-azure.md#kubernetes-aks) |
| OVHcloud | [`terraform/ovhcloud/kubernetes`](https://github.com/starlake-ai/qod-deployment/tree/main/terraform/ovhcloud/kubernetes) | Managed Kubernetes (MKS), managed PostgreSQL, Object Storage, Prometheus and Grafana, Logs Data Platform | [OVHcloud: Kubernetes (MKS)](./deploy-cloud-ovhcloud.md#kubernetes-mks) |

The on-prem stack also runs on a managed cluster you already have: its live test passed on fresh AKS, EKS, GKE and OVH MKS clusters, and its README lists what each one needs.

The on-prem stack, with its defaults: PostgreSQL, the S3 store and the telemetry backends all run in the cluster, and `postgres_mode` or `object_store_mode` set to `external` swaps either one for yours.

```diagram
title: QoD on k3s or your own Kubernetes cluster, with the on-prem stack's defaults
zones:
  k8s: {label: k3s or Kubernetes cluster}
  qod: {label: Namespace qod, in: k8s}
  data: {label: Namespace qod-data, in: k8s}
  tel: {label: Namespace qod-telemetry, in: k8s}
nodes:
  clients: {label: SQL clients, kind: client}
  op: {label: Operator, kind: person}
  lb: {label: LB qod-client, detail: [k3s ServiceLB or MetalLB], kind: balancer, in: qod}
  mgr: {label: QoD managers, detail: [2 by default, HA], kind: service, accent: true, in: qod}
  pods: {label: Query pods, detail: [2 CPU, 8Gi by default], kind: service, accent: true, in: qod}
  pg: {label: PostgreSQL 16, detail: [CloudNativePG, postgres_mode = bundled], kind: database, in: data}
  s3: {label: SeaweedFS S3, detail: [object_store_mode = bundled, fast volumes with high_performance], kind: bucket, in: data}
  otel: {label: OTel Collector, detail: [DaemonSet, scrapes /metrics on 20900], kind: metrics, in: tel}
  prom: {label: Prometheus and Loki, detail: [9090 metrics, 3100 logs], kind: metrics, in: tel}
  graf: {label: Grafana, detail: [QoD dashboard, port-forward 3000], kind: metrics, in: tel}
edges:
  - "clients -> lb: 31338, 9494 Flight SQL, Quack, TLS"
  - "lb -> mgr"
  - "op -.-> mgr: 20900 REST UI, port-forward or rest_ui_public"
  - "mgr -> pods: 8080 started through the Kubernetes API"
  - "mgr -> pg: 5432"
  - "pods -> pg: 5432"
  - "pods -> s3: 8333"
  - "otel -> prom: telemetry_destination = in_cluster"
  - "graf -> prom"
```

## Configure the backend

Set `quack-on-demand.runtimeType=kubernetes` (or `QOD_RUNTIME_TYPE=kubernetes`) to activate the Kubernetes backend. All `k8s.*` keys are overridable via environment variables.

| Key | Env var | Default | Description |
|-----|---------|---------|-------------|
| `k8s.namespace` | `QOD_K8S_NAMESPACE` | `default` | Kubernetes namespace where node pods and services are created. |
| `k8s.image` | `QOD_K8S_IMAGE` | `starlakeai/quack-on-demand-node:latest-snapshot` | Container image used for Quack node pods. |
| `k8s.serviceAccount` | `QOD_K8S_SERVICE_ACCOUNT` | (unset) | Service account name injected into node pods. Omit to use the namespace default. |
| `k8s.serviceType` | `QOD_K8S_SERVICE_TYPE` | `ClusterIP` | Kubernetes Service type for per-node Services. |
| `k8s.quackPort` | `QOD_K8S_QUACK_PORT` | `8080` | Port the Quack HTTP server listens on inside each node pod. |
| `k8s.startupTimeoutSec` | `QOD_K8S_STARTUP_TIMEOUT_SEC` | `120` | Seconds the manager waits for a new node pod to reach Running phase before aborting. |
| `k8s.podLabel` | `QOD_K8S_POD_LABEL` | `managed-by=quack-on-demand` | Label (`key=value`) applied to every manager-owned pod and Service, used for discovery. |

See [/reference/configuration](/qod/reference/configuration) for the full list of configuration keys.

## How nodes run

The manager creates one Pod and one Service per node. The Service selector pins to a single pod by `quack-node-id` so traffic never fans out across multiple pods.

Every pod receives the following labels:

| Label | Purpose |
|-------|---------|
| `managed-by` | Matches the `podLabel` value (default `quack-on-demand`); scopes discovery to manager-owned pods. |
| `quack-tenant` | Tenant identifier for the pool this node belongs to. |
| `quack-tenant-db` | Tenant-database identifier. |
| `quack-pool` | Pool name. |
| `quack-role` | Node role: `WriteOnly`, `ReadOnly`, or `Dual`. |
| `quack-node-id` | Unique node identifier; used as the pod name and the Service name. |
| `quack-max-concurrent` | Maximum concurrent queries this node accepts. |

Each pod runs `qod-node`, QoD's own executable on the official DuckDB library: the node image (`deploy/docker/quack-node`) ships it with its `libduckdb` under `/opt/qod-node` and carries no DuckDB CLI. The image must match the manager's release: nodes speak this release's node protocol, the image build fails on a binary of another protocol, and a pod running an earlier image refuses every handle, the health probe's included, so it stays unhealthy and is never routed to. After upgrading the manager, pull this release's node image and restart every node.

A node pod has a read-only root filesystem, so it cannot `INSTALL` an extension at run time. The node image pre-installs every extension a node loads: `avro`, `aws`, `azure`, `ducklake`, `httpfs`, `iceberg`, `mysql`, `postgres` and `quack`, so `iceberg_rest` and `mysql` sources attach with no outbound network. An extension outside that list needs a node image of your own that installs it.

A node pod deleted on its own (`kubectl delete pod`, an eviction, a Kubernetes node drain) comes back: the manager's reconcile loop starts it again and patches the Service the pod left behind. A respawn that keeps failing is logged at ERROR, once while it repeats, and retried on every pass; it holds back neither the other pools nor the manager's boot.

Node pods do not mount the service account's API token, and a pod template cannot turn it back on. Tokens projected for IRSA or workload identity are separate mounts and stay.

## Node secrets volume

No secret reaches a node pod as an environment variable or a `secretKeyRef`: a node user with SQL could read its own process environment back. Every Secret below is delivered as files of one read-only projected volume, `qod-node-secrets` (mode 0400, mounted at `/var/run/qod-secrets`, the pod's `QOD_SECRETS_DIR`), and kubelet will not start a pod whose volume references a missing Secret, so the manager creates them all before the pod.

- **Per-pod token Secret** `qod-token-${nodeId}`: the bearer the manager presents on calls to that pod, the node's authorization key `QOD_NODE_AUTHZ_KEY` (see [Node keys and verdict calls](#node-keys-and-verdict-calls)) and a fresh init nonce on every write, `QOD_INIT_NONCE`. The node's id is not a secret: it reaches the pod as the plain environment variable `QOD_NODE_ID`. On manager restart, the `discoverExisting` pass lists all pods matching the `podLabel`, reconstructs the in-memory node registry from their labels and reads each token Secret back, so adopted pods keep serving without a forced pool respawn. The token Secret is deleted alongside the pod on stop.
- **Per-pool init Secret** `qod-fedsql--${tenant}--${tenantDb}--${pool}` (see [Per-pool Secret names](#per-pool-secret-names)): the pool's resolved federation SQL and the database's and pool's own `initSql`, each under a key that records whether a superuser or a tenant admin wrote it, so a pod started for a trusted text never reads a later untrusted one as trusted. Rotation is "update the Secret, restart the pods".
- **Per-pool node credentials Secret** `qod-nodeenv--${tenant}--${tenantDb}--${pool}` (see [Per-pool Secret names](#per-pool-secret-names)): the sensitive `metastore` values, the control-plane password and the `encryptionKey` of an encrypted DuckDB file database (see [Encryption at rest](encryption.md)), plus the manager's own object-store credentials below. The control-plane password travels this way deliberately, not only the encryption key: it opens the catalog holding an encrypted DuckLake database's per-file keys, so protecting one without the other would achieve nothing.
- **Per-pod object-store Secret** `qod-store-${nodeId}`, when the database carries its own `objectStore` settings.

### Per-pool Secret names

A per-pool Secret's name writes the tenant, database and pool names as a node id does: lowercase, with `_` written `-` (tenant `acme`, database `acme_sales`, pool `bi` give `qod-fedsql--acme--acme-sales--bi`). When the pool's first node id is not of that plain form `quack--<tenant>--<db>--<pool>--1` (it is longer than 63 characters, or a name holds something a new create would refuse, as a branch's pool does), the Secret is named after that id instead, without its trailing `-1`: `qod-fedsql--<id>` and `qod-nodeenv--<id>`, `<id>` ending in a 16-character hash.

The per-pool Secrets are garbage-collected when the last pod of the pool stops. The mounted files stay readable inside the pod by a principal with unrestricted SQL (a superuser), so give `postgres.user` a dedicated non-superuser role (the chart requires it and has no default).

## Node keys and verdict calls

Before every statement it sends a node, the manager installs a session handle naming the principal, signed with that node's own key; the node refuses any statement on a connection with no current principal, and judges every statement of a user who is not a superuser on the plan DuckDB bound, asking the replica that minted the handle for a verdict. Two consequences for a Kubernetes deployment:

- **Node keys.** Each node's key derives from one node-key secret: `QOD_NODE_KEY_SECRET` (at least 32 characters, else boot refuses) when set, else a value the first boot generates and stores in the control-plane database (`qodstate_node_authz`), shared by every replica. Under HA set it the same on every replica, or leave it unset on all. Changing it, or deleting the stored row, means restarting every node. Unless it is set, whoever can read the control-plane database (backups, dumps, read replicas) can mint a handle for any principal: protect that database accordingly, or pin `QOD_NODE_KEY_SECRET` from an external secret store.
- **Nodes call the manager back.** Each handle carries the URL of the replica that minted it (`QOD_INTERNAL_URL`), which defaults to `http://<QOD_POD_IP>:20901`: the manager's verdict listener, on the REST port plus one (`QOD_INTERNAL_PORT`). An explicit `QOD_INTERNAL_URL` naming the REST port is refused at boot. The Helm chart sets `QOD_POD_IP` from the downward API (`status.podIP`) and `QOD_INTERNAL_PORT` to `20901`, and refuses `env.QOD_POD_IP`, `env.QOD_INTERNAL_PORT` and, at any replica count, `env.QOD_INTERNAL_URL`, since each replica names itself through its pod IP and one shared URL would send every verdict call to a single replica. A hand-written manifest must set `QOD_POD_IP` from `status.podIP`, or `QOD_INTERNAL_URL`: the manager refuses to boot on Kubernetes with a loopback decide URL. Boot prints `node decide URL: <url>`. With `networkPolicy.enabled`, the chart's policies let node pods reach the manager pods on TCP 20901 whatever `networkPolicy.ingressFrom` says, in the release namespace only.

## Object-store credentials

The manager forwards object-store credentials from its own environment into every spawned node pod, as files of the node credentials Secret above. They sign only each database's own data path: the node's S3 secret is scoped to that path (and its branches), so a read of any other bucket finds no secret. Users who load their own files register S3 keys of their own (`qod profile s3 add`), and superusers do the same or create a scoped secret.

The following variables are forwarded when present on the manager pod:

**S3-compatible (AWS S3, MinIO, SeaweedFS, R2, etc.)**

| Variable | Purpose |
|----------|---------|
| `QOD_S3_ENDPOINT` | S3 endpoint URL. |
| `QOD_S3_ACCESS_KEY_ID` | Access key. |
| `QOD_S3_SECRET_ACCESS_KEY` | Secret key. |
| `QOD_S3_REGION` | Region name. |
| `QOD_S3_URL_STYLE` | `path` or `vhost`. |
| `QOD_S3_USE_SSL` | `true` or `false`. |

**Azure Blob Storage**

| Variable | Purpose |
|----------|---------|
| `QOD_AZURE_CONNECTION_STRING` | Azure Storage connection string. Wins over the credential chain. |
| `QOD_AZURE_CREDENTIAL_CHAIN` | Sign with the pod's own Azure identity instead of a key: the azure extension's chain, `;`-separated `cli`, `managed_identity`, `workload_identity`, `env`, `default`. Empty means `workload_identity` once the chain is on. See [Azure Blob with Workload Identity](#azure-blob-with-workload-identity). |
| `QOD_AZURE_ACCOUNT_NAME` | Storage account the chain signs for (3 to 24 lowercase letters or digits). Setting it turns the chain on too. Required when a data path names no account (`az://<container>/`). |

**Google Cloud Storage**

| Variable | Purpose |
|----------|---------|
| `QOD_GCS_KEY_ID` | GCS HMAC key ID. |
| `QOD_GCS_SECRET` | GCS HMAC secret. |

Variables that are already set explicitly in `defaultMetastore` (via pool or global configuration) are not overridden by forwarding.

## Helm chart

A Helm chart is provided at `deploy/charts/quack-on-demand/`. It deploys the manager pod, three Services (REST/UI on port 20900, FlightSQL on port 31338, and the native Quack front door on port 9494 when `quack.enabled` is true), and the RBAC Role + RoleBinding that lets the manager call the Kubernetes API to create, watch, and delete node pods and services within its own namespace.

Top-level keys in `values.yaml`:

| Key | Description |
|-----|-------------|
| `image` | Manager container image repository, tag, and pull policy. |
| `replicaCount` | Number of manager replicas; above `1` turns on HA (active-active replicas with a Postgres advisory-lock leader). |
| `nameOverride` / `fullnameOverride` | Override rendered resource names. |
| `serviceAccount` | Service account creation and annotations for the manager pod. |
| `rbac` | Controls creation of the Role and RoleBinding for Kubernetes API access. |
| `podAnnotations` / `podLabels` | Extra annotations and labels on the manager pod. |
| `podSecurityContext` / `securityContext` | Pod- and container-level security contexts. |
| `resources` | CPU and memory requests/limits for the manager container. Node pods are sized per pool via `pool/setResources`; see [Pools and cohorts](/qod/operating/pools-cohorts). |
| `nodeSelector` / `tolerations` / `affinity` | Manager pod scheduling constraints. |
| `priorityClassName` | Priority class for the manager pod. |
| `drainTimeoutSec` | Seconds the manager waits for in-flight statements before shutting down (default 60); the pod's `terminationGracePeriodSeconds` is derived as this plus 15. |
| `service` | Services for the REST/UI listener (`rest`), the FlightSQL edge (`flightsql`) and the native Quack front door (`quack`, port 9494), each with `type`, `port`, and `annotations`. |
| `quack` | The native Quack front door DuckDB clients `ATTACH` to: `enabled` (default `true`) and `tls.enabled` (default `false`; the DuckDB client only speaks plain HTTP to loopback hosts, so enable TLS or front the port with an Ingress before exposing it). With `replicaCount > 1` the balancer in front must be session-sticky. See [DuckDB (native Quack)](/qod/connecting/duckdb). |
| `ingress` | Ingress for the REST/UI; FlightSQL (gRPC) is not covered here. The default `path: /` exposes the whole manager port; to publish only the REST data edge, route `path: /data/` with `pathType: Prefix`. |
| `dataEdge` | `dataEdge.enabled` (default `false`, `QOD_DATA_EDGE_ENABLED`) serves the read-only [REST data edge](../connecting/rest-data-edge.md) under `/data/v1` on the manager port, plain HTTP like the rest of that port, personal access tokens only. Expose it by routing only the `/data/` prefix, never the whole port, and rate-limit per client and per `Authorization` value at the proxy. A NetworkPolicy cannot tell `/data/` from the admin API on the same port, so in-cluster callers reach both. |
| `probes` | Liveness and readiness probe tuning. |
| `serviceMonitor` | Prometheus Operator ServiceMonitor toggle. |
| `pdb` | PodDisruptionBudget (only useful when `replicaCount > 1`). |
| `networkPolicy` | Opt-in NetworkPolicies for the manager and node pods; node pods always reach the manager's verdict listener on 20901 for their verdict calls. |
| `postgres` | External Postgres connection details and secret references. `postgres.user` is required and has no default: use a non-superuser role with `CREATEDB`. |
| `quackNode` | Image for the Quack node pods the manager spawns; empty resolves to `starlakeai/quack-on-demand-node:<appVersion>`, the node image released with the manager. |
| `storage` | `dataPath` for the DuckLake catalog parquet files. |
| `azure` | Azure Blob / ADLS Gen2 through the pods' identity: `accountName`, `credentialChain`, `workloadIdentity.enabled`. See [Azure Blob with Workload Identity](#azure-blob-with-workload-identity). |
| `s3` | S3-compatible object-store credentials forwarded to node pods, with inline or existing-Secret options. |
| `admin` | Admin credentials seeded on first boot only. `admin.password` or `admin.existingSecret` is required, since nobody could log in without an admin. There is no static API key: the chart fails on an `apiKey` value, and automation uses personal access tokens (`qod auth pat create`). |
| `sessionJwtSecret` / `existingSessionJwtSecret` | Optional session signing key at any replica count. Left empty, the first manager generates one and stores it in the control-plane database, which every restart and replica reads. |
| `flightsql` | `flightsql.tls.enabled` (default `true`) turns FlightSQL TLS on, with a self-signed certificate generated at boot. The chart mounts no certificate of its own: to serve a CA-signed one, mount it with `extraVolumes` / `extraVolumeMounts` and point `env.PROXY_TLS_CERT_CHAIN` and `env.PROXY_TLS_PRIVATE_KEY` at the files (see [TLS](./tls.md#use-a-ca-signed-certificate)). |
| `auth` | OIDC provider configuration (Keycloak off by default). |
| `metrics` | Metrics sink selection (`prometheus`, `aws`, `azure`, `gcp`, or `none`). |
| `loadTpc` | `enabled: true` imports the bundled demo manifest (acme and globex tenants) at startup. |
| `env` | Arbitrary extra environment variables passed to the manager pod, for knobs the chart does not model (for example `QOD_NODE_ALLOW_COMMUNITY_EXTENSIONS`, `QOD_TENANT_FILES_ROOT`, `QOD_NODE_KEY_SECRET`). |
| `extraVolumes` / `extraVolumeMounts` | Additional volumes and mounts (for cert secrets, custom config, etc.). |
| `imagePullSecrets` | Image pull secrets for private registries. |

## Azure Blob with Workload Identity

An `az://`, `azure://` or `abfss://` data path can sign with no account key on AKS: every node whose database lives there and holds no keys of its own signs it with the service account's Azure identity, through the azure extension's `PROVIDER credential_chain`, in a secret scoped to the database's data path and its branches. The manager signs nothing: its DuckLake init reads and writes no data file.

1. Cluster: OIDC issuer and the workload identity webhook on (`az aks update -g <rg> -n <cluster> --enable-oidc-issuer --enable-workload-identity`).
2. Identity: a user-assigned managed identity with the role `Storage Blob Data Contributor` on a container that holds QoD data only. The identity reaches everything its role covers, not just the data paths.
3. Federated credential: `az identity federated-credential create --name qod --identity-name <identity> -g <rg> --issuer <AKS OIDC issuer URL> --subject system:serviceaccount:<namespace>:<service account>`. Node pods run under the manager's service account (`QOD_K8S_SERVICE_ACCOUNT`), so the credential names that account.
4. Values:

```yaml
serviceAccount:
  annotations:          # applied when the chart creates the account
    azure.workload.identity/client-id: <identity client id>
azure:
  accountName: <storage account>      # required for az://<container>/ paths
  workloadIdentity:
    enabled: true
storage:
  dataPath: az://<container>/<prefix>/
```

With an existing service account (`serviceAccount.create: false`), annotate it yourself. Outside the chart, set `QOD_AZURE_CREDENTIAL_CHAIN=workload_identity`, `QOD_AZURE_ACCOUNT_NAME` and `QOD_K8S_AZURE_WORKLOAD_IDENTITY=true` on the manager.

`QOD_K8S_AZURE_WORKLOAD_IDENTITY` labels `azure.workload.identity/use: "true"` only the node pods whose database signs through the chain, so the webhook mounts the federated token and sets `AZURE_*` there. Other node pods (another store, a database with its own keys) and the manager pod carry no label and do not depend on the webhook. The chain is opt-in: with neither `QOD_AZURE_CREDENTIAL_CHAIN` nor `QOD_AZURE_ACCOUNT_NAME` set, an Azure data path is signed as before. A `QOD_AZURE_CONNECTION_STRING` still wins, and a database with its own `objectStore` keys signs with those.

A path whose host names no storage account (`az://<container>/`, `azure://<container>/`, `abfss://<container>/`) needs `QOD_AZURE_ACCOUNT_NAME`: without it the azure extension would fail the node's whole DuckDB at its first read, so the chart refuses to render, the manager refuses to boot on such a default data path, a database on one is refused at create (`400 azure_account_required`) and blocked at boot, and the node does not start. A fully qualified path names its account: `az://<account>.blob.core.windows.net/<container>/` or `abfss://<container>@<account>.dfs.core.windows.net/`.

Known limits:

- Every labelled node shares the identity, and a superuser can use it beyond the data paths with a secret of their own. Scope any Azure secret your own init SQL creates to the paths it serves.
- Settings apply to node pods created after the change: restart the nodes after enabling, changing or disabling them.
- Each statement that opens a data file makes one token request; the azure extension keeps the credential for one query only.
- A broken identity (no webhook, label or federated credential, a missing role) leaves the node running, and a statement reading the data path fails with `Failed to get token from ChainedTokenCredential.` (or a 403 when the token works but the role is missing). Set `AZURE_LOG_LEVEL=verbose` on a node to see Entra's reason. A `duckdb-file` database attaches its file when the node starts, so a node started with a failing identity serves no catalog until it is restarted.
- A token endpoint that accepts the connection and never answers holds each statement about 4 minutes, and neither an interrupt nor a client timeout ends it on the node. With `networkPolicy.enabled` and a non-empty `networkPolicy.objectStore.cidrs`, allow node pods TCP 443 to the Entra ID authority (`login.microsoftonline.com` on the public cloud) through the list or `networkPolicy.extraEgress`.
- Leave `managed_identity` and `default` out of the chain on AKS: both fall back to IMDS and the node pool's identity. The chart's node NetworkPolicy keeps IMDS closed.
- Short paths always go to `*.core.windows.net`; on another cloud use a fully qualified path.

## Node placement

Per-pool node placement using cohorts (nodeSelector and tolerations) is supported on the Kubernetes backend and is documented in the Pools guide.

## Upgrading

Pods created by an earlier manager are not migrated in place, and a 0.11.0 manager never routes to them. After upgrading, pull this release's node image and restart every node, for example by scaling each pool down and back up. Under HA, upgrade every replica together (scale to one replica, or use a `Recreate` rollout): the 0.11.0 schema migration drops a column the previous release reads. See [Upgrading to 0.11.0](../upgrading/to-0-11.md).

## Secure in production

- [ ] Turn on `networkPolicy.enabled=true` and set real peers and CIDRs in `networkPolicy.ingressFrom`, `networkPolicy.postgres.cidr` and `networkPolicy.objectStore.cidrs` (empty means anywhere). Left off, any pod in the cluster reaches the verdict listener on port 20901 and can hold its connection slots, which stops authorization for every tenant.
- [ ] Set `postgres.user` to a non-superuser role with `CREATEDB` and its password through `postgres.existingSecret`, not the inline `postgres.password`.
- [ ] Take every other credential from an existing Secret too: `admin.existingSecret`, `s3.existingSecret` (the inline `s3.accessKey` / `s3.secretKey` default to demo values) and, when you pin the session secret, `existingSessionJwtSecret`.
- [ ] When control-plane backups are less trusted than the manager, pin `QOD_NODE_KEY_SECRET` (at least 32 characters) under `env` and the session secret above: unset, both are generated and stored in the control-plane database. The chart writes `env` values into the Deployment itself, so limit who can read it.
- [ ] Keep `flightsql.tls.enabled=true` and serve a CA-signed certificate: mount it with `extraVolumes` / `extraVolumeMounts` and point `env.PROXY_TLS_CERT_CHAIN` and `env.PROXY_TLS_PRIVATE_KEY` at the files (see [TLS](./tls.md#use-a-ca-signed-certificate)).
- [ ] Set `quack.tls.enabled=true` before exposing `service.quack` beyond the cluster, or `quack.enabled=false` when no DuckDB client attaches.
- [ ] Expose the REST/UI only through `ingress` with `ingress.tls` (the REST port speaks plain HTTP), and set `env.QOD_SESSION_COOKIE_SECURE=true` if the ingress does not send `X-Forwarded-Proto`.
- [ ] Keep `loadTpc.enabled=false`: the demo manifest creates users whose passwords are published in it.
- [ ] Set `env.QOD_NODE_ALLOW_LOCAL_FILES=false` when every database's data lies on object storage, as `storage.dataPath` does by default (the chart has no value of its own): nodes then open no local file for anyone, superusers included, from their next start. A database on a local path is blocked, and boot refuses the setting together with `QOD_TENANT_FILES_ROOT`. See [Local files off](./hardening.md#local-files-off).

See [Security hardening](./hardening.md#network-policy-kubernetes-opt-in) for what the network policies allow and the pod security context nodes get.
