# Omnistrate Solutions Architect Reference

This document provides detailed reference material for architecting SaaS solutions on Omnistrate.

**Verify every field and extension below with `omctl docs`** — it serves the spec reference and the authoritative JSON schema from the platform, needs no `omnistrate-ctl login` (network access is still required), and is never stale:

- `omctl docs compose-spec` · `omctl docs compose-spec "<tag>"` — compose tags and `x-omnistrate-*` extensions
- `omctl docs json-schema <extension>` — the schema for one extension: required fields, types, and the enum values a field actually accepts (`omctl docs json-schema` lists the types)
- `omctl docs plan-spec` · `omctl docs plan-spec "<section>"` — ServicePlanSpec sections, when the recommended output is Helm/Terraform/operator rather than compose
- `omctl docs system-parameters` — the `$sys.*` catalog
- `omctl docs search "<query>" --limit 15` — full-text across every guide; use it to establish whether the platform supports a capability at all before designing around it

Add `-o json` for machine-readable output. Any command uses the `omnistrate-ctl` CLI (alias `omctl`, authenticate with `omnistrate-ctl login` for everything except `docs`); an Omnistrate MCP server exposes equivalent tools (`mcp__ctl__*`, including the `mcp__ctl__docs_*` search tools) — use those only if the user explicitly asks to work through MCP.

## Table of Contents
1. [Compose Spec Extensions Reference](#compose-spec-extensions-reference)
2. [API Parameter Types & Configuration](#api-parameter-types--configuration)
3. [System Parameters Catalog](#system-parameters-catalog)
4. [Multi-Cloud Resource Sizing](#multi-cloud-resource-sizing)
5. [Integration Patterns](#integration-patterns)
6. [Architecture Decision Framework](#architecture-decision-framework)
7. [Production Readiness Checklist](#production-readiness-checklist)

---

## Compose Spec Extensions Reference

### Core Extensions

#### x-omnistrate-integrations
**Purpose**: Define service plans and cloud account mappings
**Location**: Top-level in compose file
**Required**: Yes

```yaml
x-omnistrate-integrations:
  - serviceId: <uuid>
    serviceEnvironmentId: <uuid>
    serviceModelId: <uuid>
    servicePlans:
      - planName: free
        cloudProviders:
          - cloudProvider: aws
            cloudProviderAccountId: "123456789012"
            cloudAccountBootstrapRoleARN: "arn:aws:iam::123456789012:role/OmnistrateBootstrap"
            cloudRegions:
              - region: us-west-2
          - cloudProvider: gcp
            cloudProviderProjectId: "project-id"
            cloudProviderServiceAccountEmail: "sa@project.iam.gserviceaccount.com"
            cloudRegions:
              - region: us-central1
```

#### x-omnistrate-mode-internal
**Purpose**: Mark service as internal (child) or external (root)
**Location**: Service level
**Values**: `true` (internal) or `false` (external/root)

```yaml
services:
  app:
    x-omnistrate-mode-internal: false  # Root service
  database:
    x-omnistrate-mode-internal: true   # Child service
```

#### x-omnistrate-api-params
**Purpose**: Define customer-facing configuration parameters
**Location**: Service level (typically on root service)
**Documentation**: `omctl docs compose-spec "x-omnistrate-api-params"` for the reference and examples; `omctl docs json-schema x-omnistrate-api-params` for required fields, types and allowed values

```yaml
x-omnistrate-api-params:
  - key: instanceType
    name: Instance Type
    description: Compute instance size
    type: String
    modifiable: true
    required: true
    defaultValue: t3.medium
    uiGroup: Compute
    parameterDependencyMap:
      backend: instanceType  # Flow to child service

  - key: adminPassword
    name: Admin Password
    description: Administrator password
    type: Password  # Masked in UI
    modifiable: false
    required: true
```

**Parameter Properties**:
- `key`: Unique identifier (used in $var references)
- `name`: Display name in UI
- `description`: Help text for users
- `type`: Boolean, String, Password, Float64, Int, Bytes, JSON, Resource
- `modifiable`: Can user change after creation?
- `required`: Must user provide value?
- `defaultValue`: Pre-populated value
- `allowedValues`: Dropdown options
- `regex`: Input validation pattern
- `minValue`/`maxValue`: Numeric bounds
- `uiGroup`: Group related parameters in UI
- `parameterDependencyMap`: Flow to child services

#### x-omnistrate-compute
**Purpose**: Configure compute resources (instance types, replicas)
**Location**: Service level
**Documentation**: `omctl docs compose-spec "x-omnistrate-compute"` for the reference and examples; `omctl docs json-schema x-omnistrate-compute` for required fields, types and allowed values

```yaml
x-omnistrate-compute:
  replicaCount:
    value: 3  # Fixed count
    # OR
    apiParam: replicaCount  # Dynamic via parameter

  instanceTypes:
    - cloudProvider: aws
      apiParam: instanceType  # Customer selects
      # OR
      minCloudInstanceType: t3.medium  # System selects >= this
      # OR
      preferredCloudInstanceType: t3.large  # System tries this first

    - cloudProvider: gcp
      apiParam: gcpInstanceType

    - cloudProvider: azure
      apiParam: azureInstanceType
```

**Instance Type Strategies**:
- `apiParam`: Customer controls exact type (max flexibility)
- `minCloudInstanceType`: System auto-selects >= specified (simplicity)
- `preferredCloudInstanceType`: System tries this, falls back if unavailable (balance)

#### x-omnistrate-storage
**Purpose**: Configure persistent volumes
**Location**: Service level (on services needing storage)
**Documentation**: `omctl docs compose-spec "x-omnistrate-storage"` for the reference and examples; `omctl docs json-schema x-omnistrate-storage` for required fields, types and allowed values

```yaml
x-omnistrate-storage:
  - path: /var/lib/postgresql/data
    size: 100Gi
    # OR
    sizeAPIParam: storageSize  # Dynamic sizing

    storageClass: standard  # Or premium-ssd
    cloudProvider: aws
    awsEbsVolumeType: gp3  # gp2, gp3, io1, io2
    awsEbsIops: 3000       # For io1/io2

  - path: /data/cache
    size: 50Gi
    cloudProvider: gcp
    gcpPersistentDiskType: pd-ssd  # pd-standard, pd-ssd, pd-extreme
```

**Storage Type Selection**:
- **Standard (gp2/pd-standard)**: Cost-effective, general workloads
- **Balanced (gp3/pd-balanced)**: Better price/performance
- **High Performance (io2/pd-ssd)**: Databases, low-latency needs
- **Extreme (pd-extreme)**: Ultra-high IOPS requirements

#### x-omnistrate-capabilities
**Purpose**: Enable advanced features (backups, autoscaling, HA)
**Location**: Service level (only on root services)
**Documentation**: `omctl docs compose-spec "x-omnistrate-capabilities"` for the reference and examples; `omctl docs json-schema x-omnistrate-capabilities` for required fields, types and allowed values

```yaml
x-omnistrate-capabilities:
  # Backup configuration
  backupConfiguration:
    - cloudProvider: aws
      name: nightly
      cronExpression: "0 2 * * *"  # 2 AM daily
      type: aws-ebs-snapshot
      retentionDays: 7
      backupKeyValueMap:
        volumePath: /data

  # Autoscaling
  autoscaling:
    - metric: CpuMetric  # Or MemoryMetric, custom metrics
      targetValue: 70    # Target CPU %
      minReplicas: 2
      maxReplicas: 10

  # High availability
  enableMultiZone: true  # Deploy across AZs
```

**Backup Types by Cloud**:
- AWS: `aws-ebs-snapshot`
- GCP: `gcp-persistent-disk-snapshot`
- Azure: `azure-managed-disk-snapshot`

#### x-omnistrate-actionhooks
**Purpose**: Custom logic at lifecycle events
**Location**: Service level
**Documentation**: `omctl docs compose-spec "x-omnistrate-actionhooks"` for the reference and examples; `omctl docs json-schema x-omnistrate-actionhooks` for required fields, types and allowed values

```yaml
x-omnistrate-actionhooks:
  - scope: CLUSTER  # Or NODE
    type: INIT  # When: First deployment
    commandTemplate: |
      echo "Initializing cluster..."
      psql -c "CREATE EXTENSION pg_stat_statements;"

  - scope: NODE
    type: POST_START  # After node starts
    commandTemplate: |
      curl -X POST http://control-plane/register?node=$sys.compute.node.name

  - scope: CLUSTER
    type: HEALTH_CHECK  # Custom health check
    commandTemplate: |
      curl -f http://localhost:8080/health || exit 1
```

**Hook Types**:
- **CLUSTER scope**: INIT, POST_START, PRE_STOP, POST_UPGRADE, PRE_UPGRADE
- **NODE scope**: INIT, POST_START, PRE_START, HEALTH_CHECK, READINESS_CHECK, STARTUP_CHECK, ADD_NODE, REMOVE_NODE, PROMOTE, DEMOTE

#### x-omnistrate-integrations (Load Balancer)
**Purpose**: Configure load balancers for services with multiple replicas
**Location**: Service level
**Note**: Only needed when replicas > 1

```yaml
x-omnistrate-integrations:
  loadBalancer:
    - cloudProvider: aws
      type: layer7  # HTTP/HTTPS path-based routing
      port: 8080
      healthCheckPath: /health
      healthCheckProtocol: HTTP
      healthCheckInterval: 30
      healthCheckTimeout: 5
      healthyThreshold: 2
      unhealthyThreshold: 3

    - cloudProvider: gcp
      type: layer4  # TCP port-based
      port: 5432
```

**Load Balancer Types**:
- **Layer 4 (TCP)**: Port-based routing, databases, generic TCP services
- **Layer 7 (HTTP)**: Path-based routing, web apps, REST APIs

### Internal Integration Extensions

#### x-internal-integrations
**Purpose**: Configure provider-side integrations (metrics, logs, metering)
**Location**: Top-level or service level

```yaml
x-internal-integrations:
  # Observability
  metrics:
    provider: newRelic  # Or datadog, signoz, omnistrate, custom
    endpoint: https://otlp.nr-data.net
    secretLocators:
      aws: arn:aws:secretsmanager:us-west-2:123456789012:secret:newrelic-key
      gcp: projects/123/secrets/newrelic-key/versions/latest

  logs:
    provider: datadog
    endpoint: https://http-intake.logs.datadoghq.com
    secretLocators:
      aws: arn:aws:secretsmanager:us-west-2:123456789012:secret:datadog-key
```

> Metering is **not** part of `x-internal-integrations`. Usage metering is a
> plan-level block (`metering` with a bucket destination) — see
> [Metering & Billing](#metering--billing) below.

---

## API Parameter Types & Configuration

### Parameter Types

#### Boolean
```yaml
- key: enableSSL
  type: Boolean
  defaultValue: true
```

#### String
```yaml
- key: databaseName
  type: String
  defaultValue: myapp
  regex: ^[a-z][a-z0-9_]{2,62}$  # Validation
```

#### Password
```yaml
- key: adminPassword
  type: Password
  required: true
  # Masked in UI, encrypted in storage
```

#### Float64
```yaml
- key: cacheSize
  type: Float64
  defaultValue: 2.5
  minValue: 1.0
  maxValue: 100.0
```

#### Int
```yaml
- key: maxConnections
  type: Int
  defaultValue: 100
  minValue: 10
  maxValue: 1000
```

#### Bytes (human-readable sizes)
```yaml
- key: memoryLimit
  type: Bytes
  defaultValue: 2Gi
  # User enters: 512Mi, 2Gi, etc.
```

#### JSON
```yaml
- key: customConfig
  type: JSON
  defaultValue: '{"feature": "enabled"}'
```

#### Resource (for resource linking)
```yaml
- key: primaryDatabase
  type: Resource
  resourceType: postgres
  # User selects existing postgres instance
```

### Parameter Flows

#### Pattern 1: Root to Child (Environment Variables)
```yaml
# Root service
services:
  app:
    x-omnistrate-mode-internal: false
    x-omnistrate-api-params:
      - key: appPort
        type: Int
        defaultValue: 8080
        parameterDependencyMap:
          backend: appPort  # Flow to backend service

# Child service
  backend:
    x-omnistrate-mode-internal: true
    environment:
      - PORT=$var.appPort  # Receives from root
```

#### Pattern 2: Dual Definition (Compute/Storage)
```yaml
# Root service
services:
  app:
    x-omnistrate-api-params:
      - key: instanceType
        type: String
        allowedValues: [t3.medium, t3.large, t3.xlarge]
        parameterDependencyMap:
          backend: instanceType

# Child service (MUST redefine)
  backend:
    x-omnistrate-api-params:
      - key: instanceType
    x-omnistrate-compute:
      instanceTypes:
        - cloudProvider: aws
          apiParam: instanceType
```

#### Pattern 3: Cross-Service References
```yaml
services:
  app:
    depends_on:
      - database  # Required
    environment:
      - DB_HOST="${database.sys.network.externalClusterEndpoint}"
      - DB_PORT="5432"
      - DB_USER="${database.var.dbUsername}"  # From database's parameters
```

---

## System Parameters Catalog

**Always verify with**: `omctl docs system-parameters -o json` — the authoritative
`$sys.*` schema, straight from the platform. Never use a path from this table
without confirming it there first; invented `$sys.*` paths render empty or literal
rather than failing loudly.

> **`docs system-parameters` does not cover workflow-context variables.** Its root
> exposes only `backup`, `compute`, `deployment`, `deploymentCell`, `id`, `network`,
> `storage`, `tenant`, `deterministicSeedValue`. `$sys.namespace`, `$sys.instanceId`,
> `$sys.restore.*`, `$sys.sourceInstanceId` and `$sys.targetInstanceId` are **real but
> absent from it**. Never drop a `$sys.*` path just because this command omits it —
> confirm with `omctl docs search "workflow context system parameters" --limit 15`.

### Network Parameters

```yaml
# Single node endpoint (for services without load balancer)
$sys.network.node.externalEndpoint  # e.g., 54.123.45.67

# Cluster endpoint (for services with load balancer)
$sys.network.externalClusterEndpoint  # e.g., lb-xyz.elb.amazonaws.com

# Internal endpoints
$sys.network.node.internalEndpoint  # e.g., 10.0.1.5
$sys.network.internalClusterEndpoint  # e.g., service.namespace.svc.cluster.local
```

**Usage**:
```yaml
environment:
  - API_URL="{{ $sys.network.node.externalEndpoint }}:8080"
  - CLUSTER_URL="https://{{ $sys.network.externalClusterEndpoint }}"
```

### Deployment Cell Parameters

```yaml
$sys.deploymentCell.cloudProviderName        # aws, gcp, azure, nebius
$sys.deploymentCell.region                   # us-west-2, us-central1, etc.
$sys.deploymentCell.cloudProviderAccountID   # Cloud account ID
$sys.deploymentCell.oidcIssuerID             # For IRSA/Workload Identity
$sys.deploymentCell.aws.managedWorkloadIdentities["<id>"].roleARN
$sys.deploymentCell.gcp.managedWorkloadIdentities["<id>"].serviceAccountEmail
$sys.deploymentCell.azure.managedWorkloadIdentities["<id>"].clientID
$sys.deploymentCell.nebius.managedWorkloadIdentities["<id>"].serviceAccountID
```

The `managedWorkloadIdentities` parameters resolve the managed workload
identities that the deployment cell configuration defines in
`managedIdentities`. Prefer them to static cloud keys in Secrets. On Nebius the
identity is a Nebius IAM service account that bound Kubernetes service accounts
reach through federated credentials, with no key. The Nebius Object Storage S3
API still needs access keys for S3 clients, so a design that stores bucket data
still plans for an access key.

**Usage**:
```yaml
environment:
  - CLOUD_PROVIDER="${sys.deploymentCell.cloudProviderName}"
  - DEPLOYMENT_REGION="${sys.deploymentCell.region}"
```

### Compute Parameters

```yaml
$sys.compute.node.name          # Name of the current service node
$sys.compute.node.index         # Index of the current node in the instance
$sys.compute.node.instanceType  # Actual instance type deployed
```

### Storage Parameters

```yaml
$sys.storage.volumes[i].id      # Cloud volume identifier (volume i)
$sys.storage.volumes[i].size    # Volume size in GB (volume i)
```

### Instance / Deployment Parameters

```yaml
$sys.id                         # Omnistrate service instance ID
$sys.deployment.resourceID      # Resource ID
$sys.deployment.resourceAlias   # Resource alias
```

---

## Multi-Cloud Resource Sizing

### Compute Instance Mapping

#### General Purpose (Balanced CPU/Memory)
| AWS | GCP | Azure | vCPU | Memory | Use Case |
|-----|-----|-------|------|--------|----------|
| t3.medium | e2-medium | B2s | 2 | 4 GB | Dev/test, low traffic |
| t3.large | e2-standard-2 | B2ms | 2 | 8 GB | Small apps |
| t3.xlarge | e2-standard-4 | B4ms | 4 | 16 GB | Medium apps |
| m5.large | n2-standard-2 | D2s_v3 | 2 | 8 GB | Production apps |
| m5.xlarge | n2-standard-4 | D4s_v3 | 4 | 16 GB | Standard workloads |
| m5.2xlarge | n2-standard-8 | D8s_v3 | 8 | 32 GB | High traffic apps |

#### Compute Optimized (High CPU)
| AWS | GCP | Azure | vCPU | Memory | Use Case |
|-----|-----|-------|------|--------|----------|
| c5.large | c2-standard-4 | F2s_v2 | 2 | 4 GB | CPU-intensive |
| c5.xlarge | c2-standard-8 | F4s_v2 | 4 | 8 GB | API servers |
| c5.2xlarge | c2-standard-16 | F8s_v2 | 8 | 16 GB | High-throughput |

#### Memory Optimized (High Memory)
| AWS | GCP | Azure | vCPU | Memory | Use Case |
|-----|-----|-------|------|--------|----------|
| r5.large | n2-highmem-2 | E2s_v3 | 2 | 16 GB | Cache, small DB |
| r5.xlarge | n2-highmem-4 | E4s_v3 | 4 | 32 GB | Databases |
| r5.2xlarge | n2-highmem-8 | E8s_v3 | 8 | 64 GB | Large databases |
| r5.4xlarge | n2-highmem-16 | E16s_v3 | 16 | 128 GB | In-memory DB |

#### GPU Instances (AI/ML)
| AWS | GCP | Azure | GPU | Use Case |
|-----|-----|-------|-----|----------|
| g4dn.xlarge | n1-standard-4-t4 | NC4as_T4_v3 | T4 | Inference |
| p3.2xlarge | n1-standard-8-v100 | NC6s_v3 | V100 | Training |
| p4d.24xlarge | a2-highgpu-8g | ND96asr_v4 | A100 | Large models |

### Storage Sizing

#### Performance Tiers
| Tier | AWS | GCP | Azure | IOPS | Use Case |
|------|-----|-----|-------|------|----------|
| Standard | gp2 | pd-standard | Standard SSD | 3-16K | General |
| Balanced | gp3 | pd-balanced | Premium SSD | 3-16K | Most workloads |
| High Perf | io2 | pd-ssd | Ultra SSD | 16K-256K | Databases |
| Extreme | io2 Block Express | pd-extreme | Ultra SSD | 256K+ | Extreme IOPS |

#### Size Recommendations by Workload
- **Small App**: 20-50 GB (logs, configs)
- **Medium App**: 50-100 GB (application data)
- **Small Database**: 100-250 GB (PostgreSQL, MySQL)
- **Medium Database**: 250-500 GB (Production DB)
- **Large Database**: 500+ GB (High-volume DB)
- **Data Lake**: 1+ TB (Analytics, archives)

---

## Integration Patterns

### Observability Integration

#### Pattern 1: NewRelic (Provider-Side)
```yaml
x-internal-integrations:
  metrics:
    provider: newRelic
    endpoint: https://otlp.nr-data.net
    secretLocators:
      aws: arn:aws:secretsmanager:us-west-2:123456789012:secret:newrelic-key
      gcp: projects/my-project/secrets/newrelic-key/versions/latest
```

#### Pattern 2: Datadog (Provider-Side)
```yaml
x-internal-integrations:
  metrics:
    provider: datadog
    endpoint: https://api.datadoghq.com
    secretLocators:
      aws: arn:aws:secretsmanager:us-west-2:123456789012:secret:datadog-key
  logs:
    provider: datadog
    endpoint: https://http-intake.logs.datadoghq.com
    secretLocators:
      aws: arn:aws:secretsmanager:us-west-2:123456789012:secret:datadog-key
```

#### Pattern 3: Omnistrate Native
```yaml
x-internal-integrations:
  metrics:
    provider: omnistrate
  logs:
    provider: omnistrate
```

### Metering & Billing

Monetization is authored during onboarding, not at design time — but the
architecture decision (what you charge for) belongs here, because it determines
which of the two paths the ISV lands on.

**Billable dimensions are fixed:** `cpu` (cores), `memory` (GiB), `storage`
(GiB), `replica`, `deploymentCell` — all `timeUnit: hour`. **There is no spec
field for adding a custom dimension**, and there is no `marketplace:` block.

| ISV need | Path |
|---|---|
| Stripe, and the five built-in dimensions price the product correctly | **End-to-end billing** — `pricing` + `billingProviders` on the plan; Omnistrate meters, invoices, and collects |
| Extra dimensions (per-seat, per-request, per-document), custom aggregation/rating, **or** any non-Stripe provider (AWS/GCP/Azure Marketplace, Chargebee, Clazar, in-house) | **Custom metering** — `metering` exports usage records to the ISV's own S3/GCS bucket; an ISV-side exporter transforms and submits them |

```yaml
# Plan-level (compose: under x-omnistrate-service-plan; plan spec: at root)
pricing:
  - dimension: cpu
    unit: cores
    timeUnit: hour
    price: 0.01
  - dimension: replica
    timeUnit: hour
    price: 0.10

billingProviders:
  - name: stripe
    externalProductID: "prod_123"
    enablePaywall: false
    isDefault: true

metering:                                    # usage export (BYOB/marketplaces)
  s3BucketARN: arn:aws:s3:::my-billing-bucket
  s3BucketRegion: us-west-2
```

Design-time implications worth flagging to the ISV:

- **A per-seat/per-request pricing model means an exporter is part of the
  architecture** — a small scheduled service reading the metering bucket. Budget
  for it rather than discovering it at go-live.
- **`CUSTOM_TENANCY` plans (Helm, operator, Kustomize) bill only pods labeled
  `omnistrate.com/include-customer-billing: "true"`.** If the design is
  chart/operator-based and billing is replica-driven, that label is a
  requirement on the manifests.
- **Air-gapped plans cannot export metering** (no live link) — monetize via the
  offline license instead.
- **BYOC/BYOC-K8s customers pay their own cloud bill**, so ISV pricing there is
  usually a platform/license fee, not infra markup.

Full authoring detail — bucket policies, export path layout, record schema,
`externalPayerId`, exporter design, marketplaces — lives in the FDE skill's
`BILLING_METERING_REFERENCE.md`. Do not hand-write billing YAML from memory at
design time.

---

## Architecture Decision Framework

### Decision 1: Single vs Multi-Service Architecture

**Choose Single Service When**:
- Application is monolithic (single container)
- No inter-service dependencies
- Simple deployment model
- Example: Static website, simple API server

**Choose Multi-Service When**:
- Microservices architecture
- Multiple containers with dependencies
- Need independent scaling per service
- Example: Web + App + Database + Cache

**Implementation**:
```yaml
# Single Service
services:
  app:
    x-omnistrate-mode-internal: false  # This is the root

# Multi-Service
services:
  root:  # Synthetic orchestrator
    image: omnistrate/noop
    x-omnistrate-mode-internal: false
    depends_on: [web, app, db]

  web:
    x-omnistrate-mode-internal: true
  app:
    x-omnistrate-mode-internal: true
  db:
    x-omnistrate-mode-internal: true
```

### Decision 2: Deployment Model Selection

Use the branch taxonomy (Hosted / BYOC-Account / BYO-VPC / BYOC PrivateLink /
BYOC-K8s / Air-gapped). For the architecture-level constraints each model
imposes (networking, licensing, backup storage, upgrade agility) see
[Deployment Model Implications for Architecture](#deployment-model-implications-for-architecture)
below. Spec blocks and account-onboarding flows are authored during onboarding,
not at design time.

| Factor | Hosted | BYOC (Account / BYO-VPC / PrivateLink) | BYOC-K8s | Air-gapped |
|--------|--------|-----------------------------------------|----------|------------|
| **Security** | Medium | High (PrivateLink: highest — zero public exposure) | High | Highest (disconnected) |
| **Customer Control** | Low | High (customer owns the account) | High (customer owns the cluster) | Highest (customer runs the installer) |
| **Management Burden** | Provider | Provider operates; customer owns account | Provider operates workloads; customer owns cluster | Customer runs and operates |
| **Setup Complexity** | Low | Medium (account onboarding) | Medium (cluster prerequisites) | High (installer packaging) |
| **Cost Model** | Subscription | Subscription | Subscription | License / installer |
| **Use Case** | Most SaaS | Enterprise / data sovereignty | Customers standardized on their own K8s | Regulated / defense / disconnected |

**Architecture Pattern**: offer multiple models by building **one Plan per
deployment model** (e.g. a hosted plan with `hostedDeployment` for a starter
tier and a separate BYOC plan with `byoaDeployment` for an enterprise tier) —
a single plan never declares more than one deployment model. Do not hand-write
deployment fields from memory at design time — the onboarding workflow authors
them from verified templates (see
https://docs.omnistrate.com/build-guides/deployment-models/).

### Decision 3: Storage Architecture

**Ephemeral Storage** (No volumes):
- Stateless applications
- Cache that can be rebuilt
- Temporary processing data

**Persistent Storage** (Volumes):
- Databases
- User-uploaded content
- Application state that must survive restarts

**Object Storage** (S3/GCS):
- Media files
- Backups
- Data archives
- ML model storage

### Decision 4: Scaling Strategy

**No Scaling** (Fixed replicas):
```yaml
x-omnistrate-compute:
  replicaCount:
    value: 1  # Or 2, 3, etc.
```
- Use for: Databases, stateful services, low-traffic apps

**Manual Scaling** (User-controlled):
```yaml
x-omnistrate-compute:
  replicaCount:
    apiParam: replicaCount
```
- Use for: Predictable traffic, cost control, simple deployments

**Autoscaling** (Automatic):
```yaml
x-omnistrate-capabilities:
  autoscaling:
    - metric: CpuMetric
      targetValue: 70
      minReplicas: 2
      maxReplicas: 10
```
- Use for: Variable traffic, web apps, APIs, SaaS products

### Decision 5: High Availability Strategy

**Basic** (Single zone, no HA):
- Free tier / dev environments
- Non-critical applications
- Cost-sensitive deployments

**Standard** (Multi-zone):
```yaml
x-omnistrate-capabilities:
  enableMultiZone: true
```
- Production applications
- SLA requirements
- Pro/Business tiers

For managed Azure AKS compute, account for each instance type's AZ availability when
designing HA. `zonePlacementPolicy` is a per-instance-type `configurationOverrides`
setting: `strict` (default) requires every selected Resource AZ; `bestEffort` permits
skipping unavailable pools if other types cover those AZs. Multi-zone Resources still
need at least two eligible AZs. A CPU type spanning three AZs can cover a Resource
while a best-effort GPU type has a pool in only one AZ, or none; this does not establish
GPU workload HA. Check the GPU workload's own availability requirement and target
platform support before recommending the policy. Syntax and selection rules are in
[the compute guide](https://docs.omnistrate.com/infra-guides/compute/#availability-zones-and-instance-types).

**Advanced** (Multi-region):
- Configure multiple deployment cells across regions
- Active-active or active-passive
- Enterprise tier
- Global applications

### Decision 6: Backup Strategy

**No Backups**:
- Free tier
- Ephemeral data
- Data recreatable from source

**Scheduled Backups**:
```yaml
x-omnistrate-capabilities:
  backupConfiguration:
    - cronExpression: "0 2 * * *"  # Daily at 2 AM
      retentionDays: 7
```
- Pro tier
- Standard production apps

**Continuous Backups**:
```yaml
x-omnistrate-capabilities:
  backupConfiguration:
    - cronExpression: "0 */6 * * *"  # Every 6 hours
      retentionDays: 30
```
- Enterprise tier
- Critical data
- Compliance requirements

---

## Deployment Model Implications for Architecture

Source: the Omnistrate documentation (https://docs.omnistrate.com). Full spec blocks and account-onboarding flows are authored during onboarding, not at design time.

When designing an architecture, the chosen deployment model affects four cross-cutting concerns: networking topology, licensing enforcement, backup storage availability, and upgrade agility. The table below summarizes each model's constraints so you can factor them in during Phase 1 discovery and Phase 4 deployment-model planning.

### Per-Model Implications

| Dimension | Hosted | BYOC-Account / BYO-VPC / PrivateLink | BYOC-K8s | Air-gapped |
|-----------|--------|--------------------------------------|-----------|------------|
| **Networking** | Standard public endpoints; optional Customer Networks for per-customer VPC isolation (hosted-only feature) | Control traffic over encrypted reverse channel (TLS/OAuth/mTLS); no inbound to customer account. BYO-VPC: customer-controlled routes and egress. PrivateLink: zero public exposure — all control traffic over AWS PrivateLink | Internal cluster endpoints (`$sys.network.internalClusterEndpoint`); no Omnistrate-provisioned infra — customer owns nodes, DNS, firewall, load balancer | No live control-plane connection; endpoints are installer-defined; no remote telemetry or debugging |
| **Licensing** | Not required — software runs in your account | **Required** for BYOC-Account and BYO-VPC: software runs in a customer account you cannot control; 7-day signed license auto-renewed while subscription is active. PrivateLink: same requirement | **Required** — same as BYOC-Account; software runs outside your account | **Required** — license enforced offline via Omnistrate SDK (Let's Encrypt CA baked in); license expires at its expiration date and **will not auto-rotate** in a fully disconnected deployment |
| **Backup storage** | Cloud object storage (S3/GCS/Azure Blob) in your account — fully managed by Omnistrate | Customer-account object storage used; customer must have S3/GCS/Blob available and bootstrap role must have access | Customer cluster must provide StorageClasses for persistent volumes; backup strategy depends on what the customer has installed (CSI snapshots, Velero, etc.) | No Omnistrate-managed backup automation; backup action hooks must write to a registry or storage the customer controls locally; no S3-style object store assumed |
| **Upgrade agility** | Fleet-managed: Omnistrate can push upgrades across all instances centrally | Customer-approved: BYOC upgrades flow through the same control plane, but the customer account must accept the deployment cell changes; operator-assisted for enterprise | Customer-approved at cluster level; the customer controls when the dataplane agent is updated and when workloads are restarted | Installer-shipped: each new version is a new installer artifact; customers receive, scan, approve, and apply it manually; no automated rollout |

### Design Guidance per Model

**Hosted:**
- Use standard Omnistrate public endpoints; no special endpoint configuration required.
- Licensing is optional but can be added if you anticipate future BYOC expansion.
- Backups and upgrades are fully automated.

**BYOC-Account / BYO-VPC / BYOC PrivateLink:**
- Enable licensing (`x-customer-integrations.licensing` in compose, or `features.CUSTOMER.licensing` in ServicePlanSpec) — software runs outside your perimeter.
- Minimize cross-account dependencies; use customer IAM roles via the bootstrap role.
- Design endpoints for private or restricted access; for PrivateLink plans, use INTERNAL `networkingType` and expose only what the customer VPC can reach.
- Backup configuration must assume customer-account object storage; confirm the bootstrap role has write access to S3/GCS/Blob before enabling backup.

**BYOC-K8s:**
- Expose services via `$sys.network.internalClusterEndpoint` with `networkingType: INTERNAL` (default); use `externalClusterEndpoint` with `networkingType: PUBLIC` only if the customer cluster has a working load balancer.
- The customer owns the cluster's storage classes, ingress controllers, and DNS — validate these prerequisites during onboarding.
- Enable licensing — same enforcement need as BYOC-Account.
- Upgrade timing is partially customer-controlled (they control the cluster and the agent).

**Air-gapped:**
- Enable licensing (`onPremDeployment`-based specs use `features.CUSTOMER.licensing`); use `INSTALLER_EMBED` pull mode so images are bundled into the artifact and no internet access is needed at install time.
- Do not design architecture components that assume live internet connectivity, remote telemetry, or automatic image pulls.
- Backup action hooks must write to customer-local storage; S3-compatible object store availability is not guaranteed — parameterize the backup target or make it optional.
- Design upgrade paths as discrete installer artifacts; each release is a self-contained package. Build in `BACKUP` action hooks so the customer can snapshot before upgrading.
- The license will **not** auto-rotate in a disconnected environment; plan for a license refresh workflow as part of the upgrade cycle.

---

## Production Readiness Checklist

### Security
- [ ] All credentials use password-type API parameters
- [ ] Secrets stored in cloud secret managers (AWS Secrets Manager, etc.)
- [ ] IAM roles configured (no static cloud credentials)
- [ ] Network isolation configured (VPC, security groups)
- [ ] TLS/SSL enabled for all external endpoints
- [ ] API authentication implemented
- [ ] Least privilege access for service accounts
- [ ] Security scanning in CI/CD pipeline

### Reliability
- [ ] Health checks configured (liveness, readiness, startup)
- [ ] Resource limits set (CPU, memory)
- [ ] Multi-zone deployment enabled (for production)
- [ ] Graceful shutdown implemented (PreStop hooks)
- [ ] Retry logic for external dependencies
- [ ] Circuit breakers for service calls
- [ ] Timeout configurations appropriate
- [ ] Database connection pooling configured

### Observability
- [ ] Metrics integration configured (NewRelic, Datadog, etc.)
- [ ] Logging integration configured
- [ ] Custom application metrics exposed
- [ ] Alerting rules defined
- [ ] Dashboards created for key metrics
- [ ] Log retention policy set
- [ ] Tracing implemented (for distributed systems)
- [ ] Error tracking configured (Sentry, etc.)

### Scalability
- [ ] Autoscaling configured (if applicable)
- [ ] Appropriate min/max replica bounds set
- [ ] Resource sizing validated under load
- [ ] Database scaling strategy defined
- [ ] Connection pooling configured
- [ ] Caching layer implemented (if needed)
- [ ] Load balancer configured (for replicas > 1)
- [ ] Rate limiting implemented

### Data Management
- [ ] Backup schedule configured
- [ ] Backup retention policy defined
- [ ] Restore procedure tested
- [ ] Data migration strategy documented
- [ ] Storage sizing validated
- [ ] Storage performance tier appropriate
- [ ] Data encryption at rest enabled
- [ ] Disaster recovery plan documented

### Operational Excellence
- [ ] Runbooks documented for common scenarios
- [ ] On-call rotation defined
- [ ] Incident response procedures documented
- [ ] Deployment process automated
- [ ] Rollback procedure tested
- [ ] Upgrade path validated
- [ ] Monitoring alerts configured
- [ ] SLA/SLO defined and tracked

### Testing
- [ ] Deployed successfully on all target clouds (AWS, GCP, Azure)
- [ ] All service plan tiers tested
- [ ] Scaling tested (manual and autoscaling)
- [ ] Backup and restore tested
- [ ] Upgrade path tested
- [ ] Load testing completed
- [ ] Security testing completed
- [ ] Multi-zone failover tested

### Documentation
- [ ] Architecture diagram created
- [ ] Service plan features documented
- [ ] API parameters documented for customers
- [ ] Deployment models explained
- [ ] Troubleshooting guide created
- [ ] Customer onboarding guide written
- [ ] Operational runbooks completed
- [ ] Change log maintained

### Cost Optimization
- [ ] Right-sized default instance types
- [ ] Storage tier appropriate for workload
- [ ] Autoscaling bounds prevent runaway costs
- [ ] Reserved instances considered (for stable workloads)
- [ ] Spot instances used where appropriate
- [ ] Unused resources cleaned up automatically
- [ ] Cost monitoring and alerting configured
- [ ] Usage-based billing configured fairly

---

## Common Architecture Patterns

### Pattern 1: Stateless Web Application
```yaml
services:
  web:
    image: my-webapp
    x-omnistrate-mode-internal: false
    x-omnistrate-api-params:
      - key: instanceType
      - key: minReplicas
      - key: maxReplicas
    x-omnistrate-compute:
      replicaCount:
        apiParam: minReplicas
      instanceTypes:
        - cloudProvider: aws
          apiParam: instanceType
    x-omnistrate-capabilities:
      autoscaling:
        - metric: CpuMetric
          targetValue: 70
          minReplicas: 2
          maxReplicas: 10
      enableMultiZone: true
```

### Pattern 2: Three-Tier Application (Web + App + DB)
```yaml
services:
  root:
    image: omnistrate/noop
    x-omnistrate-mode-internal: false
    depends_on: [web, app, database]
    x-omnistrate-api-params: [...]
    x-omnistrate-capabilities:
      backupConfiguration: [...]

  web:
    image: nginx
    x-omnistrate-mode-internal: true
    x-omnistrate-compute:
      replicaCount: {value: 2}

  app:
    image: my-app
    x-omnistrate-mode-internal: true
    depends_on: [database]
    x-omnistrate-compute:
      replicaCount: {apiParam: appReplicas}
    x-omnistrate-capabilities:
      autoscaling: [...]

  database:
    image: postgres:14
    x-omnistrate-mode-internal: true
    x-omnistrate-storage: [...]
```

### Pattern 3: Microservices with Shared Database
```yaml
services:
  root:
    image: omnistrate/noop
    x-omnistrate-mode-internal: false
    depends_on: [api, worker, database]

  api:
    x-omnistrate-mode-internal: true
    depends_on: [database]
    environment:
      - DB_HOST="${database.sys.network.internalClusterEndpoint}"

  worker:
    x-omnistrate-mode-internal: true
    depends_on: [database]
    environment:
      - DB_HOST="${database.sys.network.internalClusterEndpoint}"

  database:
    x-omnistrate-mode-internal: true
```

### Pattern 4: Data Pipeline (Streaming)
```yaml
services:
  root:
    image: omnistrate/noop
    x-omnistrate-mode-internal: false
    depends_on: [ingress, processor, queue, storage]

  ingress:
    x-omnistrate-mode-internal: true
    x-omnistrate-compute:
      replicaCount: {apiParam: ingressReplicas}
    depends_on: [queue]

  processor:
    x-omnistrate-mode-internal: true
    x-omnistrate-capabilities:
      autoscaling: [...]
    depends_on: [queue, storage]

  queue:
    image: kafka
    x-omnistrate-mode-internal: true
    x-omnistrate-storage: [...]

  storage:
    image: postgres
    x-omnistrate-mode-internal: true
    x-omnistrate-storage: [...]
```

---

## Quick Reference Commands

### Documentation
```bash
# List every compose tag / x-omnistrate-* extension
omnistrate-ctl docs compose-spec

# Read one extension's reference and examples
omnistrate-ctl docs compose-spec "x-omnistrate-capabilities"

# Authoritative schema for one extension (required fields, types, allowed values)
omnistrate-ctl docs json-schema x-omnistrate-capabilities

# List the schema types that can be requested
omnistrate-ctl docs json-schema

# ServicePlanSpec sections and schema (Helm / Terraform / operator outputs)
omnistrate-ctl docs plan-spec
omnistrate-ctl docs json-schema service-plan

# The $sys.* catalog
omnistrate-ctl docs system-parameters

# Full-text search across every guide
omnistrate-ctl docs search "multi-zone high availability" --limit 5
```
None of these need `omnistrate-ctl login` (network access is still required). Add `-o json` for
machine-readable output.

### Account Management
```bash
# List cloud accounts
omnistrate-ctl account list

# Get account details
omnistrate-ctl account describe my-aws-account
```

### Service Lifecycle
```bash
# Build from compose
omnistrate-ctl build --file docker-compose-omnistrate.yaml --product-name "myservice"

# List service plan versions
omnistrate-ctl service-plan list-versions --service-id <service-id> --plan-id <plan-id>

# Create instance
omnistrate-ctl instance create --service myservice --environment prod --plan pro \
  --resource <resource> --cloud-provider aws --region us-east-1 --param-file ./params.json

# Check status
omnistrate-ctl instance describe <instance-id> --deployment-status --output json

# Get workflows
omnistrate-ctl workflow list --instance-id <instance-id> --output json

# Analyze workflow events
omnistrate-ctl workflow events <workflow-id> --output json
```

MCP equivalents, only on user request: `mcp__ctl__docs_compose_spec_search` /
`mcp__ctl__docs_system_parameters` (docs), `mcp__ctl__account_list` /
`mcp__ctl__account_describe`, `mcp__ctl__build_compose`,
`mcp__ctl__service_plan_list`, `mcp__ctl__instance_create`,
`mcp__ctl__instance_describe`, `mcp__ctl__workflow_list`,
`mcp__ctl__workflow_events`.

### Testing Expressions
```bash
# Test evaluate expressions
omnistrate-ctl instance evaluate <instance-id> <resource-key> --expression "$sys.deploymentCell.cloudProviderName"
```

---

## Additional Resources

- **Omnistrate Documentation**: `omctl docs search "<query>" --limit 15` (full-text) or https://docs.omnistrate.com
- **Compose Spec Reference**: `omctl docs compose-spec` to list tags, `omctl docs compose-spec "<tag>"` to read one (MCP `mcp__ctl__docs_compose_spec_search` is an optional alternative only on user request)
- **JSON Schemas**: `omctl docs json-schema` to list types, `omctl docs json-schema <type>` to fetch one — byte-identical to the published `service-spec-schema.json` / `compose-spec-schema.json` URLs
- **System Parameters**: `omctl docs system-parameters` (MCP `mcp__ctl__docs_system_parameters` is an optional alternative only on user request)
- **omnistrate-fde skill** (separate install): onboarding workflows for compose/helm/terraform/kustomize across all deployment models
- **omnistrate-sre skill** (separate install): systematic debugging of failed instances
