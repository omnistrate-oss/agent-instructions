# ServicePlanSpec Patterns Reference

This reference holds opinionated reference architectures and copyable building blocks for Plans built as ServicePlanSpecs. The building blocks come from operator-based database services that ran on Omnistrate: PostgreSQL with CloudNativePG, Kafka with Strimzi, ClickHouse with the Altinity operator, and MySQL with Percona XtraDB Cluster. Every account ID, host name, bucket, price and identifier in this file is a placeholder.

Use it with `SOLUTIONS_ARCHITECT_REFERENCE.md` §"ServicePlanSpec Architecture", which explains how to map artifacts to resources. This file shows what the result looks like.

Rules for using the examples:

- Confirm field names with `omctl docs json-schema service-plan` and behavior with `omctl docs search` before you copy a block. Statements marked "unconfirmed" were observed in running Plans or appear only in the schema.
- Replace every `<PLACEHOLDER>`. Do not invent account values. Ask the user for the account IDs and roles of the accounts that the Plan uses.
- The examples use AWS where a cloud-specific value is needed. Notes say which parts change on another cloud.
- The workflow examples are trimmed to the essentials. Keep the parameter threading complete when you adapt them: every value passes from `workflow.arguments.parameters` to the entrypoint inputs, then through each DAG task's `arguments`, then into the leaf template's inputs.

## Table of Contents

1. [Reference architectures](#reference-architectures)
2. [Plan header, billing and features](#plan-header-billing-and-features)
3. [Deployment-cell amenities](#deployment-cell-amenities)
4. [Network configuration](#network-configuration)
5. [DNS and endpoints](#dns-and-endpoints)
6. [Metrics](#metrics)
7. [Logs](#logs)
8. [Terraform resources for auxiliary services](#terraform-resources-for-auxiliary-services)
9. [Operator resource anatomy](#operator-resource-anatomy)
10. [System workflows](#system-workflows)
11. [Custom workflows](#custom-workflows)
12. [Clustered and multi-endpoint services](#clustered-and-multi-endpoint-services)
13. [Gotchas](#gotchas)

---

## Reference architectures

Each architecture below states the decisions that it makes, the reasons, and a Plan skeleton. Pick the one that matches the product, then fill it in with the building blocks in the later sections. A product that offers several deployment models builds one Plan per model from the same resources, because a Plan declares exactly one deployment block.

### Decisions that apply to every architecture

- **Stateful components run on operators.** The operator and its CRDs install once per deployment cell as amenities. Each instance is a custom resource that the Plan's system workflows create, modify, stop, start, back up, restore and delete.
- **Each instance owns its auxiliary cloud resources.** An internal Terraform resource per instance creates the instance's backup bucket and its credentials or role. Deleting the instance deletes them, so no orphaned buckets accumulate.
- **Every endpoint has a DNS name that the instance creates.** The workflow creates `type: LoadBalancer` Services or an Ingress with external-dns annotations. `endpointConfiguration` lists the same names for the portal and for health checks.
- **Network access is a create-time choice.** An API parameter selects private or public load balancers, and public access requires an allowlist of source ranges. A load balancer cannot switch between internal and internet-facing in place, so the parameter is `modifiable: false`.
- **Tenant isolation is a network policy.** The create workflow applies a policy that admits traffic from the instance's own pods, the platform's monitoring namespaces, and the load balancer, and denies traffic from other instances.
- **Validation proves each operation.** The `validation` system workflow, or a final task in each workflow, connects to the database after create, modify and restore.
- **Day-2 actions are custom workflows.** Switchover, user and topic management, and diagnostics are custom workflows with typed parameters and JSON results.
- **Billing follows usage.** Pods carry the `omnistrate.com/include-customer-billing` label, and volumes carry the `omnistrate.com/resource` label, so the usage meter attributes compute and storage to the instance.

### Hosted dedicated database service

Use this for a managed database or data system where each customer gets an isolated cluster in the provider's account.

Decisions:

- `hostedDeployment` with the provider's account values. Every instance runs in a provider-owned deployment cell.
- `CUSTOM_TENANCY`. Each instance gets its own namespace, CR and load balancers, and its pods are pinned to dedicated nodes with `omnistrate.com/dedicated` affinity or a per-instance node pool.
- Backups go to the instance's own bucket in the provider's account. The bucket and its scoped credentials come from an internal Terraform resource that the CR resource depends on.
- Endpoints default to private. Public access is opt-in with a mandatory allowlist.
- Customer logs and metrics are on, so customers see their own logs and dashboards in the portal.

```yaml
name: <Product> Hosted
tenancyType: CUSTOM_TENANCY
deployment:
  hostedDeployment:
    AwsAccountId: "<AWS_ACCOUNT_ID>"
    AwsBootstrapRoleAccountArn: "arn:aws:iam::<AWS_ACCOUNT_ID>:role/omnistrate-bootstrap-role"
features:
  INTERNAL:
    logs: {}
  CUSTOMER:
    logs: {}
    metrics:
      scrapeTargets: []          # see "Metrics"
services:
  - name: backupBucket           # internal Terraform: bucket + scoped credentials per instance
    internal: true
    terraformConfigurations: {}  # see "Terraform resources for auxiliary services"
  - name: Database               # the customer-facing resource
    dependsOn: [backupBucket]
    capabilities:
      backupConfiguration:
        backupRetentionInDays: 7
        backupPeriodInHours: 24
        snapshotBeforeDeletion: false
    compute: {}                  # node pool for per-instance platform pods
    apiParameters: []            # credentials, size, mode, networkAccess, allowedSourceRanges
    endpointConfiguration: {}    # writer and reader hosts
    operatorCRDConfiguration:
      helmChartDependencies: []  # marker only; the operator is a cell amenity
    systemWorkflows: {}          # create, modify, stop, start, delete, backup, deleteBackup, restore, failover
    customWorkflows: []          # switchover, describe members, user management
```

### Hosted multi-tenant application

Use this for an application that serves many customers from shared infrastructure, where each instance is a tenant record and a few per-tenant resources.

Decisions:

- `hostedDeployment`. The application's shared tier runs once per cell. A per-tenant resource creates only what each tenant needs, such as a database schema, a bucket prefix or a DNS name.
- The application ships as a Helm chart. Per-tenant setup runs in `customWorkflows` or in the chart's hooks, and `systemWorkflows.validation` checks that the tenant's endpoint answers.
- Each tenant gets a host name one label below the instance's host name, served by a shared Ingress with the per-instance wildcard certificate.
- Choose the tenancy type deliberately. The documented values include `OMNISTRATE_DEDICATED_TENANCY`, `OMNISTRATE_MULTI_TENANCY` and `CUSTOM_TENANCY`, and the choice decides whether instances share nodes. Read `omctl docs search "tenancyType"` before deciding.

### BYOC in the customer's cloud account

Use this when customers require the data and the workloads to stay in their own cloud account. This is the most common enterprise architecture.

Decisions:

- `byoaDeployment` with the values of the provider's AWS account that is designated as the Control Plane account. These values are required whatever cloud the customer uses. Ask the user which account that is.
- The Plan is a separate Plan from the hosted one, with the same resources and workflows. Only the deployment block, the licensing feature and the Terraform permissions differ.
- Licensing is on (`features.CUSTOMER.licensing`), because the software runs in an account the provider does not control.
- Instance data and backups stay in the customer's account. The per-instance Terraform resource runs in the customer's account with the Terraform execution identity that account onboarding creates. List every extra permission that the Terraform stacks need under `features.CUSTOM_TERRAFORM_POLICY`, so that onboarding grants them. Keep the policy to the resources the stacks create.
- Endpoints default to private (`networkingType: PRIVATE`), because customers reach the service from their own VPC. Offer public access only with an allowlist.
- Provider-side logs go to the provider (`features.INTERNAL.logs`). Customer logs use `provider: native`, which writes to the customer's own cloud logging service.
- Nothing in the data plane calls back into the provider's account. A provider-side action, such as recording a license or creating a record in the provider's DNS zone, is a control-plane-side Terraform resource (see "BYOC with provider-side resources").
- The upgrade cadence is slower than hosted, because changes reach customer cells through the control plane. Keep the operator and amenity versions in the org-level amenity template, so one change rolls out to every cell.

```yaml
name: <Product> BYOC
tenancyType: CUSTOM_TENANCY
deployment:
  byoaDeployment:
    AwsAccountId: "<CONTROL_PLANE_AWS_ACCOUNT_ID>"
    AwsBootstrapRoleAccountArn: "arn:aws:iam::<CONTROL_PLANE_AWS_ACCOUNT_ID>:role/omnistrate-bootstrap-role"
features:
  CUSTOMER:
    licensing:
      licenseExpirationInDays: 7 # optional; the license renews while the subscription is active
    logs:
      provider: native           # customer logs to the customer's cloud logging
  INTERNAL:
    logs: {}
  CUSTOM_TERRAFORM_POLICY:
    policies:
      aws: |
        {
          "Version": "2012-10-17",
          "Statement": [
            {
              "Effect": "Allow",
              "Action": ["s3:CreateBucket", "s3:DeleteBucket", "s3:PutBucket*", "s3:GetBucket*", "s3:ListBucket"],
              "Resource": "arn:aws:s3:::*-db-backup"
            },
            {
              "Effect": "Allow",
              "Action": ["iam:CreateRole", "iam:DeleteRole", "iam:PutRolePolicy", "iam:DeleteRolePolicy", "iam:GetRole", "iam:TagRole"],
              "Resource": "arn:aws:iam::*:role/*-db-backup"
            }
          ]
        }
services:
  - name: backupBucket           # runs in the customer's account
    internal: true
    terraformConfigurations: {}
  - name: Database
    dependsOn: [backupBucket]
    # same resource as the hosted Plan
```

Customer onboarding for this Plan:

1. The customer runs the onboarding command that `omnistrate-ctl account customer create` prints for their cloud. It creates the bootstrap role, the Terraform execution identity with the custom policy, and the network.
2. The provider creates instances with `--customer-account-id`.
3. The first instance in a region creates the deployment cell and installs the amenities, so the first create takes longer than later ones.

### BYO-VPC

Use this when the customer requires the deployment cell inside a VPC they already own.

Decisions:

- The same Plan as BYOC in the customer's account. BYO-VPC is a property of the customer's account onboarding (`cloud_provider_native_network_id`), not of the Plan.
- The customer controls routes, egress and DNS resolution in the VPC. Design the service so that it needs only the egress that the customer's VPC requirements list, which is documented in `DEPLOYMENT_MODELS_REFERENCE.md` in the FDE skill.
- Endpoints stay private. Clients in the same VPC, or in peered VPCs, reach the internal load balancers directly.

### BYOC with PrivateLink

Use this when the customer forbids any public exposure of the deployment.

Decisions:

- The same Plan as BYOC in the customer's account, onboarded with `--private-link`. Control traffic between the cell and the control plane uses AWS PrivateLink.
- Every endpoint is private. Do not offer a public access parameter in this Plan.
- Images come from a registry that is reachable over private networking. See the private registry guidance with `omctl docs search "BYOC PrivateLink private registries"`.
- Health checks and metrics run inside the cell, so they work without public endpoints. Confirm that the network policy admits the platform's monitoring namespaces.

### BYOC with provider-side resources (split architecture)

Use this when a BYOC Plan must also change something the provider owns: a DNS record in the provider's zone, a license or entitlement record, an allowlist on a provider API, or a role that the customer's workload assumes in the provider's account.

Decisions:

- Put each provider-side action in its own internal Terraform resource with `deploymentTarget.account: ControlPlane`. It runs on the Omnistrate-generated control plane cluster in the provider's account.
- Keep everything that belongs to the customer's instance in the data plane: buckets, roles for the workload, and the database itself.
- Pass values across the boundary only through Terraform outputs and API parameters. The data plane resource lists the control plane resource in `dependsOn` and reads `{{ $<resource>.out.<key> }}`.
- Give the control plane resource the narrowest identity that works. On AWS it can assume a role through a templated `terraformExecutionIdentity` with exactly one `{{ $var.<key> }}` or `{{ $sys.<path> }}` reference.

```yaml
services:
  - name: providerRegistration   # provider account: DNS record and license record
    internal: true
    deploymentTarget:
      account: ControlPlane
    terraformConfigurations:
      configurationPerCloudProvider:
        aws:
          terraformPath: /terraform/provider-registration
          gitConfiguration:
            repositoryUrl: https://github.com/<org>/<infra-repo>.git
            reference: refs/tags/<version>
          requiredOutputs:
            - key: license_id
              exported: true
  - name: backupBucket           # customer account
    internal: true
    terraformConfigurations: {}
  - name: Database
    dependsOn: [providerRegistration, backupBucket]
    # reads {{ $providerRegistration.out.license_id }} and {{ $backupBucket.out.<key> }}
```

### BYOC-K8s on a customer-managed cluster

Use this when the customer standardizes on their own Kubernetes clusters and does not grant a cloud account.

Decisions:

- Omnistrate provisions no cloud infrastructure. The customer's cluster provides storage classes, ingress, load balancers and DNS. Validate them during onboarding and parameterize the storage class.
- Install operators only after checking whether the customer already runs the same operator. CRDs are cluster-scoped, and a second install of the same CRDs conflicts. See §11 of `OPERATOR_ONBOARDING_REFERENCE.md` in the operator skill.
- Endpoints default to `$sys.network.internalClusterEndpoint` with `networkingType: PRIVATE`. Use the external endpoint with `networkingType: PUBLIC` only when the customer's cluster has a working load balancer.
- Backups go to an object store that the customer supplies. Make the backup target an API parameter.
- Licensing is on.
- A Plan can also create the customer's cluster itself with a control-plane-side Terraform resource that installs the dataplane agent. Use that pattern when customers want a turnkey cell in an environment that the provider can reach with credentials the customer grants. `BYOC_K8S_REFERENCE.md` in the FDE skill has the full example.

### Air-gapped

Use this for regulated or disconnected environments.

Decisions:

- `onPremDeployment` and an installer artifact. Images are embedded with `INSTALLER_EMBED`, so nothing reaches the internet at install time.
- Licensing is enforced offline, and the license does not rotate on its own. Plan a license refresh with each upgrade.
- Backup and pre-upgrade snapshots run through action hooks that write to storage the customer controls.
- Do not depend on Terraform, provider-side resources, remote telemetry or automatic image pulls. Confirm what the installer supports with `omctl docs search "on-prem installer"`.

### Choosing between the architectures

| Requirement | Architecture |
|---|---|
| Fastest path to market, the provider operates everything | Hosted dedicated, or hosted multi-tenant for many small tenants |
| Data must stay in the customer's cloud account | BYOC in the customer's account |
| The deployment must sit in a VPC the customer owns | BYO-VPC |
| No public exposure at all | BYOC with PrivateLink |
| The customer runs its own Kubernetes | BYOC-K8s |
| The provider must also change provider-owned assets per instance | Add a control-plane-side resource to the chosen architecture |
| No network connectivity to the provider | Air-gapped |

---

## Plan header, billing and features

```yaml
name: Postgres Hosted
tenancyType: CUSTOM_TENANCY
deployment:
  hostedDeployment:
    # Cloud-specific account fields go here, for example:
    AwsAccountId: "<AWS_ACCOUNT_ID>"
    AwsBootstrapRoleAccountArn: "arn:aws:iam::<AWS_ACCOUNT_ID>:role/omnistrate-bootstrap-role"
# Customers pay for the vCPUs and memory of the nodes that run pods labelled
# omnistrate.com/include-customer-billing, and for the provisioned volumes.
# A stopped instance pays only for storage.
pricing:
  - dimension: cpu
    unit: cores
    timeUnit: hour
    price: <PRICE_PER_VCPU_HOUR>
  - dimension: memory
    unit: GiB
    timeUnit: hour
    price: <PRICE_PER_GIB_HOUR>
  - dimension: storage
    unit: GiB
    timeUnit: hour
    price: <PRICE_PER_GIB_STORAGE_HOUR>
billingProviders:
  - name: stripe
    enablePaywall: false   # true in production, so an instance needs a payment method first
    isDefault: true
features:
  INTERNAL:
    logs:
  CUSTOMER:
    logs:
services:
  - name: backupBucket
    # ...
  - name: CNPG
    # ...
```

The `hostedDeployment` fields depend on the cloud. The rest of the header is cloud-neutral.

## Deployment-cell amenities

### What they are

A deployment cell is the Kubernetes cluster that Omnistrate runs in a region and account. Amenities are cluster-level components that Omnistrate installs once per cell, independently of any instance (docs). There are two groups (docs):

- `managedAmenities`: Helm charts that Omnistrate configures and maintains. A managed amenity entry has `name`, `description` and `type: Helm` and no `properties`.
- `customAmenities`: components that the SaaS provider configures. A custom amenity has type `Helm` or `KubernetesManifest`. The docs list no other custom amenity type.

The docs list these managed amenities as defaults on every cloud: Observability Prometheus (Prometheus, Grafana, Loki, Tempo, with Grafana Alloy collectors), Headlamp, External DNS, Cert Manager, Nginx Ingress Controller and Cluster Autoscaler. Cloud-specific defaults include EBS, EFS and S3 CSI drivers and the AWS Load Balancer Controller on AWS, IP Masq Agent and KEDA on GCP, an NVIDIA device plugin on Azure and a CoreDNS addon on OCI. NVIDIA DCGM Exporter is installed on any cloud when the cell has NVIDIA GPU node pools, and it feeds GPU metrics into the observability stack (docs). The observed template also lists a `Cost Insight Prometheus` managed amenity, which the docs table does not list (unconfirmed).

A cluster-scoped Kubernetes operator that serves many tenant instances belongs in a custom amenity, so that the operator is upgraded once per cell instead of once per instance (docs, `build-guides/build-from-operators`). The docs also state that a chart or operator must not assume Prometheus Operator, Alertmanager, Grafana or custom exporters exist for its workload; such components belong in amenities (docs, `operate-guides/monitoring`).

### Custom amenity fields

| Field | Required | Meaning (docs) |
| --- | --- | --- |
| `name` | Yes | Unique name within the template. |
| `description` | No | Human-readable description. |
| `type` | Yes | `Helm` or `KubernetesManifest`. |
| `properties` | Yes | Type-specific configuration. |
| `dependsOn` | No | Names of amenities that must finish installing first. It is a top-level field, outside `properties`. |
| `disable` | No | An expression evaluated per cell. The amenity is skipped when it renders to `true`. Managed amenities also accept `disable`. |

Helm `properties` (docs): `ChartName`, `ChartVersion`, `ChartRepoName` and `ChartRepoURL` are required. `CredentialsProvider`, `DefaultNamespace`, `ChartValues`, `LayeredChartValues` and `ReleaseName` are optional. `ReleaseName` lets one template install the same chart twice. The property keys are PascalCase, unlike the camelCase keys of `helmChartConfiguration` in a Plan spec.

KubernetesManifest `properties` (docs): `manifests` is a non-empty list. Each entry has exactly one of `def` (an inline manifest) or `file` (a path relative to the template file). The CLI converts `file` entries to `def` entries before it sends the template to the API.

### Template scope and commands

By default Omnistrate keeps one configuration template per cloud provider for the organization. The `--environment` flag of `update-config-template` accepts an environment type such as `GLOBAL`, `PROD` or `STAGING` and defaults to `GLOBAL` (CLI help). Per-environment templates require a request to Omnistrate support (docs).

```bash
# Generate a starting template that lists the amenities available on a cloud.
omnistrate-ctl deployment-cell generate-config-template --cloud aws --output template-aws.yaml

# Show the organization template, or the configuration of one cell.
omnistrate-ctl deployment-cell describe-config-template --cloud aws
omnistrate-ctl deployment-cell describe-config-template --id <cell-id> --output json

# Save the organization template for a cloud.
omnistrate-ctl deployment-cell update-config-template --cloud aws -f template-aws.yaml

# Give one cell its own configuration, or sync it to the organization template.
omnistrate-ctl deployment-cell update-config-template --id <cell-id> -f custom-config.yaml
omnistrate-ctl deployment-cell update-config-template --id <cell-id> --sync-with-template

# Install or remove what the pending changes describe.
omnistrate-ctl deployment-cell apply-pending-changes --id <cell-id>
omnistrate-ctl deployment-cell apply-pending-changes -i <cell-id> --force   # skips the confirmation prompt
```

Updating the organization template does not change existing cells. Each existing cell needs `update-config-template --id <cell-id> --sync-with-template` followed by `apply-pending-changes` (docs). New cells receive the template that is current when they are created (docs, implied by the template model). A template change therefore needs a rollout step per cell, and a cell that was created before an amenity was added will not have that amenity until it is synced. The observed template records this explicitly: an operator added after two cells existed was "not synced to them".

The docs reference a JSON schema for the amenities file, `deployment-cell-amenities-spec-schema.json`, which IDEs with the YAML Language Server can use through a `# yaml-language-server: $schema=<schema URL>` comment on the first line.

To debug a stuck sync (docs):

```bash
omnistrate-ctl deployment-cell workflow list <cell-id>
omnistrate-ctl deployment-cell workflow events <cell-id> <workflow-id>
omnistrate-ctl deployment-cell update-kubeconfig <cell-id> --role cluster-admin --kubeconfig /tmp/kubeconfig
KUBECONFIG=/tmp/kubeconfig helm ls -A
```

### Ordering with dependsOn

Custom amenities install in parallel by default (docs). `dependsOn` guarantees that every listed amenity has finished installing before the dependent one starts. The rules (docs):

- Each value must be the exact `name` of another amenity in the same template, custom or managed.
- A Helm amenity can depend on a KubernetesManifest amenity and the reverse.
- Chains and multiple dependencies are allowed. Cycles, unknown names and `dependsOn` on a managed amenity are rejected when the template is saved.
- If a dependency fails, its dependents fail. Running `apply-pending-changes` again retries the whole tree.
- A skipped (disabled) amenity is removed from the `dependsOn` lists of the others, so its dependents still install.

### Conditional amenities and cell context

`disable` and chart values are rendered with the cell's system parameters (docs). Useful parameters include `$sys.deploymentCell.isImported`, `$sys.deploymentCell.accountTags["<key>"]`, `$sys.deploymentCell.region`, `$sys.deploymentCell.subNetworks`, `$sys.deploymentCell.cloudProviderNetworkID` and `$sys.deploymentCell.ID`. A `disable` expression that references a tag missing from the account fails the sync for that cell, so a tag used for this must be set on every account (docs). `LayeredChartValues` layers can carry a `scope` keyed on tags with dot notation; a scope that references a missing tag only skips that layer (docs). The observed template also uses a provider-specific cell parameter of the form `$sys.deploymentCell.<cloud>.projectID`, which the docs table does not list (unconfirmed).

### Secrets in amenities

Amenities read Omnistrate environment secrets with `$secret.<NAME>` (docs). The CLI sets them per environment type:

```bash
omnistrate-ctl secret set dev  <SECRET_NAME> --value-file ./value.txt
omnistrate-ctl secret set prod <SECRET_NAME> --value-file ./value.txt
```

The docs page `dev-ops-guides/secrets` shows `omnistrate-ctl secret create --name ... --environment-type PROD`, but the current CLI exposes `secret set <environment-type> <name> [value]`; the docs example is out of date relative to the CLI. The observed template sets each secret in both the dev and prod environments, because a cell can belong to either.

The docs warn that a manifest token cannot chain a secret lookup with another transform. A value such as `base64(user:password)` must be precomputed into one secret (docs). Removal and rollback also render KubernetesManifest amenities, so an unresolvable expression can block the delete or revert workflow (docs). Keep manifest amenities deletion-safe.

### Placement on system nodes

Omnistrate creates a system node pool that is separate from the Plan node pools (docs). Operators and controllers installed as amenities need node affinity to `omnistrate.com/control-plane` and a toleration for `CriticalAddonsOnly` to run there (docs). The observed template also tolerates `components.gke.io/gke-managed-components` on GKE cells and sets `priorityClassName: system-cluster-critical` on operators.

### Generic example template

This example installs a cluster-scoped operator chart, a CRD chart and a controller for a Karpenter-style cluster autoscaler with one NodePool. The NodeClass kind and its fields are provider-specific; the example uses placeholders for them.

```yaml
# yaml-language-server: $schema=<deployment-cell-amenities-spec-schema URL from the docs>

managedAmenities:
  - name: Observability Prometheus
    description: Observability Prometheus
    type: Helm
  - name: External DNS
    description: External DNS
    type: Helm
  - name: Cert Manager
    description: Cert Manager
    type: Helm
  - name: Nginx Ingress Controller
    description: Nginx Ingress Controller
    type: Helm
  - name: Headlamp
    description: Headlamp Kubernetes Dashboard
    type: Helm

customAmenities:
  # A cluster-scoped database operator, once per cell, watching every namespace.
  - name: example-db-operator
    description: Database operator installed once per deployment cell.
    type: Helm
    properties:
      ChartName: example-db-operator
      ChartVersion: 1.2.3
      ChartRepoName: example
      ChartRepoURL: https://charts.example.com
      DefaultNamespace: example-db-operator
      ChartValues:
        watchAllNamespaces: true
        image:
          registry: registry.example.com
          repository: mirror/example-db-operator
          digest: sha256:<digest>
        priorityClassName: system-cluster-critical
        affinity:
          nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              nodeSelectorTerms:
                - matchExpressions:
                    - key: omnistrate.com/control-plane
                      operator: Exists
        tolerations:
          - key: CriticalAddonsOnly
            operator: Exists
            effect: NoSchedule

  # Namespace and credentials for the autoscaler controller.
  - name: autoscaler-namespace
    description: Namespace for the cluster autoscaler controller
    type: KubernetesManifest
    properties:
      manifests:
        - def:
            apiVersion: v1
            kind: Namespace
            metadata:
              name: karpenter

  - name: autoscaler-credentials
    description: Cloud credentials from an Omnistrate environment secret
    type: KubernetesManifest
    dependsOn:
      - autoscaler-namespace
    properties:
      manifests:
        - def:
            apiVersion: v1
            kind: Secret
            metadata:
              name: autoscaler-credentials
              namespace: karpenter
            type: Opaque
            stringData:
              credentials.json: "$secret.AUTOSCALER_CREDENTIALS_JSON"

  # CRDs as their own release, so that the controller upgrade cannot remove them.
  - name: autoscaler-crd
    description: Karpenter core and provider CRDs, version-matched to the controller
    type: Helm
    dependsOn:
      - autoscaler-namespace
    properties:
      ChartName: karpenter-crd
      ChartVersion: 1.0.0
      ChartRepoName: example-karpenter
      ChartRepoURL: oci://registry.example.com/charts
      DefaultNamespace: karpenter
      ReleaseName: autoscaler-crd

  - name: autoscaler-controller
    description: Karpenter controller pinned to Omnistrate system capacity
    type: Helm
    dependsOn:
      - autoscaler-crd
      - autoscaler-credentials
    properties:
      ChartName: karpenter
      ChartVersion: 1.0.0
      ChartRepoName: example-karpenter
      ChartRepoURL: oci://registry.example.com/charts
      DefaultNamespace: karpenter
      ReleaseName: autoscaler
      ChartValues:
        replicas: 1
        serviceMonitor:
          enabled: false
        affinity:
          nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              nodeSelectorTerms:
                - matchExpressions:
                    - key: omnistrate.com/control-plane
                      operator: Exists
                    # Keep the controller off the nodes it manages.
                    - key: karpenter.sh/nodepool
                      operator: DoesNotExist
        tolerations:
          - key: CriticalAddonsOnly
            operator: Exists

  # The NodeClass and NodePools that Plans select by label.
  - name: autoscaler-capacity
    description: Node pools for database workloads
    type: KubernetesManifest
    dependsOn:
      - autoscaler-controller
    properties:
      manifests:
        - def:
            apiVersion: karpenter.<provider>.sh/v1alpha1
            kind: <ProviderNodeClass>
            metadata:
              name: general-cpu
            spec:
              region: $sys.deploymentCell.region
              subnetID: $sys.deploymentCell.subNetworks[0]
              osDiskSizeGiB: 100
        - def:
            apiVersion: karpenter.sh/v1
            kind: NodePool
            metadata:
              name: general-cpu-4vcpu-16gb
            spec:
              limits:
                cpu: "64"
                memory: 256Gi
              disruption:
                consolidationPolicy: WhenEmpty
                consolidateAfter: 5m
                budgets:
                  - nodes: "1"
              template:
                metadata:
                  labels:
                    omnistrate.com/managed-by: omnistrate
                    workload.example.com/pool: general-cpu-4vcpu-16gb
                spec:
                  expireAfter: Never
                  # The CNI taints new nodes until its agent is ready. Declaring the
                  # taint as a startup taint stops the autoscaler from launching a
                  # second node for the same pending pods.
                  startupTaints:
                    - key: node.cilium.io/agent-not-ready
                      value: "true"
                      effect: NoSchedule
                  # Only pods that tolerate this taint can trigger a scale-up.
                  taints:
                    - key: omnistrate.com/dedicated
                      value: db
                      effect: NoSchedule
                  nodeClassRef:
                    group: karpenter.<provider>.sh
                    kind: <ProviderNodeClass>
                    name: general-cpu
                  requirements:
                    - key: kubernetes.io/arch
                      operator: In
                      values: [amd64]
                    - key: karpenter.sh/capacity-type
                      operator: In
                      values: [on-demand]
                    - key: node.kubernetes.io/instance-type
                      operator: In
                      values: [<instance-type>]
```

### Ordering and gotchas

These points come from comments in the observed template and from the matching Plan specs (observed).

- The order is namespace, then credentials and RBAC, then CRDs, then controller, then NodeClass and NodePools. Each step names the previous one in `dependsOn`, because the NodePool kinds do not exist until the CRD release is installed.
- The CRD chart is a separate release with its own `ReleaseName`. The version of the CRD chart must match the controller version.
- The controller needs node affinity that excludes the nodes it manages (`karpenter.sh/nodepool DoesNotExist`), so that it never runs on capacity it can consolidate away.
- A NodePool that has no taint can be triggered by any unschedulable pod in the cell. The observed template added a dedicated taint after a per-instance platform pod caused the autoscaler to launch a VM. Only the database pods tolerate the taint.
- A CNI that taints new nodes until its agent is ready needs that taint listed as a startup taint. Without it the autoscaler treats the new node as unschedulable and launches a second node.
- `serviceMonitor.enabled: false` is set on the controller chart. Whether the Observability Prometheus amenity installs the Prometheus Operator CRDs that a ServiceMonitor needs is unconfirmed.
- Operators that serve every tenant must watch every namespace (`watchAllNamespaces`, `watchAnyNamespace` or a `".*"` namespace pattern, depending on the chart), because each instance runs in its own namespace (`{{ $sys.id }}`).
- The observed template disables chart telemetry and pins every image by digest from a mirror registry.
- A chart whose pre-install hook applies CRDs with kubectl runs a hook Job; that Job also needs the system-node affinity and toleration, or it can stay Pending on a cell with tainted workload nodes.
- An operator that issues webhook certificates through cert-manager can rely on the Cert Manager managed amenity. Listing the managed amenity in `dependsOn` is allowed and prevents its removal while the custom amenity needs it (docs).
- Plans select a pool by label (in the running Plans, a `karpenterNodePool` API parameter rendered into node affinity and a matching toleration).

## Network configuration

### network.ports

`services[].network` (docs, plan-spec "Network schema"; schema):

| Field | Meaning |
| --- | --- |
| `ports` | Ports and port ranges, for example `5432` or `"8000-8100"`. |
| `namedPorts` | A map of names to ports or ranges, for example `postgresql: 5432`. |
| `allowedIPRanges`, `allowedIPRangesAPIParam` | Present in the schema. The plan-spec docs do not describe them (unconfirmed). |

```yaml
services:
  - name: Database
    network:
      ports:
        - 5432
```

List only the ports that clients use. Cluster-internal ports such as replication or inter-broker ports do not belong here (FDE skill guidance).

### loadBalancers.https (L7)

`loadBalancers` is a Plan-level block (schema `OmnistrateLoadBalancer`). An L7 entry has `name`, `description`, `enableCustomDNS` and `paths`. Each path has `associatedResourceKey`, `path`, `backendPort` and `targetKubernetesServiceName` (docs).

```yaml
loadBalancers:
  https:
    - name: api
      description: HTTPS endpoint for the API
      enableCustomDNS: true
      paths:
        - associatedResourceKey: API Server        # the Resource name in the spec
          targetKubernetesServiceName: api-server  # the Service that the chart creates
          path: /
          backendPort: 8080
```

`enableCustomDNS` on an L7 load balancer and the `customDNS` capability on the associated Resource are mutually exclusive (docs). `features.INTERNAL.certificateAuthority.type: none` cannot be used in a Plan that has an L7 load balancer (docs).

### loadBalancers.tcp (L4)

An L4 entry has `name`, `description` and `ports`. Each port has `associatedResourceKeys` (a list), `ingressPort` and `backendPort` (docs).

```yaml
loadBalancers:
  tcp:
    - name: writer
      description: TCP endpoint for the writer
      ports:
        - associatedResourceKeys:
            - Database
          ingressPort: 5432
          backendPort: 5432
```

The running Plans use neither block. Each instance creates its own `type: LoadBalancer` Services from its workflows, annotated for external-dns, and publishes them through `endpointConfiguration` (see "DNS and endpoints").

### endpointConfiguration

`services[].endpointConfiguration` is a map from an endpoint name to these fields (schema `EndpointConfiguration`):

| Field | Type | Meaning |
| --- | --- | --- |
| `host` | string | The host name shown to customers and health-checked. Usually `$sys.network.externalClusterEndpoint` or a hyphen-prefixed form of it (docs). |
| `ports` | list of integers | The ports of the endpoint (docs). |
| `portExpressions` | list of strings | Present in the schema. The docs do not describe it; it presumably holds templated port values (unconfirmed). |
| `primary` | boolean | Marks the main endpoint of the Resource (docs examples). |
| `networkingType` | string | `PUBLIC` means the endpoint is intended to be reachable over a public network path. `PRIVATE` means the endpoint is intended for private connectivity (docs). The schema does not restrict the value. |
| `disableMonitoring` | boolean | Present in the schema. The docs do not describe it; the name suggests it turns off the endpoint health check (unconfirmed). |

`endpointConfiguration` does not create a Service, an Ingress, a load balancer or a DNS record. It describes what Omnistrate shows to customers. Endpoint information appears only once the host resolves (docs, `build-guides/build-from-helm#status-monitoring-and-endpoints`). An endpoint that never resolves keeps the instance in DEPLOYING (FDE skill guidance).

```yaml
services:
  - name: Database
    endpointConfiguration:
      writer:
        host: "$sys.network.externalClusterEndpoint"
        ports:
          - 5432
        primary: true
        networkingType: PRIVATE
      reader:
        host: "reader-{{ $sys.network.externalClusterEndpoint }}"   # {{ }} is needed for concatenation
        ports:
          - 5432
        primary: false
        networkingType: PRIVATE
```

In the running Plans `networkingType` is a static label. An API parameter selects at create time whether the load balancers get private or public addresses, and the host names are the same in both modes. What the platform does with `networkingType` beyond display is unconfirmed.

### Capabilities related to networking

`services[].capabilities` (schema `Capabilities`). The plan-spec "Capabilities schema" section documents only `enableMultiZone` and `enableCustomZone`; the descriptions below come from the Compose `x-omnistrate-capabilities` docs, which use the same names.

| Field | Shape | Meaning |
| --- | --- | --- |
| `customDNS` | object | Enables endpoint aliases for the Resource. Plan spec form: `TargetKubernetesService: {TargetName, TargetPort}`. Compose form: `targetPort`. The schema also lists top-level `Name` and `TargetPort` keys whose use is unconfirmed (docs, schema). |
| `enableStableEgressIP` | boolean | Gives the Resource a stable egress IP for allow-listing by external services (docs). |
| `enableClusterLoadBalancer` | boolean | Present in the schema only. No docs result describes it (unconfirmed). |
| `enableNodeLoadBalancer` | boolean | Present in the schema only. No docs result describes it (unconfirmed). |
| `enableEndpointPerReplica` | boolean | Appears in Compose examples with replicated databases. The docs give no description; the name indicates one endpoint per replica (unconfirmed). |
| `networkType` | string | `PUBLIC` or `INTERNAL`, default `PUBLIC` (docs, Compose comment). |
| `httpReverseProxy` | object `{targetPort}` | Puts an Omnistrate HTTP reverse proxy in front of the Resource port (docs, Resource Linking example). The certificate authority docs refer to "a resource configured for reverse-proxy TLS termination", which indicates the proxy terminates TLS. |
| `sidecars` | map | Extra containers per Resource, each with `imageNameWithTag` and optional `securityContext`, entry point and limits (docs, Compose). |
| `serviceAccountPolicies` | map | Cloud permissions for the Resource identity. AWS: `MSK_CONNECT`, `SECRETS_MANAGER`, `LAMBDA`, `SQS`. GCP: `WORKLOAD_IDENTITY_IAM_BINDING` (docs, Compose). |

```yaml
services:
  - name: web
    capabilities:
      enableStableEgressIP: true
      customDNS:
        TargetKubernetesService:
          TargetName: web
          TargetPort: 80
```

Two values for an "internal" network exist in the docs: `networkingType: PRIVATE` on an endpoint and `networkType: INTERNAL` as a capability. Use `PRIVATE` for an endpoint. `INTERNAL` belongs only to the `networkType` capability.

### Customer Networks

`features.CUSTOM_NETWORKS` enables Customer Networks for a Plan (docs, `runtime-guides/customer-networks`). It cannot be changed after the Plan is created.

```yaml
features:
  CUSTOM_NETWORKS:
```

- A Customer Network is a CIDR range for one cloud provider and region, owned by one customer.
- Instances that use the same Customer Network are co-located on one cell and share its network. Instances of different customers are never co-located.
- Each Customer Network can result in its own cell, which can raise infrastructure cost significantly.
- Use RFC1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
- VPC peering is available for BYOC and for hosted Plans with Customer Networks. The customer initiates the peering and the network owner accepts it; CIDRs must not overlap; Azure is not supported (docs, `tenant-management/private-networking`).

### BYO-VPC

In BYOC mode a customer can bring an existing VPC by passing its ID in the `cloud_provider_native_network_id` input parameter at instance creation (docs, `build-guides/byoc-deployment`). AWS requirements (docs): DNS hostnames and resolution enabled, a public NAT gateway reachable from the private subnets, auto-assign public IPv4 on public subnets, and the subnet tags `kubernetes.io/role/internal-elb=1` (private) and `kubernetes.io/role/elb=1` (public). Amenities and Plans can address the imported subnets with `$sys.deploymentCell.subnetByTag["key=value"]` and `$sys.deploymentCell.customRoleSubnets["role"]`, which reads subnets tagged `omnistrate.com/subnet-custom-role=<role>` (docs).

### PrivateLink

The PrivateLink docs (`build-guides/byoc-privatelink`) describe a private control path for BYOC: the agent in the customer account reaches the Omnistrate control plane through an interface VPC endpoint, and the control plane adds the customer account to the endpoint service's allowed principals. The imported VPC and its workload subnets are tagged `omnistrate.com/managed-by=omnistrate`, need DNS enabled, need approved egress or an endpoint-only connectivity set, and need the management interface endpoint; a different region needs `--service-region` (docs). This feature covers control-plane traffic. Customer access to instance endpoints over PrivateLink is not described in the docs results (unconfirmed), so a PrivateLink Plan should publish private endpoints, for example `networkingType: PRIVATE` with internal load balancers.

### Private and public modes

These patterns come from the running Plans (observed).

- An API parameter (for example `networkAccess` with `private` and `public`, not modifiable after create) selects whether each endpoint Service is an internal or an external load balancer. A Service cannot switch between internal and external in place.
- A second parameter holds allowed source CIDRs, which are rendered into `loadBalancerSourceRanges`. The list always starts with `0.0.0.0/32`, which matches no client, because an empty list in Kubernetes allows every source.
- `allocateLoadBalancerNodePorts: false` is set, because NodePorts bypass `loadBalancerSourceRanges` with the CNI in the running cells.
- The CNI in the running cells skips `loadBalancerSourceRanges` for traffic from inside the cluster. A per-instance network policy denies ingress from other namespaces and admits the instance namespace, the operator namespace, the endpoint monitoring namespace and the observability namespace.
- TLS is required in both modes, with the instance wildcard certificate (see "DNS and endpoints").

### $sys.network parameters

The docs (`build-guides/system-parameters`) list these parameters:

| Parameter | Meaning |
| --- | --- |
| `$sys.network.externalClusterEndpoint` | External endpoint of the cluster (the per-instance host name). |
| `$sys.network.internalClusterEndpoint` | Internal endpoint of the cluster. |
| `$sys.network.externalPorts["<port>"]` | External port mapped from a Resource port. |
| `$sys.network.domainSuffix` | DNS domain suffix used for deployment endpoints. |
| `$sys.network.customDNS` | The configured custom DNS name, or `externalClusterEndpoint` when none is set. |
| `$sys.network.namedPorts["<name>"].port` and `.portsRange.StartPort` / `.EndPort` | Values of `namedPorts`. |
| `$sys.network.node.*` and `$sys.network.nodes[i].*` | Per-node `internalEndpoint`, `externalEndpoint`, `externalPorts`, `availabilityZone.code` and `.id`, `internalIP`, `hostIP`, `subnetID`, `networkID` and `cidrRange`. |
| `$sys.network.availabilityZones[i].code` and `.id` | Zones of the instance. |
| `$sys.network.internalClusterServerlessEndpoint.*` and `externalClusterServerlessEndpoint.*` | `endpointName`, `openPorts[i]` and `partitionID` for serverless endpoints. |

A bare value such as `host: $sys.network.externalClusterEndpoint` needs no braces. Concatenation needs `{{ }}`, as in `"reader-{{ $sys.network.externalClusterEndpoint }}"` (docs examples; FDE skill guidance).

The observed restore workflow found that `$sys.network.externalClusterEndpoint` does not resolve during a restore, which failed the workflow with "unresolved workflow input parameters" (observed, unconfirmed). The workaround builds the host name from `$sys.targetInstanceId`, `$sys.deploymentCell.ID`, `$sys.deploymentCell.region` and fixed values. In the same context `$sys.deployment.resourceID` resolved to the ID of a different Resource of the Plan.

### Private and public load balancers from one parameter

The workflow arguments pick the annotation with `$func.if`. This AWS-flavoured example uses the AWS Load Balancer Controller scheme annotation:

```yaml
              - name: networkAccess
                value: '{{ $func.if($func.equals($var.networkAccess, "public"), "public", "private") }}'
              - name: lbAnnotationKey
                value: "service.beta.kubernetes.io/aws-load-balancer-scheme"
              - name: lbAnnotationValue
                value: '{{ $func.if($func.equals($var.networkAccess, "public"), "internet-facing", "internal") }}'
              # Passed raw: $func splits its arguments at commas, so a list of
              # ranges cannot pass through $func.if.
              - name: sourceRanges
                value: "{{ $var.allowedSourceRanges }}"
              - name: externalClusterEndpoint
                value: "{{ $sys.network.externalClusterEndpoint }}"
```

On a cloud whose internal load balancer annotation must be absent for a public load balancer, select the annotation key as well as the value with `$func.if`, and use a harmless key such as `omnistrate.com/network-access: public` in public mode.

### Source range rules

- Kubernetes treats an empty `loadBalancerSourceRanges` list as "allow every source", so the plan always prepends `0.0.0.0/32`, which matches no client.
- The mode guard task rejects `networkAccess: public` when `allowedSourceRanges` is empty, so a public endpoint always has at least one real range.
- A private endpoint receives the same list, which only contains `0.0.0.0/32` when the customer leaves the field empty; the internal load balancer still accepts in-cell traffic because Cilium does not apply source ranges to traffic from inside the cluster (see "Monitoring, logs and network isolation" for the network policy that covers this).
- The plan also patches `spec.managed.services` in a separate task after the apply, because a server-side apply of an existing CNPG Cluster left the Service list unchanged.

### Network access in the clustered services

Each plan has a create-only `networkAccess` parameter (`private` or `public`) and a modifiable `allowedSourceRanges` parameter. Every client Service is a `LoadBalancer` with these settings:

```yaml
spec:
  type: LoadBalancer
  # No NodePorts: a NodePort on a node with a public address bypasses the source ranges.
  allocateLoadBalancerNodePorts: false
  # 0.0.0.0/32 matches no client and keeps the list non-empty, because an empty
  # list admits every source. An empty allowedSourceRanges leaves a trailing comma.
  loadBalancerSourceRanges: [0.0.0.0/32,{{inputs.parameters.sourceRanges}}]
```

The internal or public choice is cloud-specific. In the original specs the cloud's controller makes a load balancer public only when its type annotation is absent, so the workflow switches the annotation key itself between a real key and a harmless one. On AWS the annotation value carries the choice directly:

```yaml
- name: lbScheme
  value: '{{ $func.if($func.equals($var.networkAccess, "public"), "internet-facing", "internal") }}'
# In the Service metadata:
#   service.beta.kubernetes.io/aws-load-balancer-scheme: "{{inputs.parameters.lbScheme}}"
```

`allowedSourceRanges` is passed to the workflow unchanged as `"{{ $var.allowedSourceRanges }}"`, because a comma-separated value cannot be a `$func` argument.

## DNS and endpoints

### Per-instance host names

`$sys.network.externalClusterEndpoint` resolves to a host name inside a per-instance DNS zone. In the observed cells it has this shape (observed, unconfirmed):

```text
<resource-id>.<instance-id>.<cell-id>.<region>.<cloud>.<org-dns-label>.<omnistrate-dns-suffix>
```

The documented parameter `$sys.network.domainSuffix` returns the DNS suffix. Additional endpoints of the same instance use a hyphenated prefix, such as `reader-<resource-id>.<instance-id>...`, which keeps them one label below `<instance-id>...` and inside the wildcard certificate. A name with an extra dot-separated label below the resource label (for example `api.<resource-id>.<instance-id>...`) falls outside the wildcard (observed reasoning from the certificate's DNS name).

### external-dns on cells

Every cell runs the External DNS managed amenity (docs). `endpointConfiguration` and `loadBalancers` do not create DNS records for Helm, operator or Kustomize resources, so the chart or workflow must create an object that external-dns publishes (docs; FDE skill guidance). Keep the external-dns annotations aligned with the `host` values in `endpointConfiguration` (docs).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: example-db-rw-lb
  annotations:
    external-dns.alpha.kubernetes.io/hostname: "<value of $sys.network.externalClusterEndpoint>"
    external-dns.alpha.kubernetes.io/ttl: "60"
spec:
  type: LoadBalancer
  allocateLoadBalancerNodePorts: false
  loadBalancerSourceRanges: ["0.0.0.0/32"]   # followed by the allowed CIDRs in public mode
  ports:
    - name: db
      port: 5432
      targetPort: 5432
```

Observed external-dns behavior (observed, unconfirmed in the docs):

- Records are published in the cell's public DNS zone for internal and external load balancers alike. An internal load balancer therefore gets a public record that points to a private VPC address.
- The cell's external-dns watches Services without `--publish-internal-services`, so a ClusterIP Service with the plain `hostname` annotation is skipped. ClusterIP Services need `external-dns.alpha.kubernetes.io/internal-hostname` with `$sys.network.internalClusterEndpoint` (FDE skill guidance). The sources that external-dns watches can differ by cell.

### Per-instance wildcard certificate

`features.INTERNAL.certificateAuthority.type` selects the issuer for TLS certificates of the Plan's resources (docs). The values are `public` (the Omnistrate-managed Google Public CA issuer; the cell must complete public validation), `self-signed` (a cluster-local issuer for private or disconnected endpoints) and `none` (no automatic certificates; not allowed with an L7 load balancer or reverse-proxy TLS termination). The Cert Manager managed amenity runs the issuing components (docs).

```yaml
features:
  INTERNAL:
    certificateAuthority:
      type: public
```

When Omnistrate creates an instance, it issues a wildcard certificate in the instance namespace (observed, unconfirmed in the docs):

| Item | Observed value |
| --- | --- |
| Certificate name | `google-public-ca` |
| Secret | `google-public-ca-tls`, with a combined PEM output |
| DNS name | `*.<instance-id>.<cell-id>.<region>.<cloud>.<org-dns-label>.<omnistrate-dns-suffix>` |
| Issuer | ClusterIssuer `google-public-ca` |
| Lifetime | 90 days (`2160h`), renewed 15 days (`360h`) before expiry |

A database can present this secret as its server certificate, so clients can verify the host name with the system trust store (for example `sslmode=verify-full`). Workflows that need the secret should wait for it, because it can be issued after the instance namespace exists; the running Plans wait up to 10 minutes. Omnistrate does not issue the certificate for an instance created by a restore, so the observed restore workflow applies the same Certificate itself (observed, unconfirmed).

### Custom DNS for customers

Endpoint aliases let a customer serve a Resource under its own domain (docs, `infra-guides/endpoint-aliases`; the docs mark it as an enterprise plan feature).

- The provider enables `capabilities.customDNS` on a Resource, or `enableCustomDNS: true` on an L7 load balancer. The two options are mutually exclusive.
- Omnistrate then adds a custom DNS input parameter for the Resource automatically. The provider does not define it as an API parameter.
- When the customer sets a domain, Omnistrate provisions an L7 load balancer and a TLS certificate and returns a TXT verification record. The TXT record uses the `verification-` prefix with the instance ID as its value.
- The customer adds the TXT record and a CNAME or A record. AWS supports only CNAME aliases and GCP supports only A records.
- Each Resource instance has one alias; a new alias replaces the old one. Only TLS traffic is supported.
- Applications that need the customer-facing host name (CORS lists, callback URLs, `ALLOWED_HOSTS`) should read `$sys.network.customDNS`. A change of alias after deployment needs an instance restart to refresh rendered configuration (docs).

```yaml
services:
  - name: web
    capabilities:
      customDNS:
        TargetKubernetesService:
          TargetName: web
          TargetPort: 443
```

### Writer and reader endpoints

```yaml
    endpointConfiguration:
      writer:
        host: "$sys.network.externalClusterEndpoint"
        ports:
          - 5432
        primary: true
        networkingType: PRIVATE
      reader:
        host: "reader-{{ $sys.network.externalClusterEndpoint }}"
        ports:
          - 5432
        primary: false
        networkingType: PRIVATE
```

`networkingType` is a static label here, and the `networkAccess` parameter holds the actual mode. The `reader-` prefix produces a second host name under the instance's DNS name, and the instance's wildcard certificate covers both names.

### Creating the DNS records from the operator

The endpointConfiguration only declares the host names. The records come from two LoadBalancer Services that CNPG manages through `spec.managed.services.additional`. external-dns publishes each Service's address under the hostname annotation.

```yaml
                    managed:
                      services:
                        additional:
                          # The reader routes to the standbys (ro) in ha-readable and to
                          # the primary (rw) in the other modes.
                          - selectorType: {{inputs.parameters.readerSelectorType}}
                            serviceTemplate:
                              metadata:
                                name: "{{inputs.parameters.instanceId}}-cluster-ro"
                                annotations:
                                  external-dns.alpha.kubernetes.io/hostname: "reader-{{inputs.parameters.externalClusterEndpoint}}"
                                  external-dns.alpha.kubernetes.io/ttl: "60"
                                  "{{inputs.parameters.lbAnnotationKey}}": "{{inputs.parameters.lbAnnotationValue}}"
                              spec:
                                type: LoadBalancer
                                # A NodePort on a node with a public address bypasses
                                # loadBalancerSourceRanges.
                                allocateLoadBalancerNodePorts: false
                                # 0.0.0.0/32 matches no client and keeps the list non-empty.
                                # An empty allowedSourceRanges leaves a trailing comma,
                                # which a YAML flow sequence accepts.
                                loadBalancerSourceRanges: [0.0.0.0/32,{{inputs.parameters.sourceRanges}}]
                            updateStrategy: patch
                          - selectorType: rw
                            serviceTemplate:
                              metadata:
                                name: "{{inputs.parameters.instanceId}}-cluster-rw"
                                annotations:
                                  external-dns.alpha.kubernetes.io/hostname: "{{inputs.parameters.externalClusterEndpoint}}"
                                  external-dns.alpha.kubernetes.io/ttl: "60"
                                  "{{inputs.parameters.lbAnnotationKey}}": "{{inputs.parameters.lbAnnotationValue}}"
                              spec:
                                type: LoadBalancer
                                allocateLoadBalancerNodePorts: false
                                loadBalancerSourceRanges: [0.0.0.0/32,{{inputs.parameters.sourceRanges}}]
                            updateStrategy: patch
```

## Metrics

### What Omnistrate collects by default

- Every cell runs the Observability Prometheus managed amenity, which installs Prometheus, Grafana, Loki and Tempo (docs). Omnistrate adds infrastructure metrics automatically (docs, `build-guides/integrations#metrics`).
- For image-based resources, an Omnistrate-provided Prometheus endpoint at `http://127.0.0.1:49751/metrics` exposes `cpu_usage`, `disk_ops_per_sec`, `disk_throughput_bytes_per_sec`, `disk_usage_percent`, `load_avg`, `mem_total_bytes`, `mem_usage_bytes`, `mem_usage_percent` and `system_uptime_seconds` (docs, `runtime-guides/custom-autoscaling`). Each series carries the labels `customer_visible` and `service_provider_visible`. Whether this endpoint exists for Helm, operator or Kustomize resources is unconfirmed.
- Omnistrate health-checks every endpoint in `endpointConfiguration`. In observed cells an `endpoint-monitoring-agent` in the `monitoring-endpoints` namespace dials each endpoint, and Prometheus in the `observability-ns` namespace scrapes metrics ports (observed; the namespace names are unconfirmed in the docs). A NetworkPolicy that isolates instance namespaces must admit both, or the endpoint stays unhealthy and the custom metrics stay empty.
- An instance of an operator-based Plan still needs a `compute` block with an instance type. Omnistrate uses that node pool for per-instance platform pods such as `prom-label-proxy`, and instance creation failed while rendering cluster parameters without it (observed).

### Custom application metrics

For Helm, Operator, Kustomize and Terraform Plans, the docs place metrics under `features.CUSTOMER.metrics` or `features.INTERNAL.metrics` (docs, `build-guides/integrations#custom-metrics-and-dashboards-advanced`). Compose specs use `x-customer-integrations.metrics` and `x-internal-integrations.metrics`. The plan-spec "Features schema" table lists `metrics` under CUSTOMER only, and lists only `logs` and `certificateAuthority` under INTERNAL, so `features.INTERNAL.metrics` is documented in the integrations guide but missing from the plan-spec table. The JSON schema types `features` as a free-form object, so the CLI schema does not validate its contents.

The model has three layers (docs):

1. `scrapeTargets` defines what Prometheus scrapes. Each target has a `name`, a `podSelector` or `serviceSelector` (or both), and an `endpoint` with `portName` or `portNumber`, `path`, `scheme` and optional query `params`.
2. `additionalMetrics.<resource>.metrics` maps a raw metric name to named series. A series can set `aggregationFunction` (`sum`, `min`, `max`, `avg`), `groupByLabels` and `labelFilters`.
3. `additionalMetrics.<resource>.dashboards` defines Grafana dashboards with `sections[].panels[]`. Panel types are `timeseries`, `stat`, `gauge` and `table`. A target uses `ref` (a named series) or `expr` (raw PromQL), with optional `legend` and `axis` (`left` or `right`). Panels accept `description`, `unit`, `min`, `max`, `thresholds` and `tags`.

`<resource>` is the Resource (service) name in the spec. A metric that no scrape target collects cannot be modeled, and the docs name a missing scrape target as the most common cause of empty panels.

```yaml
features:
  CUSTOMER:
    metrics:
      scrapeTargets:
        - name: database
          podSelector:
            app.kubernetes.io/name: example-db
          endpoint:
            portName: metrics
            path: /metrics
            scheme: http
      additionalMetrics:
        database:
          metrics:
            example_db_connections:
              "Open Connections":
                aggregationFunction: sum
            example_db_up:
              "Database Up":
                aggregationFunction: min
          dashboards:
            overview:
              title: "Database Overview"
              sections:
                - title: "Health"
                  panels:
                    - title: "Database Up"
                      type: stat
                      thresholds:
                        - color: red
                          value: 0
                        - color: green
                          value: 1
                      targets:
                        - ref: "Database Up"
                    - title: "Open Connections"
                      type: timeseries
                      unit: short
                      targets:
                        - ref: "Open Connections"
```

The docs state that `additionalMetrics` and custom dashboards work with Omnistrate native observability only. For a third-party OpenTelemetry provider (`signoz`, `newRelic` or `datadog`), the provider is configured with `provider`, `endpoint` and `secretLocators`, and scrape endpoints are declared with `metrics.serviceComponentsConfiguration.<resource>.prometheusEndpoint` (docs). The docs show the provider form in Compose syntax only; its Plan spec form is unconfirmed.

```yaml
# Compose form (docs). The secret holds the provider API key.
x-internal-integrations:
  metrics:
    provider: datadog
    endpoint: <provider ingest endpoint>
    secretLocators:
      aws: arn:aws:secretsmanager:<region>:<account-id>:secret:<name>
      gcp: projects/<project-number>/secrets/omnistrate-<name>/versions/latest
      azure: <KeyVaultName>/<SecretName>
    serviceComponentsConfiguration:
      database:
        prometheusEndpoint: "http://localhost:9187/metrics"
```

The legacy field `additionalMetrics.<resource>.prometheusEndpoint` maps to `scrapeTargets[].endpoint` with a selector in the current model (docs).

### Operator and exporter metrics

Database operators usually run a metrics exporter, either as a port on each database pod or as a sidecar, and they often offer to create a PodMonitor or ServiceMonitor. The docs do not say whether the Observability Prometheus amenity reads PodMonitor or ServiceMonitor objects (unconfirmed), and they tell providers not to assume a Prometheus Operator exists. The documented way to bring operator metrics into Omnistrate dashboards is a `scrapeTargets` entry whose `podSelector` matches the labels that the operator puts on the database pods and whose `endpoint` names the exporter port. An operator-level metrics exporter that runs in the operator namespace (one per cell) serves all tenants, so it fits provider-side monitoring better than a customer dashboard. A load balancer or proxy in front of the database can also expose `/metrics` on a stats port (observed), and the same `scrapeTargets` pattern applies to it.

### Customer-facing and internal split

- `features.CUSTOMER.metrics` produces customer-visible metrics and dashboards in the customer portal (docs).
- `features.INTERNAL.metrics` and `x-internal-integrations.metrics` produce SaaS-provider metrics (docs, integrations guide). The plan-spec table does not list `INTERNAL.metrics` (see above).
- System metrics carry `customer_visible` and `service_provider_visible` labels (docs).

## Logs

`features` is a Plan-level block. Its two scopes enable separate log streams (docs, plan-spec "Features schema"):

| Key | Enables | Options |
| --- | --- | --- |
| `features.INTERNAL.logs` | SaaS-provider logs on the operational log dashboard. | An empty object selects Omnistrate-managed logs. `provider: native` sends Helm and Kustomize resource logs to CloudWatch Logs. |
| `features.CUSTOMER.logs` | Customer-visible logs. | `provider: native` sends logs to cloud-native logging in the account where the instance runs: CloudWatch Logs on AWS, Cloud Logging on GCP and the cell's Application Insights resource on Azure. |

```yaml
features:
  INTERNAL:
    logs: {}            # Omnistrate-managed provider logs
  CUSTOMER:
    logs:
      provider: native  # customer logs to the cloud-native logging service
```

The running Plans write `logs:` with no value under both scopes. The docs show the `{}` form.

Collection depends on the resource type (docs):

- Image-based resources get a collector in each pod.
- Helm and Kustomize resources get collector pods on every workload node, one per node per enabled scope, which ship the logs of pods in the instance namespace (`{{ $sys.id }}`). Workloads outside the instance namespace are not collected.
- Terraform and Kubernetes Operator resources get no collector. An operator-based Plan therefore needs its workloads to be collected by another route; how the running Plans receive logs for operator-managed pods is unconfirmed.

Native INTERNAL logs for Helm (docs):

- Provider-hosted Helm supports native logs only on AWS. Logs go to CloudWatch Logs in the provider's AWS deployment account through the cell's AWS credentials.
- BYOC Helm, including BYOC On-Premise, sends logs to CloudWatch Logs in the provider's AWS account, whatever the dataplane cloud. Omnistrate gives the per-instance OpenTelemetry collector scoped, temporary credentials that write only to the instance's log groups and stream prefix.
- The provider's AWS account stack needs `ExpandBoundaryForAWSServiceIntegrations=true`. The dataplane needs an HTTPS path to the regional CloudWatch Logs endpoint, so air-gapped clusters cannot use it.
- Log groups are derived from the product and Plan names, and log streams are prefixed with the instance ID.
- Removing `provider: native` and keeping `logs: {}` switches back to Omnistrate-managed logs.

For Compose specs the equivalents are `x-internal-integrations.logs` and `x-customer-integrations.logs`, with `provider: native` (docs). A custom OpenTelemetry collector can run as a sidecar when a provider is not supported (docs).

Audit logs of control-plane operations are a separate feature (docs, `governance-guides/audit-logs`) and are unrelated to `features.*.logs`.

## Terraform resources for auxiliary services

### Resource definition

```yaml
  - name: backupBucket
    description: Object storage bucket and credentials for the backups of one Postgres instance
    internal: true
    terraformConfigurations:
      configurationPerCloudProvider:
        aws:
          terraformPath: /
          gitConfiguration:
            repositoryUrl: https://github.com/<org>/backup-bucket-terraform.git
            reference: refs/tags/<version>   # pin the module to a tag or a commit
          variablesValuesFileOverride: |
            instance_id = "{{ $sys.id }}"
            # Changing the suffix renames, and so replaces, every existing bucket on upgrade.
            name_suffix = "pg-backup"
            region      = "{{ $sys.deploymentCell.region }}"
```

Notes:

- `internal: true` hides the resource from customers. The CR resource lists it in `dependsOn`, so Terraform applies before the create workflow and destroys after the delete workflow.
- `variablesValuesFileOverride` is a tfvars document rendered with `$sys.*` values. `$secret.<name>` reads an environment secret of the service.
- Terraform runs as the Terraform execution identity of the account: the provider's account for a hosted Plan, and the identity that account onboarding creates for a BYOC Plan. Other clouds use their own key under `configurationPerCloudProvider`, and some take explicit credentials such as `serviceAccountID`, `publicKeyID` and `privateKeyPEM: $secret.<name>`.
- Read the module from a git repository pinned to a tag or a commit. A moving branch changes every instance's infrastructure on the next upgrade.

### Module summary

The module creates, per instance:

| Resource | Purpose |
| --- | --- |
| Bucket named `<instance_id>-pg-backup` | It holds the WAL archive and the base backups of one instance. Block public access on it. |
| Writer identity and policy | The Barman Cloud plugin uses this identity to archive WAL and write base backups. Its policy covers this bucket only. |
| Reader identity and policy | Restores into a new instance use this identity to list and read the backups. Its policy is read-only on this bucket. |
| Two access keys | They are S3-compatible keys for the writer and the reader, so Terraform can output them. A workload identity, such as an IAM role for the service account, avoids long-lived keys where the operator supports it. |

The module exposes these outputs:

| Output | Sensitive |
| --- | --- |
| `bucket_name` | no |
| `bucket_region` | no |
| `s3_endpoint` | no |
| `writer_access_key_id` | no |
| `writer_secret_access_key` | yes |
| `reader_access_key_id` | no |
| `reader_secret_access_key` | yes |

### Consuming the outputs

Any workflow of the CR resource reads the outputs with `{{ $backupBucket.out.<key> }}`:

```yaml
              - name: backupBucketName
                value: "{{ $backupBucket.out.bucket_name }}"
              - name: backupS3Endpoint
                value: "{{ $backupBucket.out.s3_endpoint }}"
              - name: backupBucketRegion
                value: "{{ $backupBucket.out.bucket_region }}"
              - name: backupAccessKeyId
                value: "{{ $backupBucket.out.writer_access_key_id }}"
              - name: backupSecretAccessKey
                value: "{{ $backupBucket.out.writer_secret_access_key }}"
```

The create workflow writes them into a Secret that the ObjectStore and the cleanup pods read:

```yaml
            - &applyBackupSecretTemplate
              name: apply-backup-secret
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: backupBucketName
                  - name: backupS3Endpoint
                  - name: backupBucketRegion
                  - name: backupAccessKeyId
                  - name: backupSecretAccessKey
              resource:
                action: apply
                manifest: |
                  apiVersion: v1
                  kind: Secret
                  metadata:
                    name: "{{inputs.parameters.instanceId}}-backup-s3"
                    namespace: "{{inputs.parameters.namespace}}"
                  type: Opaque
                  stringData:
                    ACCESS_KEY_ID: "{{inputs.parameters.backupAccessKeyId}}"
                    ACCESS_SECRET_KEY: "{{inputs.parameters.backupSecretAccessKey}}"
                    REGION: "{{inputs.parameters.backupBucketRegion}}"
                    BUCKET: "{{inputs.parameters.backupBucketName}}"
                    ENDPOINT: "{{inputs.parameters.backupS3Endpoint}}"
```

### A per-instance bucket in the clustered services

Each plan declares an internal Terraform resource that creates one object storage bucket per instance and returns a writer key and a reader key. The database resource lists the bucket in `dependsOn`, so Omnistrate creates the bucket first and destroys it after the database's delete workflow.

```yaml
services:
  - name: backupBucket            # tieredStorageBucket in the Kafka plan
    description: Object storage bucket and credentials for one instance
    internal: true
    terraformConfigurations:
      configurationPerCloudProvider:
        aws:
          terraformPath: /
          gitConfiguration:
            repositoryUrl: https://github.com/my-org/backup-bucket-terraform.git
            reference: refs/heads/main
            commitSHA: <COMMIT_SHA>
          variablesValuesFileOverride: |
            instance_id = "{{ $sys.id }}"
            name_suffix = "clickhouse-backup"
            region      = "{{ $sys.deploymentCell.region }}"

  - name: ClickHouse
    dependsOn:
      - backupBucket
```

The workflows of the database resource read the module outputs through `$<resource>.out.*`:

```yaml
- name: backupBucketName
  value: "{{ $backupBucket.out.bucket_name }}"
- name: backupS3Endpoint
  value: "{{ $backupBucket.out.s3_endpoint }}"
- name: backupBucketRegion
  value: "{{ $backupBucket.out.bucket_region }}"
- name: backupAccessKeyId
  value: "{{ $backupBucket.out.writer_access_key_id }}"
- name: backupSecretAccessKey
  value: "{{ $backupBucket.out.writer_secret_access_key }}"
```

The original specs authenticate Terraform with a cloud service account whose private key is an environment secret (`privateKeyPEM: $secret.<SECRET_NAME>`). On AWS the account configuration of the deployment cell normally supplies the credentials, so no key field is needed.

### Bucket cleanup at delete time

The delete workflow empties the instance's bucket, including aborted multipart uploads, because Terraform can only delete an empty bucket. The `deleteBackup` workflows of ClickHouse and MySQL run their cleanup Pod in the `default` namespace with a ServiceAccount, ClusterRole and ClusterRoleBinding named after the snapshot, because the instance's namespace may already be gone. The Pod exits 0 when the namespace, the backup Secret, the bucket or the backup no longer exists, because a failed `deleteBackup` leaves the snapshot FAILED and blocks the deletion of the instance.

## Operator resource anatomy

```yaml
  - name: CNPG
    description: CloudNativePG-managed PostgreSQL cluster
    dependsOn:
      - backupBucket
    capabilities:
      enableMultiZone: false
      # The platform runs the backup workflow every hour and runs deleteBackup for
      # scheduled snapshots older than 7 days. Manual snapshots do not expire.
      backupConfiguration:
        backupRetentionInDays: 7
        backupPeriodInHours: 1
        snapshotBeforeDeletion: false
    # An Omnistrate-managed node pool for per-instance platform pods. Instance
    # creation fails while rendering cluster parameters without a compute block.
    # The database pods run on the Karpenter pool chosen in karpenterNodePool.
    compute:
      rootVolumeSizeGi: 50
      instanceTypes:
        - name: m6i.large
          cloudProvider: aws
    network:
      ports:
        - 5432
    operatorCRDConfiguration:
      # Marker only. The operator is installed once per cell by an amenity.
      helmChartDependencies: []
```

### Representative apiParameters

```yaml
    apiParameters:
      # Password type, exported so other resources and outputs can read it.
      - key: postgresqlPassword
        description: Default DB Password
        name: Password
        type: Password
        modifiable: false
        required: true
        export: true
      - key: postgresqlUsername
        description: Username
        name: Default DB Username
        type: String
        modifiable: false
        required: false
        export: true
        defaultValue: "app"
      # Options enum. single and ha-standby can change into each other; the
      # mode guard task rejects any change into or out of ha-readable.
      - key: deploymentMode
        description: "Deployment mode: single, ha-standby or ha-readable (create-only)"
        name: Deployment Mode
        type: String
        modifiable: true
        required: false
        export: true
        defaultValue: single
        options:
          - single
          - ha-standby
          - ha-readable
      - key: storageGiB
        description: Storage size for PostgreSQL data in GiB
        name: Storage (GiB)
        type: Float64
        modifiable: true
        required: false
        export: true
        defaultValue: "10"
        limits:
          min: 1
      # labeledOptions shows a friendly label for each value.
      - key: postgresImage
        description: PostgreSQL major version. Upgrades only; the version cannot be downgraded.
        name: PostgreSQL Version
        type: String
        modifiable: true
        required: false
        export: true
        defaultValue: ghcr.io/cloudnative-pg/postgresql:18-standard-trixie
        labeledOptions:
          ghcr.io/cloudnative-pg/postgresql:17-standard-trixie: PostgreSQL 17
          ghcr.io/cloudnative-pg/postgresql:18-standard-trixie: PostgreSQL 18
      # Mode field fixed at create. A LoadBalancer Service cannot move between
      # internal and external in place, so modifiable is false and the mode
      # guard also rejects a change.
      - key: networkAccess
        description: "Network access: private (reachable only from inside the cell) or public (accepts connections from allowedSourceRanges only). It cannot change after create."
        name: Network Access
        type: String
        modifiable: false
        required: false
        export: true
        defaultValue: private
        options:
          - private
          - public
      # Regex-validated list of 1 to 20 IPv4 CIDR ranges, or empty. The value is
      # rendered into loadBalancerSourceRanges after 0.0.0.0/32 (see "Network configuration").
      - key: allowedSourceRanges
        description: "Comma-separated IPv4 CIDR ranges that may connect in public mode, for example 203.0.113.0/24,198.51.100.7/32. Public access needs at least one range."
        name: Allowed Source Ranges
        type: String
        modifiable: true
        required: false
        export: true
        defaultValue: ""
        regex: "^$|^((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])/(3[0-2]|[12]?[0-9])(,((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])/(3[0-2]|[12]?[0-9])){0,19}$"
      # One parameter per allowlisted extension, mapped to a Database CR entry.
      - key: extVector
        description: "vector: pgvector vector type and similarity search"
        name: "Extension vector"
        type: String
        modifiable: true
        required: false
        export: true
        defaultValue: absent
        options:
          - absent
          - present
```

A complete Plan can define one parameter per allowlisted extension in the same shape. The create workflow folds them into one JSON list for the CNPG `Database` CR:

```yaml
              - name: postgresExtensions
                value: '[{"name":"citext","ensure":"{{ $var.extCitext }}"},{"name":"vector","ensure":"{{ $var.extVector }}"}]'
```

The plan also derives operator values from enums with nested `$func.if` and `$func.equals`:

```yaml
              - name: instances
                value: '{{ $func.if($func.equals($var.deploymentMode, "ha-readable"), "3", $func.if($func.equals($var.deploymentMode, "ha-standby"), "2", "1")) }}'
              - name: readerSelectorType
                value: '{{ $func.if($func.equals($var.deploymentMode, "ha-readable"), "ro", "rw") }}'
```

### Pod placement and metering labels

| Label, taint or field | Where | Purpose |
| --- | --- | --- |
| `omnistrate.com/managed-by: omnistrate` (node affinity) | All pods | It restricts pods to Omnistrate-managed nodes. |
| `karpenter.sh/nodepool In [<pool>]` (node affinity) | Database pods and pods that must run beside them | It pins the pods to the Karpenter NodePool chosen in the `karpenterNodePool` parameter. |
| `karpenter.sh/nodepool DoesNotExist` (node affinity) | Ops pods, mode guard, NodeClaim cleanup, deleteBackup | It keeps control pods on system nodes, so they never launch or hold a database node. |
| `omnistrate.com/dedicated=db:NoSchedule` (taint and toleration) | Karpenter NodePools and database pods | It reserves the database nodes for database pods. |
| `CriticalAddonsOnly` (toleration) | Ops pods | It lets ops pods run on tainted system nodes. |
| `omnistrate.com/db-cluster: <instanceId>` (pod label) | Every pod of an instance | A required pod anti-affinity with `namespaceSelector: {}` repels pods of any other cluster from the same node. |
| `omnistrate.com/include-customer-billing: "true"` (pod label) | Database pods via `inheritedMetadata.labels` | Omnistrate meters the vCPU and memory of the nodes that run these pods for customer billing. |
| `omnistrate.com/resource: <lowercase resource ID>` (pod and PVC label) | Database pods via `inheritedMetadata.labels` | It attributes the volumes to the resource in storage metering. The value is `{{ $func.tolower($sys.deployment.resourceID) }}`. |

The Karpenter pool parameter:

```yaml
      - key: karpenterNodePool
        description: Karpenter node pool for the Postgres pods
        name: Karpenter Node Pool
        type: String
        modifiable: true
        required: false
        export: true
        defaultValue: "<POOL_2VCPU_8GB>"
        options:
          - <POOL_2VCPU_8GB>
          - <POOL_4VCPU_16GB>
          - <POOL_8VCPU_32GB>
```

The NodePools themselves are defined once per deployment cell by an amenity template, together with the CNPG operator, the Barman Cloud plugin and the Karpenter controller. The plan's `apply-synchronous` patch repeats the tolerations and the billing labels, because a server-side apply of an existing Cluster dropped a newly added `affinity.tolerations` list.

### Monitoring, logs and network isolation

- The plan enables logs for both audiences with `features.INTERNAL.logs` and `features.CUSTOMER.logs`.
- The plan does not configure a PodMonitor, `enablePodMonitor` or an extra exporter. CNPG exposes its metrics port on each instance, and the cell's Prometheus scrapes it from the `observability-ns` namespace.
- The platform's endpoint health check runs from the `monitoring-endpoints` namespace and dials every endpoint.

A CiliumNetworkPolicy isolates each tenant. Cilium skips `loadBalancerSourceRanges` for traffic from inside the cluster, so without a policy any pod in the cell reaches every instance. The `ingressDeny` rule also overrides wider policies that an operator may generate.

```yaml
                  apiVersion: cilium.io/v2
                  kind: CiliumNetworkPolicy
                  metadata:
                    name: tenant-isolation
                    namespace: "{{inputs.parameters.namespace}}"
                  spec:
                    endpointSelector: {}
                    ingress:
                      - fromEntities:
                          - world   # clients through the load balancers and their source ranges
                          - host    # kubelet probes
                      - fromEndpoints:
                          - matchLabels:
                              k8s:io.kubernetes.pod.namespace: "{{inputs.parameters.namespace}}"
                          - matchLabels:
                              k8s:io.kubernetes.pod.namespace: cnpg-system
                          - matchLabels:
                              k8s:io.kubernetes.pod.namespace: monitoring-endpoints
                          - matchLabels:
                              k8s:io.kubernetes.pod.namespace: observability-ns
                    ingressDeny:
                      - fromEndpoints:
                          - matchExpressions:
                              - key: k8s:io.kubernetes.pod.namespace
                                operator: Exists
                              - key: k8s:io.kubernetes.pod.namespace
                                operator: NotIn
                                values:
                                  - "{{inputs.parameters.namespace}}"
                                  - cnpg-system
                                  - monitoring-endpoints
                                  - observability-ns
```

TLS is enforced in both network modes. The Cluster uses the instance's wildcard certificate Secret as `serverTLSSecret`, a CA bundle Secret as `serverCASecret`, and the `pg_hba` rule `hostnossl all all all reject`.

## System workflows

### Shared conventions

- Every workflow receives `{{ $sys.namespace }}` and `{{ $sys.instanceId }}` as arguments. The CNPG Cluster, ObjectStore and Database CRs are all named after the instance ID.
- Shared templates are YAML anchors (`&applyBackupSecretTemplate`) defined in create and reused with aliases (`*applyBackupSecretTemplate`) in restore, delete and the custom workflows. `modify` reuses the whole create workflow with `workflow: *cnpgApplyWorkflow`.
- Every ops pod or Job name includes `{{ $func.uuidv4 }}` as a run ID, so a pod from an earlier run, including a failed run, is never reused.
- Tasks that delete objects pass `flags: [--ignore-not-found=true]`, so reruns and partial states succeed.

### create

| Task | What it does |
| --- | --- |
| `applynetworkpolicy` | It applies a CiliumNetworkPolicy for tenant isolation (see "Monitoring, logs and network isolation"). |
| `applycleanupserviceaccount`, `applycleanuprole`, `applycleanuprolebinding` | They create the identity that may read the Backup CRs of this instance. |
| `applyopsserviceaccount`, `applyopsrole`, `applyopsrolebinding` | They create the identity of the ops pods, which read the Cluster and pods, exec psql in the primary and patch `clusters/status`. |
| `modeguard` | A Job validates the requested change, waits for the instance certificate and removes synchronous replication before a scale-down to one member. |
| `createbackupsecret`, `createobjectstore` | They write the bucket credentials and the Barman Cloud ObjectStore. |
| `createsecret` | It writes the `basic-auth` Secret with the username and password. |
| `applypublicca` | It writes the CA bundle Secret for `certificates.serverCASecret`. |
| `applycluster` | It applies the CNPG Cluster and waits until every member is ready. |
| `patchclusterservices` | It merge-patches the endpoint Services (see "Creating the DNS records from the operator"). |
| `applysynchronous` | It sets synchronous replication after every member is ready, so a new standby does not block writes while it is built. |
| `deletedatabase`, `applydatabase` | They recreate the Database CR so that generation 1 always carries the current extension list. |

Complete create workflow, trimmed to the essentials (extension list shortened, mode logic simplified, Services shown once):

```yaml
    systemWorkflows:
      create:
        outputParameters:
          postgresContainerImage: "$tasks.applycluster.resource.status.image"
          status: "$tasks.applycluster.resource.status.phase"
          topology: "$tasks.applycluster.resource.status.topology"
          deploymentMode: "$tasks.applycluster.resource.metadata.annotations.deploymentMode"
          networkAccess: "$tasks.applycluster.resource.metadata.annotations.networkAccess"
        workflow: &cnpgApplyWorkflow
          entrypoint: create
          arguments:
            parameters:
              - name: namespace
                value: "{{ $sys.namespace }}"
              - name: instanceId
                value: "{{ $sys.instanceId }}"
              # Attributes the volumes to this resource in usage metering.
              - name: resourceLabel
                value: "{{ $func.tolower($sys.deployment.resourceID) }}"
              - name: postgresqlUsername
                value: "{{ $var.postgresqlUsername }}"
              - name: postgresqlDatabase
                value: "{{ $var.postgresqlDatabase }}"
              - name: postgresqlUsernameEncoded
                value: "{{ $func.base64encode($var.postgresqlUsername) }}"
              - name: postgresqlPasswordEncoded
                value: "{{ $func.base64encode($var.postgresqlPassword) }}"
              - name: runId
                value: "{{ $func.uuidv4 }}"
              - name: deploymentMode
                value: "{{ $var.deploymentMode }}"
              - name: instances
                value: '{{ $func.if($func.equals($var.deploymentMode, "ha-readable"), "3", $func.if($func.equals($var.deploymentMode, "ha-standby"), "2", "1")) }}'
              - name: synchronous
                value: '{{ $func.if($func.equals($var.deploymentMode, "single"), "null", "{method: any, number: 1, dataDurability: required, failoverQuorum: true}") }}'
              - name: readerSelectorType
                value: '{{ $func.if($func.equals($var.deploymentMode, "ha-readable"), "ro", "rw") }}'
              - name: storageGiB
                value: "{{ $var.storageGiB }}"
              - name: karpenterNodePool
                value: "{{ $var.karpenterNodePool }}"
              - name: networkAccess
                value: '{{ $func.if($func.equals($var.networkAccess, "public"), "public", "private") }}'
              - name: lbAnnotationKey
                value: "service.beta.kubernetes.io/aws-load-balancer-scheme"
              - name: lbAnnotationValue
                value: '{{ $func.if($func.equals($var.networkAccess, "public"), "internet-facing", "internal") }}'
              - name: allowedSourceRanges
                value: "{{ $var.allowedSourceRanges }}"
              - name: externalClusterEndpoint
                value: "{{ $sys.network.externalClusterEndpoint }}"
              - name: postgresImage
                value: "{{ $var.postgresImage }}"
              - name: postgresExtensions
                value: '[{"name":"vector","ensure":"{{ $var.extVector }}"}]'
              - name: backupBucketName
                value: "{{ $backupBucket.out.bucket_name }}"
              - name: backupS3Endpoint
                value: "{{ $backupBucket.out.s3_endpoint }}"
              - name: backupBucketRegion
                value: "{{ $backupBucket.out.bucket_region }}"
              - name: backupAccessKeyId
                value: "{{ $backupBucket.out.writer_access_key_id }}"
              - name: backupSecretAccessKey
                value: "{{ $backupBucket.out.writer_secret_access_key }}"
          templates:
            - name: create
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: resourceLabel
                  - name: postgresqlUsername
                  - name: postgresqlDatabase
                  - name: postgresqlUsernameEncoded
                  - name: postgresqlPasswordEncoded
                  - name: runId
                  - name: deploymentMode
                  - name: instances
                  - name: synchronous
                  - name: readerSelectorType
                  - name: storageGiB
                  - name: karpenterNodePool
                  - name: networkAccess
                  - name: lbAnnotationKey
                  - name: lbAnnotationValue
                  - name: allowedSourceRanges
                  - name: externalClusterEndpoint
                  - name: postgresImage
                  - name: postgresExtensions
                  - name: backupBucketName
                  - name: backupS3Endpoint
                  - name: backupBucketRegion
                  - name: backupAccessKeyId
                  - name: backupSecretAccessKey
              dag:
                tasks:
                  - name: modeguard
                    template: run-mode-guard
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                        - {name: runId, value: "{{inputs.parameters.runId}}"}
                        - {name: deploymentMode, value: "{{inputs.parameters.deploymentMode}}"}
                        - {name: networkAccess, value: "{{inputs.parameters.networkAccess}}"}
                        - {name: allowedSourceRanges, value: "{{inputs.parameters.allowedSourceRanges}}"}
                  - name: createbackupsecret
                    template: apply-backup-secret
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                        - {name: backupBucketName, value: "{{inputs.parameters.backupBucketName}}"}
                        - {name: backupS3Endpoint, value: "{{inputs.parameters.backupS3Endpoint}}"}
                        - {name: backupBucketRegion, value: "{{inputs.parameters.backupBucketRegion}}"}
                        - {name: backupAccessKeyId, value: "{{inputs.parameters.backupAccessKeyId}}"}
                        - {name: backupSecretAccessKey, value: "{{inputs.parameters.backupSecretAccessKey}}"}
                  - name: createobjectstore
                    template: apply-object-store
                    dependencies: [createbackupsecret]
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                        - {name: backupBucketName, value: "{{inputs.parameters.backupBucketName}}"}
                        - {name: backupS3Endpoint, value: "{{inputs.parameters.backupS3Endpoint}}"}
                  - name: createsecret
                    template: apply-secret
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: postgresqlUsernameEncoded, value: "{{inputs.parameters.postgresqlUsernameEncoded}}"}
                        - {name: postgresqlPasswordEncoded, value: "{{inputs.parameters.postgresqlPasswordEncoded}}"}
                  - name: applycluster
                    template: apply-cluster
                    dependencies: [modeguard, createobjectstore, createsecret]
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                        - {name: resourceLabel, value: "{{inputs.parameters.resourceLabel}}"}
                        - {name: postgresqlUsername, value: "{{inputs.parameters.postgresqlUsername}}"}
                        - {name: postgresqlDatabase, value: "{{inputs.parameters.postgresqlDatabase}}"}
                        - {name: deploymentMode, value: "{{inputs.parameters.deploymentMode}}"}
                        - {name: instances, value: "{{inputs.parameters.instances}}"}
                        - {name: readerSelectorType, value: "{{inputs.parameters.readerSelectorType}}"}
                        - {name: storageGiB, value: "{{inputs.parameters.storageGiB}}"}
                        - {name: karpenterNodePool, value: "{{inputs.parameters.karpenterNodePool}}"}
                        - {name: networkAccess, value: "{{inputs.parameters.networkAccess}}"}
                        - {name: lbAnnotationKey, value: "{{inputs.parameters.lbAnnotationKey}}"}
                        - {name: lbAnnotationValue, value: "{{inputs.parameters.lbAnnotationValue}}"}
                        - {name: sourceRanges, value: "{{inputs.parameters.allowedSourceRanges}}"}
                        - {name: externalClusterEndpoint, value: "{{inputs.parameters.externalClusterEndpoint}}"}
                        - {name: postgresImage, value: "{{inputs.parameters.postgresImage}}"}
                  - name: applysynchronous
                    template: apply-synchronous
                    dependencies: [applycluster]
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                        - {name: instances, value: "{{inputs.parameters.instances}}"}
                        - {name: synchronous, value: "{{inputs.parameters.synchronous}}"}
                  - name: deletedatabase
                    template: delete-database
                    dependencies: [applycluster]
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                  - name: applydatabase
                    template: apply-database
                    dependencies: [deletedatabase]
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                        - {name: postgresqlUsername, value: "{{inputs.parameters.postgresqlUsername}}"}
                        - {name: postgresqlDatabase, value: "{{inputs.parameters.postgresqlDatabase}}"}
                        - {name: postgresExtensions, value: "{{inputs.parameters.postgresExtensions}}"}

            # Barman Cloud plugin target. The bucket belongs to this instance, so the
            # destination is the bucket root and Barman stores everything under
            # <instanceId>/, its default server name.
            - &applyObjectStoreTemplate
              name: apply-object-store
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: backupBucketName
                  - name: backupS3Endpoint
              resource:
                action: apply
                manifest: |
                  apiVersion: barmancloud.cnpg.io/v1
                  kind: ObjectStore
                  metadata:
                    name: "{{inputs.parameters.instanceId}}-backup"
                    namespace: "{{inputs.parameters.namespace}}"
                  spec:
                    configuration:
                      destinationPath: "s3://{{inputs.parameters.backupBucketName}}/"
                      endpointURL: "{{inputs.parameters.backupS3Endpoint}}"
                      s3Credentials:
                        accessKeyId:
                          name: "{{inputs.parameters.instanceId}}-backup-s3"
                          key: ACCESS_KEY_ID
                        secretAccessKey:
                          name: "{{inputs.parameters.instanceId}}-backup-s3"
                          key: ACCESS_SECRET_KEY
                        region:
                          name: "{{inputs.parameters.instanceId}}-backup-s3"
                          key: REGION
                      wal:
                        compression: gzip
                      data:
                        compression: gzip

            - &applySecretTemplate
              name: apply-secret
              inputs:
                parameters:
                  - name: namespace
                  - name: postgresqlUsernameEncoded
                  - name: postgresqlPasswordEncoded
              resource:
                action: apply
                manifest: |
                  apiVersion: v1
                  kind: Secret
                  metadata:
                    name: basic-auth
                    namespace: "{{inputs.parameters.namespace}}"
                  type: kubernetes.io/basic-auth
                  data:
                    username: "{{inputs.parameters.postgresqlUsernameEncoded}}"
                    password: "{{inputs.parameters.postgresqlPasswordEncoded}}"

            - name: apply-cluster
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: resourceLabel
                  - name: postgresqlUsername
                  - name: postgresqlDatabase
                  - name: deploymentMode
                  - name: instances
                  - name: readerSelectorType
                  - name: storageGiB
                  - name: karpenterNodePool
                  - name: networkAccess
                  - name: lbAnnotationKey
                  - name: lbAnnotationValue
                  - name: sourceRanges
                  - name: externalClusterEndpoint
                  - name: postgresImage
              resource:
                action: apply
                successCondition: status.instances == {{inputs.parameters.instances}}, status.readyInstances == {{inputs.parameters.instances}}
                failureCondition: status.phase == failed
                manifest: |
                  apiVersion: postgresql.cnpg.io/v1
                  kind: Cluster
                  metadata:
                    name: "{{inputs.parameters.instanceId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                    annotations:
                      cnpg.io/hibernation: "off"
                      # Annotations record the mode for outputs and for the mode guard.
                      deploymentMode: "{{inputs.parameters.deploymentMode}}"
                      networkAccess: "{{inputs.parameters.networkAccess}}"
                  spec:
                    imageName: "{{inputs.parameters.postgresImage}}"
                    enablePDB: true
                    certificates:
                      serverTLSSecret: <INSTANCE_TLS_SECRET>
                      serverCASecret: "{{inputs.parameters.instanceId}}-public-ca"
                    postgresql:
                      pg_hba:
                        - hostnossl all all all reject
                    inheritedMetadata:
                      labels:
                        omnistrate.com/db-cluster: "{{inputs.parameters.instanceId}}"
                        omnistrate.com/include-customer-billing: "true"
                        omnistrate.com/resource: "{{inputs.parameters.resourceLabel}}"
                    primaryUpdateStrategy: unsupervised
                    primaryUpdateMethod: switchover
                    plugins:
                      - name: barman-cloud.cloudnative-pg.io
                        isWALArchiver: true
                        parameters:
                          barmanObjectName: "{{inputs.parameters.instanceId}}-backup"
                    bootstrap:
                      initdb:
                        owner: "{{inputs.parameters.postgresqlUsername}}"
                        database: "{{inputs.parameters.postgresqlDatabase}}"
                        secret:
                          name: basic-auth
                    affinity:
                      tolerations:
                        - key: omnistrate.com/dedicated
                          operator: Equal
                          value: db
                          effect: NoSchedule
                      enablePodAntiAffinity: true
                      podAntiAffinityType: required
                      topologyKey: kubernetes.io/hostname
                      additionalPodAntiAffinity:
                        requiredDuringSchedulingIgnoredDuringExecution:
                          - topologyKey: kubernetes.io/hostname
                            namespaceSelector: {}
                            labelSelector:
                              matchExpressions:
                                - key: omnistrate.com/db-cluster
                                  operator: Exists
                                - key: omnistrate.com/db-cluster
                                  operator: NotIn
                                  values:
                                    - "{{inputs.parameters.instanceId}}"
                      nodeAffinity:
                        requiredDuringSchedulingIgnoredDuringExecution:
                          nodeSelectorTerms:
                            - matchExpressions:
                              - key: karpenter.sh/nodepool
                                operator: In
                                values:
                                - "{{inputs.parameters.karpenterNodePool}}"
                              - key: omnistrate.com/managed-by
                                operator: In
                                values:
                                - omnistrate
                    instances: {{inputs.parameters.instances}}
                    storage:
                      resizeInUseVolumes: true
                      size: "{{inputs.parameters.storageGiB}}Gi"
                    managed:
                      services:
                        additional:
                          # The two LoadBalancer Services from "Creating the DNS records from the operator".

            - name: apply-synchronous
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: instances
                  - name: synchronous
              resource:
                action: patch
                successCondition: status.readyInstances == {{inputs.parameters.instances}}
                failureCondition: status.phase == failed
                manifest: |
                  apiVersion: postgresql.cnpg.io/v1
                  kind: Cluster
                  metadata:
                    name: "{{inputs.parameters.instanceId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                  spec:
                    postgresql:
                      synchronous: {{inputs.parameters.synchronous}}

            - &deleteDatabaseTemplate
              name: delete-database
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
              resource:
                action: delete
                flags:
                  - --ignore-not-found=true
                manifest: |
                  apiVersion: postgresql.cnpg.io/v1
                  kind: Database
                  metadata:
                    name: "{{inputs.parameters.instanceId}}"
                    namespace: "{{inputs.parameters.namespace}}"

            # databaseReclaimPolicy retain keeps the database when the CR is
            # deleted. No failureCondition: CNPG reports applied false while the
            # primary restarts and then retries.
            - &applyDatabaseTemplate
              name: apply-database
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: postgresqlUsername
                  - name: postgresqlDatabase
                  - name: postgresExtensions
              resource:
                action: apply
                successCondition: status.observedGeneration == 1, status.applied == true
                manifest: |
                  apiVersion: postgresql.cnpg.io/v1
                  kind: Database
                  metadata:
                    name: "{{inputs.parameters.instanceId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                  spec:
                    cluster:
                      name: "{{inputs.parameters.instanceId}}"
                    name: "{{inputs.parameters.postgresqlDatabase}}"
                    owner: "{{inputs.parameters.postgresqlUsername}}"
                    databaseReclaimPolicy: retain
                    extensions: {{inputs.parameters.postgresExtensions}}

            # The mode guard runs as a Job on Omnistrate-managed system nodes.
            - &runModeGuardTemplate
              name: run-mode-guard
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: runId
                  - name: deploymentMode
                  - name: networkAccess
                  - name: allowedSourceRanges
              resource:
                action: apply
                successCondition: status.succeeded > 0
                failureCondition: status.failed > 0
                manifest: |
                  apiVersion: batch/v1
                  kind: Job
                  metadata:
                    name: "{{inputs.parameters.instanceId}}-guard-{{inputs.parameters.runId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                  spec:
                    backoffLimit: 0
                    activeDeadlineSeconds: 900
                    ttlSecondsAfterFinished: 600
                    template:
                      spec:
                        restartPolicy: Never
                        serviceAccountName: "{{inputs.parameters.instanceId}}-ops"
                        affinity:
                          nodeAffinity:
                            requiredDuringSchedulingIgnoredDuringExecution:
                              nodeSelectorTerms:
                                - matchExpressions:
                                  - key: omnistrate.com/managed-by
                                    operator: In
                                    values: [omnistrate]
                                  - key: karpenter.sh/nodepool
                                    operator: DoesNotExist
                        tolerations:
                          - key: CriticalAddonsOnly
                            operator: Exists
                        containers:
                          - name: ops
                            image: <OPS_IMAGE_WITH_KUBECTL_AND_JQ>
                            terminationMessagePolicy: File
                            env:
                              - {name: NAMESPACE, value: "{{inputs.parameters.namespace}}"}
                              - {name: CLUSTER, value: "{{inputs.parameters.instanceId}}"}
                              - {name: REQUESTED_MODE, value: "{{inputs.parameters.deploymentMode}}"}
                              - {name: REQUESTED_ACCESS, value: "{{inputs.parameters.networkAccess}}"}
                              - {name: ALLOWED_RANGES, value: "{{inputs.parameters.allowedSourceRanges}}"}
                            command:
                              - /bin/bash
                              - -c
                              - |
                                  set -u
                                  fail() { printf '%s' "$1" > /dev/termination-log; echo "$1"; exit 1; }
                                  if [ "$REQUESTED_ACCESS" = public ] && [ -z "$ALLOWED_RANGES" ]; then
                                    fail "networkAccess public needs at least one CIDR range in allowedSourceRanges"
                                  fi
                                  cluster=$(kubectl get clusters.postgresql.cnpg.io "$CLUSTER" -n "$NAMESPACE" --ignore-not-found -o json) || fail "cannot read cluster"
                                  [ -z "$cluster" ] && exit 0   # a new Cluster passes
                                  access=$(jq -r '.metadata.annotations.networkAccess // "private"' <<<"$cluster")
                                  [ "$access" != "$REQUESTED_ACCESS" ] && fail "networkAccess cannot change after create"
                                  current=$(jq -r '.metadata.annotations.deploymentMode' <<<"$cluster")
                                  if [ "$current" != "$REQUESTED_MODE" ] && { [ "$current" = ha-readable ] || [ "$REQUESTED_MODE" = ha-readable ]; }; then
                                    fail "deploymentMode cannot change from $current to $REQUESTED_MODE"
                                  fi
                                  # CNPG rejects synchronous replication on one instance.
                                  if [ "$REQUESTED_MODE" = single ]; then
                                    kubectl patch clusters.postgresql.cnpg.io "$CLUSTER" -n "$NAMESPACE" --type=merge \
                                      -p '{"spec":{"postgresql":{"synchronous":null}}}' || fail "cannot remove synchronous replication"
                                  fi
```

The full plan also defines `apply-network-policy`, `apply-public-ca`, the ops and cleanup RBAC templates and `patch-cluster-services` as anchors in the same `templates` list.

### modify

```yaml
      # Re-applies the same Secrets and Cluster with the current parameter values
      # and recreates the Database CR. CNPG reconciles member count, storage,
      # pool affinity, image and extensions.
      modify:
        outputParameters:
          postgresContainerImage: "$tasks.applycluster.resource.status.image"
          status: "$tasks.applycluster.resource.status.phase"
        workflow: *cnpgApplyWorkflow
```

### stop and start

Stop quiesces the instance by hibernating the CNPG Cluster. CNPG deletes the Postgres pods and keeps the PVCs, Secrets and ObjectStore, so a stopped instance pays only for storage.

```yaml
      stop:
        workflow:
          entrypoint: stop
          # arguments: namespace, instanceId
          templates:
            - name: stop
              dag:
                tasks:
                  - name: hibernatecluster
                    template: hibernate-cluster
                  # Then: create a ServiceAccount, ClusterRole and ClusterRoleBinding,
                  # run the NodeClaim cleanup Job, and delete the RBAC objects again.
            - name: hibernate-cluster
              resource:
                action: patch
                mergeStrategy: merge
                manifest: |
                  apiVersion: postgresql.cnpg.io/v1
                  kind: Cluster
                  metadata:
                    name: "{{inputs.parameters.instanceId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                    annotations:
                      cnpg.io/hibernation: "on"
```

The NodeClaim cleanup Job runs on Omnistrate-managed system nodes. It waits up to 15 minutes for the instance's pods to leave the Karpenter nodes, then deletes every NodeClaim whose node has been initialized for at least a minute, is not annotated `karpenter.sh/do-not-disrupt` and runs only DaemonSet or static pods. The Job always exits 0, because Karpenter consolidation removes any node it keeps. The Job sets `ttlSecondsAfterFinished` so that the TTL controller removes the Job together with its pod.

Start removes the hibernation and waits for every member:

```yaml
      start:
        workflow:
          entrypoint: start
          # arguments: namespace, instanceId, instances (derived from deploymentMode)
          templates:
            - name: wake-cluster
              resource:
                action: patch
                mergeStrategy: merge
                successCondition: status.readyInstances == {{inputs.parameters.instances}}
                failureCondition: status.phase == failed
                manifest: |
                  apiVersion: postgresql.cnpg.io/v1
                  kind: Cluster
                  metadata:
                    name: "{{inputs.parameters.instanceId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                    annotations:
                      cnpg.io/hibernation: "off"
```

### failover

The platform's failover API and its automatic recovery pass the failed replica as `$var.failedReplicaId`. CNPG already fails over on its own when the primary is lost, so this workflow only moves the primary away from a named replica that is still the primary.

```yaml
      failover:
        outputParameters:
          result: "$tasks.runpod.resource.status.containerStatuses.0.state.terminated.message"
        workflow:
          entrypoint: run
          arguments:
            parameters:
              - name: namespace
                value: "{{ $sys.namespace }}"
              - name: instanceId
                value: "{{ $sys.instanceId }}"
              - name: runId
                value: "{{ $func.uuidv4 }}"
              - name: failedReplicaId
                value: "{{ $var.failedReplicaId }}"
          # tasks: runpod (ops pod named <instanceId>-fo-<runId>), then cleanuppod
```

The ops pod reads the Cluster. It exits 0 with a JSON message when the named pod is not the primary or a switchover is already in progress. Otherwise it requests a switchover with the same status patch that the `cnpg` kubectl plugin's promote command makes:

```bash
patch=$(jq -cn --arg t "$target" --arg ts "$now" \
  '{status: {targetPrimary: $t, targetPrimaryTimestamp: $ts, phase: "Switchover in progress"}}')
kubectl patch clusters.postgresql.cnpg.io "$CLUSTER" -n "$NAMESPACE" --subresource=status --type=merge -p "$patch"
```

It then polls until `status.currentPrimary` equals the target and `status.phase` is `Cluster in healthy state`, and writes `{"previousPrimary": ..., "newPrimary": ...}` to the termination log.

### delete

| Task | What it does |
| --- | --- |
| `deletedatabase`, `deletecluster` | They remove the Database CR and the Cluster first, so that nothing writes WAL any more. |
| `deletesecret` | It removes the `basic-auth` Secret. |
| `deleteoldemptypod`, `emptybucket`, `deleteemptypod` | They empty the backup bucket with a short-lived pod and then remove the pod. |
| `deleteobjectstore`, `deletebackupsecret` | They remove the ObjectStore and the bucket Secret after the bucket is empty. |
| `deletecleanup*`, `deleterestoreobjectstore`, `deleterestoresecret` | They remove the cleanup RBAC and, for a restored instance, the read-only source ObjectStore and Secret. |
| `nodeclaimcleanup*` | They run the same NodeClaim cleanup as stop. |

Terraform can only delete an empty bucket, and the platform destroys the `backupBucket` resource after this workflow because the CR resource depends on it. The empty-bucket pod uses the Barman Cloud sidecar image, which has Python and boto3 and no shell:

```yaml
            - name: run-empty-bucket-pod
              resource:
                action: apply
                successCondition: status.phase == Succeeded
                failureCondition: status.phase == Failed
                manifest: |
                  apiVersion: v1
                  kind: Pod
                  metadata:
                    name: "{{inputs.parameters.instanceId}}-empty-backup-bucket"
                    namespace: "{{inputs.parameters.namespace}}"
                  spec:
                    restartPolicy: Never
                    activeDeadlineSeconds: 1800
                    containers:
                      - name: cleanup
                        image: ghcr.io/cloudnative-pg/plugin-barman-cloud-sidecar:v0.12.0
                        env:
                          - name: AWS_ACCESS_KEY_ID
                            valueFrom: {secretKeyRef: {name: "{{inputs.parameters.instanceId}}-backup-s3", key: ACCESS_KEY_ID, optional: true}}
                          - name: AWS_SECRET_ACCESS_KEY
                            valueFrom: {secretKeyRef: {name: "{{inputs.parameters.instanceId}}-backup-s3", key: ACCESS_SECRET_KEY, optional: true}}
                          - name: AWS_DEFAULT_REGION
                            valueFrom: {secretKeyRef: {name: "{{inputs.parameters.instanceId}}-backup-s3", key: REGION, optional: true}}
                          - name: BUCKET
                            valueFrom: {secretKeyRef: {name: "{{inputs.parameters.instanceId}}-backup-s3", key: BUCKET, optional: true}}
                          - name: ENDPOINT
                            valueFrom: {secretKeyRef: {name: "{{inputs.parameters.instanceId}}-backup-s3", key: ENDPOINT, optional: true}}
                        command:
                          - /venv/bin/python3
                          - -c
                          - |
                            import os, sys, time
                            bucket = os.environ.get("BUCKET", "")
                            if not bucket or not os.environ.get("AWS_ACCESS_KEY_ID"):
                                sys.exit(0)   # no Secret, nothing to delete
                            import boto3
                            from botocore.exceptions import ClientError
                            s3 = boto3.client("s3", endpoint_url=os.environ["ENDPOINT"])
                            for attempt in range(5):
                                try:
                                    for page in s3.get_paginator("list_objects_v2").paginate(Bucket=bucket):
                                        objs = [{"Key": o["Key"]} for o in page.get("Contents", [])]
                                        if objs:
                                            s3.delete_objects(Bucket=bucket, Delete={"Objects": objs, "Quiet": True})
                                    for page in s3.get_paginator("list_multipart_uploads").paginate(Bucket=bucket):
                                        for u in page.get("Uploads", []):
                                            s3.abort_multipart_upload(Bucket=bucket, Key=u["Key"], UploadId=u["UploadId"])
                                    if s3.list_objects_v2(Bucket=bucket, MaxKeys=1).get("KeyCount", 0) == 0:
                                        sys.exit(0)
                                except ClientError as e:
                                    if e.response.get("Error", {}).get("Code") == "NoSuchBucket":
                                        sys.exit(0)
                                time.sleep(15)
                            sys.exit(1)
```

### backup

The backup workflow creates a CNPG `Backup` CR named after the Omnistrate snapshot. The CR also carries the coordinates and the read-only credential of this instance's bucket as annotations, and the output parameters copy them into the snapshot metadata.

```yaml
      backup:
        outputParameters:
          backupId: "$tasks.createbackup.resource.status.backupId"
          backupName: "$tasks.createbackup.resource.status.backupName"
          backupStatus: "$tasks.createbackup.resource.status.phase"
          sourceBucketName: "$tasks.createbackup.resource.metadata.annotations.sourceBucketName"
          sourceS3Endpoint: "$tasks.createbackup.resource.metadata.annotations.sourceS3Endpoint"
          sourceBucketRegion: "$tasks.createbackup.resource.metadata.annotations.sourceBucketRegion"
          sourceAccessKeyId: "$tasks.createbackup.resource.metadata.annotations.sourceAccessKeyId"
          sourceSecretAccessKey: "$tasks.createbackup.resource.metadata.annotations.sourceSecretAccessKey"
        workflow:
          entrypoint: backup
          arguments:
            parameters:
              - {name: namespace, value: "{{ $sys.namespace }}"}
              - {name: instanceId, value: "{{ $sys.instanceId }}"}
              - {name: snapshotId, value: "{{ $sys.snapshot.id }}"}
              - {name: snapshotTime, value: "{{ $sys.snapshot.time }}"}
              - {name: backupBucketName, value: "{{ $backupBucket.out.bucket_name }}"}
              - {name: backupS3Endpoint, value: "{{ $backupBucket.out.s3_endpoint }}"}
              - {name: backupBucketRegion, value: "{{ $backupBucket.out.bucket_region }}"}
              - {name: readerAccessKeyId, value: "{{ $backupBucket.out.reader_access_key_id }}"}
              - {name: readerSecretAccessKey, value: "{{ $backupBucket.out.reader_secret_access_key }}"}
          templates:
            # dag: one task, createbackup -> apply-backup
            - name: apply-backup
              resource:
                action: apply
                successCondition: status.phase == completed
                failureCondition: status.phase == failed
                manifest: |
                  apiVersion: postgresql.cnpg.io/v1
                  kind: Backup
                  metadata:
                    name: "{{inputs.parameters.snapshotId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                    annotations:
                      omnistrate.io/snapshot-id: "{{inputs.parameters.snapshotId}}"
                      omnistrate.io/snapshot-time: "{{inputs.parameters.snapshotTime}}"
                      sourceBucketName: "{{inputs.parameters.backupBucketName}}"
                      sourceS3Endpoint: "{{inputs.parameters.backupS3Endpoint}}"
                      sourceBucketRegion: "{{inputs.parameters.backupBucketRegion}}"
                      sourceAccessKeyId: "{{inputs.parameters.readerAccessKeyId}}"
                      sourceSecretAccessKey: "{{inputs.parameters.readerSecretAccessKey}}"
                  spec:
                    method: plugin
                    target: primary
                    pluginConfiguration:
                      name: barman-cloud.cloudnative-pg.io
                    cluster:
                      name: "{{inputs.parameters.instanceId}}"
```

### deleteBackup

The platform runs deleteBackup for expired scheduled snapshots, for manual snapshots that a customer deletes, and for the snapshots of an instance that is being deleted. The source instance may already be gone, so the cleanup pod runs in the `default` namespace, which exists in every cluster.

| Task | What it does |
| --- | --- |
| `applycleanupsa`, `applycleanuprole`, `applycleanupbinding` | They create a ServiceAccount, ClusterRole and ClusterRoleBinding named `<snapshotId>-cleanup`. The role can only get the instance's namespace, its `<instanceId>-backup-s3` Secret and the Backup CR named after the snapshot. |
| `deleteoldpod`, `deletebackupobjects`, `deletepod` | A pod in `default` reads the Secret and the Backup CR through the API server, runs `barman-cloud-backup-list` and `barman-cloud-backup-delete --backup-id <id>`, and is removed afterwards. |
| `deletecleanupbinding`, `deletecleanuprole`, `deletecleanupsa` | They remove the temporary RBAC objects. |
| `deletebackupcr` | It deletes the Backup CR. A delete in a missing namespace succeeds. |

The pod exits 0 when the namespace, the Secret, the Backup CR, the bucket or the backup no longer exists. `barman-cloud-backup-delete` also removes the WAL files that no remaining backup needs, and the ObjectStore has no Barman retention policy, so only deleteBackup removes base backups.

```python
common = ["--cloud-provider", "aws-s3", "--endpoint-url", endpoint]
source = f"s3://{bucket}/"
subprocess.run(["barman-cloud-backup-list", "--format", "json", *common, source, server_name], ...)
subprocess.run(["barman-cloud-backup-delete", *common, "--backup-id", backup_id, source, server_name], ...)
```

### restore

Restore runs in place of create for a new instance made from a snapshot. The new instance has its own bucket from its own `backupBucket` resource and archives WAL there. It reads the source bucket through a second ObjectStore built from `$sys.restore.metadata`, because the new instance cannot read the Terraform outputs of the source instance. Restore therefore needs the source instance to exist.

Metadata flow:

1. The backup workflow writes the source bucket coordinates and the reader key as annotations on the Backup CR.
2. The backup `outputParameters` copy them into the snapshot metadata.
3. The restore workflow reads them as `{{ $sys.restore.metadata.<key> }}`.

```yaml
      restore:
        outputParameters:
          status: "$tasks.applycluster.resource.status.phase"
        workflow:
          entrypoint: restore
          arguments:
            parameters:
              - {name: namespace, value: "{{ $sys.namespace }}"}
              - {name: instanceId, value: "{{ $sys.targetInstanceId }}"}
              - {name: sourceInstanceId, value: "{{ $sys.sourceInstanceId }}"}
              - {name: restoreSnapshotId, value: "{{ $sys.restore.snapshotId }}"}
              - {name: restoreSnapshotTime, value: "{{ $sys.restore.snapshotTime }}"}
              - {name: backupId, value: "{{ $sys.restore.metadata.backupId }}"}
              - {name: sourceBucketName, value: "{{ $sys.restore.metadata.sourceBucketName }}"}
              - {name: sourceS3Endpoint, value: "{{ $sys.restore.metadata.sourceS3Endpoint }}"}
              - {name: sourceBucketRegion, value: "{{ $sys.restore.metadata.sourceBucketRegion }}"}
              - {name: sourceAccessKeyId, value: "{{ $sys.restore.metadata.sourceAccessKeyId }}"}
              - {name: sourceSecretAccessKey, value: "{{ $sys.restore.metadata.sourceSecretAccessKey }}"}
              # $sys.deployment.resourceID resolves to the other resource during a
              # restore, so the CR resource ID is a constant here.
              - {name: resourceLabel, value: "<CNPG_RESOURCE_ID>"}
              # $sys.network.externalClusterEndpoint does not resolve during a
              # restore, so the host name is built from values that do.
              - name: externalClusterEndpoint
                value: "<CNPG_RESOURCE_ID>.{{ $sys.targetInstanceId }}.{{ $sys.deploymentCell.ID }}.{{ $sys.deploymentCell.region }}.<ORG_DNS_SUFFIX>"
              # ... the same derived values and $backupBucket.out.* values as create
```

The restore DAG runs the create tasks plus three more. `applyinstancecertificate` applies the cert-manager Certificate that the platform issues for a created instance but not for a restored one. `createrestoresecret` and `createrestoreobjectstore` call the same `apply-backup-secret` and `apply-object-store` templates with the instance ID suffixed by `-restore` and the source bucket values. `apply-restore-cluster` replaces `apply-cluster`, with `bootstrap.recovery` in place of `bootstrap.initdb`:

```yaml
                  metadata:
                    annotations:
                      omnistrate.io/restored-from-instance: "{{inputs.parameters.sourceInstanceId}}"
                      omnistrate.io/restored-from-snapshot: "{{inputs.parameters.restoreSnapshotId}}"
                      omnistrate.io/restored-from-backup: "{{inputs.parameters.backupId}}"
                  spec:
                    plugins:
                      - name: barman-cloud.cloudnative-pg.io
                        isWALArchiver: true
                        parameters:
                          barmanObjectName: "{{inputs.parameters.instanceId}}-backup"   # the new bucket
                    bootstrap:
                      recovery:
                        source: origin
                        database: "{{inputs.parameters.postgresqlDatabase}}"
                        owner: "{{inputs.parameters.postgresqlUsername}}"
                        secret:
                          name: basic-auth
                        recoveryTarget:
                          backupID: "{{inputs.parameters.backupId}}"
                          targetImmediate: true   # stop at the end of the base backup
                    externalClusters:
                      - name: origin
                        plugin:
                          name: barman-cloud.cloudnative-pg.io
                          parameters:
                            barmanObjectName: "{{inputs.parameters.instanceId}}-restore-backup"
                            serverName: "{{inputs.parameters.sourceInstanceId}}"
```

### The ops script ConfigMap and the ops Job

Every lifecycle step that needs logic runs one shell script, stored per instance in a ConfigMap named `<instance>-ops`, with an action name as its first argument. The create, modify, stop, start, delete, backup and restore workflows run it in a Job. The console custom workflows run it in a bare Pod. Lifecycle actions exit 1 on failure, so the Job fails and the workflow fails. Console actions always exit 0 and write a JSON document to the termination message.

```yaml
- &runOpsJobTemplate
  name: run-ops-job
  inputs:
    parameters:
      - name: namespace
      - name: instanceId
      - name: runId
      - name: action
      - name: short
  resource:
    action: apply
    successCondition: status.succeeded > 0
    failureCondition: status.failed > 0
    manifest: |
      apiVersion: batch/v1
      kind: Job
      metadata:
        name: "{{inputs.parameters.instanceId}}-{{inputs.parameters.short}}-{{inputs.parameters.runId}}"
        namespace: "{{inputs.parameters.namespace}}"
      spec:
        backoffLimit: 0
        activeDeadlineSeconds: 7200
        ttlSecondsAfterFinished: 600
        template:
          spec:
            restartPolicy: Never
            serviceAccountName: "{{inputs.parameters.instanceId}}-ops"
            # Omnistrate-managed system nodes only, never a database VM.
            affinity:
              nodeAffinity:
                requiredDuringSchedulingIgnoredDuringExecution:
                  nodeSelectorTerms:
                    - matchExpressions:
                      - key: omnistrate.com/managed-by
                        operator: In
                        values: [omnistrate]
                      - key: karpenter.sh/nodepool
                        operator: DoesNotExist
            tolerations:
              - key: CriticalAddonsOnly
                operator: Exists
            volumes:
              - name: ops
                configMap:
                  name: "{{inputs.parameters.instanceId}}-ops"
                  defaultMode: 0555
            containers:
              - name: ops
                image: <KUBECTL_IMAGE>     # any image with bash, kubectl, jq and the AWS CLI
                terminationMessagePolicy: File
                volumeMounts:
                  - name: ops
                    mountPath: /ops
                env:
                  - name: NAMESPACE
                    value: "{{inputs.parameters.namespace}}"
                  - name: CLUSTER
                    value: "{{inputs.parameters.instanceId}}"
                command: [/bin/bash, /ops/ops.sh, "{{inputs.parameters.action}}"]
```

The Job name carries `{{ $func.uuidv4 }}` as `runId`, so a run never picks up the finished Job of an earlier run. The script starts with these helpers, which define the output convention:

```bash
log()  { echo "$(date -u +%H:%M:%S) $*"; }
fail() { printf '%s' "$1" > /dev/termination-log; echo "$1"; exit 1; }   # lifecycle failure
out()  { printf '%s' "$1" > /dev/termination-log; echo "$1"; exit 0; }   # console result
err()  { out "$(jq -cn --arg e "$1" '{error: $e}')"; }                    # console error, still exit 0
arg()  { printf '%s' "${!1:-}" | base64 -d 2>/dev/null; }                 # decode a base64 input P1..P4
```

### Guard, apply, reconcile and read

The create workflow of every plan has the same four stages, and `modify` reuses the create workflow through a YAML anchor (`workflow: *applyWorkflow`).

1. A guard step runs the ops script with `action: guard`. It rejects a change of a create-only parameter, a version downgrade, a storage shrink, and public network access without source ranges, before anything is applied. The guard reads the current values from annotations on the operator CR.
2. The apply steps apply Secrets, Services and the operator CR. The CR apply has no `successCondition`, because right after a modify the CR status can still describe the previous generation.
3. A reconcile step runs the ops script with `action: reconcile`. It waits until the operator has reconciled the current generation, performs offline volume expansion where needed, and waits for cluster health.
4. A read step patches the CR with `action: patch` and a `successCondition`, and the workflow `outputParameters` read from that step.

### Readiness gating with successCondition

The specs gate readiness in two layers. The reconcile Job holds the real readiness logic, and the Job template uses `successCondition: status.succeeded > 0`. The final read step then uses a `successCondition` on the CR status as a second check:

| Service | Read step successCondition |
|---|---|
| Kafka | `status.kafkaVersion == {{inputs.parameters.kafkaVersion}}` |
| ClickHouse | `status.status == Completed` |
| MySQL | `status.state == ready, status.pxc.ready == {{inputs.parameters.memberCount}}, status.haproxy.ready == {{inputs.parameters.haproxyCount}}` |

Other gating conditions in the specs are `status.phase == Succeeded` for ops pods, `status.state == paused` for the MySQL stop patch, `status.state == ready` for the MySQL start patch, and `status.state == Succeeded` with `failureCondition: status.state == Failed` for the MySQL backup and restore CRs.

### Output parameters from annotations

Omnistrate resolves output parameters only from fields that the task's own manifest sets. The read step therefore re-applies the annotations that the apply step already set, and the outputs read them back:

```yaml
create:
  outputParameters: &outputs
    deploymentMode: "$tasks.readchi.resource.metadata.annotations.deploymentMode"
    httpsEndpoint: "$tasks.readchi.resource.metadata.annotations.httpsEndpoint"
    status: "$tasks.readchi.resource.status.status"
  workflow: &applyWorkflow
    # ...
modify:
  outputParameters: *outputs
  workflow: *applyWorkflow
```

## Custom workflows

The plan defines four verbs:

| Verb | Purpose |
| --- | --- |
| `vectorListIndexes` | It lists vector, halfvec and sparsevec columns and their indexes. |
| `vectorCreateIndex` | It builds an HNSW or IVFFlat index with `CREATE INDEX CONCURRENTLY`. Its parameters use options enums and regex-validated identifiers such as `^[a-z_][a-z0-9_]{0,62}$`. |
| `switchover` | It promotes a standby with a clean switchover. An empty `targetMember` picks the healthy standby with the highest replay LSN. |
| `describeMembers` | It returns each member's role, node, readiness and replication lag. |

Each verb runs one short-lived pod and returns a JSON document through the container's termination message. The verbs set `readOnly: false` even when the query only reads, because a `readOnly` workflow may only use the `get` action and these workflows create a pod. Query errors also end the pod with exit code 0 and return `{"error": "..."}`, because a failed workflow records no outputs.

Complete example:

```yaml
    customWorkflows:
      - verb: vectorListIndexes
        displayName: List vector columns and indexes
        description: Lists columns of type vector, halfvec or sparsevec and the indexes on them.
        # A readOnly workflow may only use the get action, and this one creates a pod.
        readOnly: false
        outputParameters:
          result: "$tasks.runquery.resource.status.containerStatuses.0.state.terminated.message"
          phase: "$tasks.runquery.resource.status.phase"
        workflow:
          entrypoint: run
          arguments:
            parameters:
              - name: namespace
                value: "{{ $sys.namespace }}"
              - name: instanceId
                value: "{{ $sys.instanceId }}"
              - name: runId
                value: "{{ $func.uuidv4 }}"
              - name: karpenterNodePool
                value: "{{ $var.karpenterNodePool }}"
              - name: postgresImage
                value: "{{ $var.postgresImage }}"
              - name: postgresqlDatabase
                value: "{{ $var.postgresqlDatabase }}"
          templates:
            - name: run
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: runId
                  - name: karpenterNodePool
                  - name: postgresImage
                  - name: postgresqlDatabase
              dag:
                tasks:
                  - name: runquery
                    template: run-query
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                        - {name: runId, value: "{{inputs.parameters.runId}}"}
                        - {name: karpenterNodePool, value: "{{inputs.parameters.karpenterNodePool}}"}
                        - {name: postgresImage, value: "{{inputs.parameters.postgresImage}}"}
                        - {name: postgresqlDatabase, value: "{{inputs.parameters.postgresqlDatabase}}"}
                  # The pod is removed after its result is captured.
                  - name: cleanupquery
                    template: delete-query
                    dependencies: [runquery]
                    arguments:
                      parameters:
                        - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                        - {name: podName, value: "{{inputs.parameters.instanceId}}-vl-{{inputs.parameters.runId}}"}
            - name: delete-query
              inputs:
                parameters:
                  - name: namespace
                  - name: podName
              resource:
                action: delete
                flags:
                  - --ignore-not-found=true
                manifest: |
                  apiVersion: v1
                  kind: Pod
                  metadata:
                    name: "{{inputs.parameters.podName}}"
                    namespace: "{{inputs.parameters.namespace}}"
            # Returns {"rows": [...]} or {"error": "..."}.
            - name: run-query
              inputs:
                parameters:
                  - name: namespace
                  - name: instanceId
                  - name: runId
                  - name: karpenterNodePool
                  - name: postgresImage
                  - name: postgresqlDatabase
              resource:
                action: apply
                successCondition: status.phase == Succeeded
                failureCondition: status.phase == Failed
                manifest: |
                  apiVersion: v1
                  kind: Pod
                  metadata:
                    name: "{{inputs.parameters.instanceId}}-vl-{{inputs.parameters.runId}}"
                    namespace: "{{inputs.parameters.namespace}}"
                    labels:
                      omnistrate.com/managed-by: omnistrate
                      app.kubernetes.io/component: postgres-action
                      omnistrate.com/db-cluster: "{{inputs.parameters.instanceId}}"
                  spec:
                    restartPolicy: Never
                    activeDeadlineSeconds: 900
                    tolerations:
                      - key: omnistrate.com/dedicated
                        operator: Equal
                        value: db
                        effect: NoSchedule
                    affinity:
                      nodeAffinity:
                        requiredDuringSchedulingIgnoredDuringExecution:
                          nodeSelectorTerms:
                            - matchExpressions:
                              - key: karpenter.sh/nodepool
                                operator: In
                                values:
                                - "{{inputs.parameters.karpenterNodePool}}"
                              - key: omnistrate.com/managed-by
                                operator: In
                                values:
                                - omnistrate
                    containers:
                      - name: psql
                        image: "{{inputs.parameters.postgresImage}}"
                        terminationMessagePolicy: File
                        resources:
                          requests:
                            cpu: 50m
                            memory: 64Mi
                        env:
                          - name: PGHOST
                            value: "{{inputs.parameters.instanceId}}-rw"
                          - name: PGDATABASE
                            value: "{{inputs.parameters.postgresqlDatabase}}"
                          - name: PGUSER
                            valueFrom:
                              secretKeyRef: {name: basic-auth, key: username}
                          - name: PGPASSWORD
                            valueFrom:
                              secretKeyRef: {name: basic-auth, key: password}
                        command:
                          - /bin/bash
                          - -c
                          - |
                            set -uo pipefail
                            # Kubernetes caps the termination message at 4096 bytes,
                            # so the query returns at most 25 rows.
                            out=$(psql -X -v ON_ERROR_STOP=1 -tA <<'SQL' 2>&1
                            SELECT json_build_object('rows', coalesce(json_agg(r), '[]'::json))
                            FROM (
                              SELECT n.nspname AS schema, c.relname AS "table", a.attname AS "column",
                                     format_type(a.atttypid, a.atttypmod) AS type, i.relname AS index
                              FROM pg_attribute a
                              JOIN pg_class c ON c.oid = a.attrelid AND c.relkind IN ('r', 'p')
                              JOIN pg_namespace n ON n.oid = c.relnamespace
                              JOIN pg_type t ON t.oid = a.atttypid AND t.typname IN ('vector', 'halfvec', 'sparsevec')
                              LEFT JOIN pg_index x ON x.indrelid = c.oid AND a.attnum = ANY (x.indkey)
                              LEFT JOIN pg_class i ON i.oid = x.indexrelid
                              WHERE a.attnum > 0 AND NOT a.attisdropped
                              LIMIT 25
                            ) r;
                            SQL
                            )
                            if [ $? -ne 0 ]; then
                              printf '%s' "{\"error\": $(printf '%s' "$out" | head -c 3000 | jq -Rs .)}" > /dev/termination-log
                              exit 0
                            fi
                            printf '%s' "$out" | head -c 4000 > /dev/termination-log
```

Notes:

- An earlier version of the psql pod used a fixed name with a delete task before and after the run. The ops pods of `switchover` and `describeMembers` use the `{{ $func.uuidv4 }}` run ID instead, and this example follows that pattern.
- The `postgresImage` used here has `psql` but no `jq`, so a real image needs `jq` or another JSON escaper. An image without `jq` can escape the error text with `sed`.
- The ops pods for `switchover` and `describeMembers` run an image with `kubectl` and `jq` (`<OPS_IMAGE_WITH_KUBECTL_AND_JQ>`) with `serviceAccountName: <instanceId>-ops`, use `kubectl` and `jq`, and run on system nodes (`karpenter.sh/nodepool DoesNotExist`).
- A custom workflow parameter with `defaultValue: ""` must still be sent by the caller, for example `targetMember: ""`, because the platform fails a run whose input has no value.

### Console output convention

Every console custom workflow in the three specs follows the same contract:

- The workflow runs a short-lived Pod on the Omnistrate system nodes and returns one JSON document through the Pod's termination message, which limits the result to 4096 bytes.
- The output parameter is `result: "$tasks.<task>.resource.status.containerStatuses.0.state.terminated.message"`, and the Kafka and ClickHouse specs add `phase: "$tasks.<task>.resource.status.phase"`.
- Errors are results of the form `{"error": "..."}` with exit code 0, because a failed workflow records no outputs.
- Inputs reach the pod base64-encoded through `$func.base64encode($var.x)`, because Omnistrate splits `$func` arguments at commas and raw values would also need YAML quoting.
- The Pod name contains `{{ $func.uuidv4 }}`, and a final DAG task deletes the Pod after its result is captured.
- `readOnly` is `false` even for read-only actions, because a `readOnly` workflow may only use the `get` action and these workflows create a Pod.
- A `fit` helper trims list results below about 3900 bytes and sets `truncated: true`.

The `describeMembers` result shape is shared across the three plans:

```json
{"mode": "ha", "members": [{"name": "...", "role": "writer|reader|standby|replica|controller+broker", "node": "...", "ready": true, "status": "healthy|starting|stopping|failed", "replicationLagBytes": null}]}
```

## Clustered and multi-endpoint services

The services below reuse the building blocks above. These subsections cover what differs from a single-endpoint database.

### Kafka with Strimzi

#### Topology

`deploymentMode` is create-only. In `single` mode one node runs the combined broker and controller roles with replication factor 1. In `ha` mode three nodes run the combined roles on separate VMs with replication factor 3, `min.insync.replicas` 2 or 3, and unclean leader election disabled. The node count is fixed by the mode, so the plan has no `addCapacity` or `removeCapacity` and no scaling workflow.

#### Per-broker external addressing and endpointConfiguration

Kafka clients connect to a bootstrap address and then to each broker's own address. The Strimzi `loadbalancer` listener creates one load balancer Service for the bootstrap address and one per broker. external-dns publishes the bootstrap host and one host per broker, `b<nodeId>-<bootstrap host>`, and each broker advertises its own host.

The `endpointConfiguration` lists only the bootstrap endpoint. The broker hosts are not Omnistrate endpoints, because their number depends on the mode.

```yaml
endpointConfiguration:
  bootstrap:
    host: "$sys.network.externalClusterEndpoint"
    ports:
      - 9094
    primary: true
    networkingType: PRIVATE

network:
  ports:
    - 9094
```

The bootstrap address also goes into an annotation on the Kafka CR, from which the `bootstrapServers` output parameter reads it. The cluster CA certificate of the internal listener is an output as well:

```yaml
create:
  outputParameters: &kafkaOutputs
    bootstrapServers: "$tasks.readkafka.resource.metadata.annotations.bootstrapServers"
    kafkaVersion: "$tasks.readkafka.resource.status.kafkaVersion"
    clusterId: "$tasks.readkafka.resource.status.clusterId"
    # Strimzi lists the listeners by name, so the internal "tls" listener is entry 1.
    clusterCaCert: "$tasks.readkafka.resource.status.listeners.1.certificates.0"
```

#### TLS and SASL listeners in the Kafka CR

The Kafka CR has two listeners, both TLS with SCRAM-SHA-512. The internal listener serves in-cluster clients and the ops Jobs. The external listener uses the instance's publicly trusted wildcard certificate through `brokerCertChainAndKey`. The ops script copies that certificate into its own Secret and re-encodes the key to PKCS8, because Strimzi needs PKCS8, and a daily CronJob refreshes the copy so that renewals reach the brokers.

```yaml
apiVersion: kafka.strimzi.io/v1
kind: Kafka
metadata:
  name: "{{inputs.parameters.instanceId}}"
  namespace: "{{inputs.parameters.namespace}}"
  annotations:
    strimzi.io/pause-reconciliation: "false"
    # Read by the guard, describeMembers and the outputs.
    deploymentMode: "{{inputs.parameters.deploymentMode}}"
    networkAccess: "{{inputs.parameters.networkAccess}}"
    bootstrapServers: "{{inputs.parameters.externalClusterEndpoint}}:9094"
    adminUsername: admin
spec:
  kafka:
    version: "{{inputs.parameters.kafkaVersion}}"
    image: "{{inputs.parameters.kafkaImage}}"
    listeners:
      - name: tls
        port: 9093
        type: internal
        tls: true
        authentication:
          type: scram-sha-512
      - name: external
        port: 9094
        type: loadbalancer
        tls: true
        authentication:
          type: scram-sha-512
        configuration:
          allocateLoadBalancerNodePorts: false
          loadBalancerSourceRanges: [0.0.0.0/32, {{inputs.parameters.allowedSourceRanges}}]
          brokerCertChainAndKey:
            secretName: "{{inputs.parameters.instanceId}}-kafka-public-tls"
            certificate: tls.crt
            key: tls.key
          bootstrap:
            alternativeNames:
              - "{{inputs.parameters.externalClusterEndpoint}}"
            annotations:
              external-dns.alpha.kubernetes.io/hostname: "{{inputs.parameters.externalClusterEndpoint}}"
              external-dns.alpha.kubernetes.io/ttl: "60"
              service.beta.kubernetes.io/aws-load-balancer-scheme: "{{inputs.parameters.lbScheme}}"   # cloud-specific
          advertisedHostTemplate: "b{nodeId}-{{inputs.parameters.externalClusterEndpoint}}"
          perBrokerAnnotationsTemplate:
            external-dns.alpha.kubernetes.io/hostname: "b{nodeId}-{{inputs.parameters.externalClusterEndpoint}}"
            external-dns.alpha.kubernetes.io/ttl: "60"
            service.beta.kubernetes.io/aws-load-balancer-scheme: "{{inputs.parameters.lbScheme}}"   # cloud-specific
    authorization:
      type: simple
      superUsers:
        - admin
    config:
      default.replication.factor: {{inputs.parameters.replicas}}
      min.insync.replicas: {{inputs.parameters.minInsyncReplicas}}
      offsets.topic.replication.factor: {{inputs.parameters.replicas}}
      transaction.state.log.replication.factor: {{inputs.parameters.replicas}}
      transaction.state.log.min.isr: {{inputs.parameters.minInsyncReplicas}}
      unclean.leader.election.enable: false
      log.retention.hours: {{inputs.parameters.retentionHours}}
      log.local.retention.ms: {{inputs.parameters.localRetentionMs}}
      rlmm.config.remote.log.metadata.topic.replication.factor: {{inputs.parameters.replicas}}
      rlmm.config.remote.log.metadata.topic.min.isr: {{inputs.parameters.minInsyncReplicas}}
    # tieredStorage: see the next section.
  entityOperator:
    topicOperator: {}
    userOperator: {}
```

The admin user is a `KafkaUser` whose password comes from a Secret that the create workflow writes from the `adminPassword` parameter:

```yaml
apiVersion: kafka.strimzi.io/v1
kind: KafkaUser
metadata:
  name: admin
  namespace: "{{inputs.parameters.namespace}}"
  labels:
    strimzi.io/cluster: "{{inputs.parameters.instanceId}}"
spec:
  authentication:
    type: scram-sha-512
    password:
      valueFrom:
        secretKeyRef:
          name: "{{inputs.parameters.instanceId}}-admin-password"
          key: password
```

#### Tiered storage bucket and how the Kafka CR consumes it

Kafka has no traditional backup and restore in this plan, so the plan has no `backupConfiguration` and no `backup`, `deleteBackup` or `restore` workflows. KIP-405 tiered storage keeps closed log segments in a per-instance bucket created by the internal `tieredStorageBucket` Terraform resource. The create workflow passes the module outputs into a Secret and into the Kafka CR:

```yaml
- name: bucketName
  value: "{{ $tieredStorageBucket.out.bucket_name }}"
- name: bucketRegion
  value: "{{ $tieredStorageBucket.out.bucket_region }}"
- name: s3Endpoint
  value: "{{ $tieredStorageBucket.out.s3_endpoint }}"
- name: accessKeyId
  value: "{{ $tieredStorageBucket.out.writer_access_key_id }}"
- name: secretAccessKey
  value: "{{ $tieredStorageBucket.out.writer_secret_access_key }}"
```

The writer key reaches the brokers as environment variables, and the Kafka CR references them through Strimzi's `strimzienv` config provider, so the key never appears in the CR:

```yaml
# Kafka CR, spec.kafka
tieredStorage:
  type: custom
  remoteStorageManager:
    className: io.aiven.kafka.tieredstorage.RemoteStorageManager
    classPath: "/opt/kafka/plugins/tiered-storage/core/*:/opt/kafka/plugins/tiered-storage/s3/*"
    config:
      storage.backend.class: io.aiven.kafka.tieredstorage.storage.s3.S3Storage
      storage.s3.bucket.name: "{{inputs.parameters.bucketName}}"
      storage.s3.region: "{{inputs.parameters.bucketRegion}}"
      storage.s3.endpoint.url: "{{inputs.parameters.s3Endpoint}}"   # omit on AWS S3
      storage.s3.path.style.access.enabled: "true"                    # needed for many S3-compatible stores
      storage.aws.access.key.id: "${strimzienv:TS_AWS_ACCESS_KEY_ID}"
      storage.aws.secret.access.key: "${strimzienv:TS_AWS_SECRET_ACCESS_KEY}"
      chunk.size: "4194304"
      fetch.chunk.cache.class: io.aiven.kafka.tieredstorage.fetch.cache.DiskChunkCache
      fetch.chunk.cache.path: /mnt/tiered-storage-cache
      fetch.chunk.cache.size: "1073741824"
```

The image is the Strimzi Kafka image with the Aiven tiered storage plugin added. Kafka has no broker default for `remote.storage.enable`, so a CronJob runs the ops script's `tierTopics` action every 5 minutes and enables tiered storage on every topic that has no explicit setting, except internal and compacted topics.

#### KafkaNodePool

One `KafkaNodePool` named `combined` holds the nodes. `deleteClaim: false` keeps the volumes when Strimzi deletes the pods, so that only the delete workflow removes them.

```yaml
apiVersion: kafka.strimzi.io/v1
kind: KafkaNodePool
metadata:
  name: combined
  namespace: "{{inputs.parameters.namespace}}"
  labels:
    strimzi.io/cluster: "{{inputs.parameters.instanceId}}"
spec:
  replicas: {{inputs.parameters.replicas}}
  roles:
    - controller
    - broker
  storage:
    type: jbod
    volumes:
      - id: 0
        type: persistent-claim
        size: "{{inputs.parameters.storageGiB}}Gi"
        class: <STORAGE_CLASS>
        deleteClaim: false
        kraftMetadata: shared
  resources:
    requests:
      cpu: "{{inputs.parameters.brokerCpu}}"
      memory: "{{inputs.parameters.brokerMemory}}"
    limits:
      memory: "{{inputs.parameters.brokerMemory}}"   # Strimzi sizes the JVM heap from the limit
  template:
    persistentVolumeClaim:
      metadata:
        labels:
          omnistrate.com/resource: "{{inputs.parameters.resourceLabel}}"
    pod:
      metadata:
        labels:
          omnistrate.com/db-cluster: "{{inputs.parameters.instanceId}}"
          omnistrate.com/include-customer-billing: "true"
      terminationGracePeriodSeconds: 120
      volumes:
        - name: tiered-storage-cache
          emptyDir:
            sizeLimit: 2Gi
    kafkaContainer:
      env:
        - name: TS_AWS_ACCESS_KEY_ID
          valueFrom:
            secretKeyRef:
              name: "{{inputs.parameters.instanceId}}-tiered-storage"
              key: AWS_ACCESS_KEY_ID
        - name: TS_AWS_SECRET_ACCESS_KEY
          valueFrom:
            secretKeyRef:
              name: "{{inputs.parameters.instanceId}}-tiered-storage"
              key: AWS_SECRET_ACCESS_KEY
      volumeMounts:
        - name: tiered-storage-cache
          mountPath: /mnt/tiered-storage-cache
```

The broker CPU and memory requests are derived from the selected node pool with nested `$func.if` expressions in the workflow arguments.

#### Topic and user management custom workflows

The plan has seven console custom workflows: `describeMembers`, `listTopics`, `createTopic`, `deleteTopic`, `listUsers`, `createUser` and `deleteUser`. Each one runs the ops script in a Pod. The topic and user actions create or delete `KafkaTopic` and `KafkaUser` resources, which the entity operator reconciles, and then poll the resource's `Ready` condition for up to 2 minutes. `createUser` stores the password in a Secret labelled `omnistrate.com/kafka-user-of: <instance>` and grants topic ACLs plus read access to consumer groups.

The first workflow defines the DAG and the two Pod templates under YAML anchors, and the other workflows reference them. This complete `createTopic` example shows the anchors inline:

```yaml
customWorkflows:
  - verb: createTopic
    displayName: Create topic
    description: Creates a topic through a KafkaTopic resource, with tiered storage enabled.
    readOnly: false
    apiParameters:
      - key: topicName
        displayName: Topic name
        description: 1 to 63 lowercase letters, digits, dots or hyphens
        type: String
        required: false
        defaultValue: ""
      - key: partitions
        displayName: Partitions
        description: Number of partitions, 1 to 1000. Empty means 1.
        type: String
        required: false
        defaultValue: ""
      - key: replicationFactor
        displayName: Replication factor
        description: Empty means the deployment mode's default.
        type: String
        required: false
        defaultValue: ""
      - key: retentionHours
        displayName: Retention (hours)
        description: Hours to keep messages, or -1 for no limit. Empty means 168.
        type: String
        required: false
        defaultValue: ""
    outputParameters:
      result: "$tasks.runpod.resource.status.containerStatuses.0.state.terminated.message"
      phase: "$tasks.runpod.resource.status.phase"
    workflow:
      entrypoint: run
      arguments:
        parameters:
          - name: namespace
            value: "{{ $sys.namespace }}"
          - name: instanceId
            value: "{{ $sys.instanceId }}"
          - name: runId
            value: "{{ $func.uuidv4 }}"
          - name: action
            value: createTopic
          - name: p1
            value: "{{ $func.base64encode($var.topicName) }}"
          - name: p2
            value: "{{ $func.base64encode($var.partitions) }}"
          - name: p3
            value: "{{ $func.base64encode($var.replicationFactor) }}"
          - name: p4
            value: "{{ $func.base64encode($var.retentionHours) }}"
      templates:
        - &runOpsDag
          name: run
          inputs:
            parameters: [{name: namespace}, {name: instanceId}, {name: runId}, {name: action}, {name: p1}, {name: p2}, {name: p3}, {name: p4}]
          dag:
            tasks:
              - name: runpod
                template: run-ops-pod
                arguments:
                  parameters:
                    - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                    - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                    - {name: runId, value: "{{inputs.parameters.runId}}"}
                    - {name: action, value: "{{inputs.parameters.action}}"}
                    - {name: p1, value: "{{inputs.parameters.p1}}"}
                    - {name: p2, value: "{{inputs.parameters.p2}}"}
                    - {name: p3, value: "{{inputs.parameters.p3}}"}
                    - {name: p4, value: "{{inputs.parameters.p4}}"}
              # The pod is removed after its result is captured.
              - name: cleanuppod
                template: delete-ops-pod
                dependencies: [runpod]
                arguments:
                  parameters:
                    - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                    - {name: podName, value: "{{inputs.parameters.instanceId}}-ops-{{inputs.parameters.runId}}"}
        - &deleteOpsPodTemplate
          name: delete-ops-pod
          inputs:
            parameters: [{name: namespace}, {name: podName}]
          resource:
            action: delete
            flags: [--ignore-not-found=true]
            manifest: |
              apiVersion: v1
              kind: Pod
              metadata:
                name: "{{inputs.parameters.podName}}"
                namespace: "{{inputs.parameters.namespace}}"
        - &runOpsPodTemplate
          name: run-ops-pod
          inputs:
            parameters: [{name: namespace}, {name: instanceId}, {name: runId}, {name: action}, {name: p1}, {name: p2}, {name: p3}, {name: p4}]
          resource:
            action: apply
            successCondition: status.phase == Succeeded
            failureCondition: status.phase == Failed
            manifest: |
              apiVersion: v1
              kind: Pod
              metadata:
                name: "{{inputs.parameters.instanceId}}-ops-{{inputs.parameters.runId}}"
                namespace: "{{inputs.parameters.namespace}}"
              spec:
                activeDeadlineSeconds: 300
                restartPolicy: Never
                serviceAccountName: "{{inputs.parameters.instanceId}}-ops"
                # Same system-node affinity and tolerations as the ops Job.
                volumes:
                  - name: ops
                    configMap:
                      name: "{{inputs.parameters.instanceId}}-ops"
                      defaultMode: 0555
                containers:
                  - name: ops
                    image: <KUBECTL_IMAGE>
                    terminationMessagePolicy: File
                    volumeMounts:
                      - {name: ops, mountPath: /ops}
                    env:
                      - {name: NAMESPACE, value: "{{inputs.parameters.namespace}}"}
                      - {name: CLUSTER, value: "{{inputs.parameters.instanceId}}"}
                      - name: ADMIN_PASSWORD
                        valueFrom:
                          secretKeyRef:
                            name: "{{inputs.parameters.instanceId}}-admin-password"
                            key: password
                            optional: true
                      - {name: P1, value: "{{inputs.parameters.p1}}"}
                      - {name: P2, value: "{{inputs.parameters.p2}}"}
                      - {name: P3, value: "{{inputs.parameters.p3}}"}
                      - {name: P4, value: "{{inputs.parameters.p4}}"}
                    command: [/bin/bash, /ops/ops.sh, "{{inputs.parameters.action}}"]

  - verb: deleteTopic
    # ...
    workflow:
      # ...
      templates:
        - *runOpsDag
        - *deleteOpsPodTemplate
        - *runOpsPodTemplate
```

The script's `createTopic` action validates the inputs, creates the topic as a CR, and waits for it:

```bash
create_topic() {
  name=$(arg P1); partitions=$(arg P2); rf=$(arg P3); hours=$(arg P4)
  [[ "$name" =~ ^[a-z0-9]([a-z0-9.-]{0,61}[a-z0-9])?$ ]] || err "invalid topic name"
  # ... default and range checks ...
  jq -n --arg n "$name" --arg ns "$NS" --arg c "$NAME" --argjson p "$partitions" --argjson r "$rf" --arg ret "$retention" '{
    apiVersion: "kafka.strimzi.io/v1", kind: "KafkaTopic",
    metadata: {name: $n, namespace: $ns, labels: {"strimzi.io/cluster": $c}},
    spec: {partitions: $p, replicas: $r, config: {"retention.ms": $ret, "remote.storage.enable": "true", "cleanup.policy": "delete"}}}' \
    | kubectl create -f - || err "cannot create topic $name"
  for _ in $(seq 1 60); do
    t=$(kubectl -n "$NS" get kafkatopics.kafka.strimzi.io "$name" -o json)
    [ "$(cond "$t" Ready)" = True ] && out "$(jq -cn --arg n "$name" '{topic: $n, ready: true}')"
    sleep 2
  done
  err "topic $name is not ready after 2 minutes"
}
```

The ops script runs Kafka command line tools inside a ready broker pod over the internal TLS listener. It writes the client properties and the cluster CA to temporary files in the pod and removes them when the tool exits.

#### Stop and start

Strimzi has no pause that releases compute. The stop action sets `strimzi.io/pause-reconciliation: "true"` on the Kafka CR, waits for the `ReconciliationPaused` condition, and deletes the `StrimziPodSet` and the entity operator Deployment. The volumes, Secrets and load balancers stay. The start action sets the annotation back to `"false"`, waits until the `ReconciliationPaused` condition clears, and then waits for reconciliation and in-sync partitions. A changed annotation does not create a new generation, so the start action cannot rely on `observedGeneration` alone.

```bash
stop() {
  set_paused true || fail "cannot pause the reconciliation of Kafka $NAME"
  kubectl -n "$NS" delete strimzipodsets.core.strimzi.io "$NAME-combined" --ignore-not-found --wait=false
  kubectl -n "$NS" delete deployment "$NAME-entity-operator" --ignore-not-found --wait=false
  while [ -n "$(kubectl -n "$NS" get pods -l "strimzi.io/cluster=$NAME" -o name)" ]; do sleep 5; done
}
start() {
  set_paused false || fail "cannot resume the reconciliation of Kafka $NAME"
  while [ "$(cond "$(kafka_json)" ReconciliationPaused)" = True ]; do sleep 5; done
  wait_reconciled
  wait_in_sync
}
```

#### Scaling, storage growth and rebalancing

The plan has no `addCapacity`, `removeCapacity` or Cruise Control rebalance workflow. Modify re-applies the Kafka and KafkaNodePool resources, and Strimzi rolls the nodes one at a time for a new version, image, configuration or node pool. The reconcile action waits until the observed generations of both the Kafka CR and the KafkaNodePool match their current generations, because a storage change alters only the KafkaNodePool. It also waits until every broker pod is ready, the admin user is ready, every volume has the requested size, and the under-replicated and unavailable partition counts are zero.

The storage CSI driver in the original cloud expands a volume only while it is detached. The reconcile action pauses reconciliation, removes one broker from the `StrimziPodSet` with a JSON patch, waits for the volume to grow, and resumes reconciliation so that Strimzi starts the broker again. In `ha` mode every partition is back in sync before the next broker stops. Clouds whose CSI driver supports online expansion, such as the AWS EBS CSI driver, do not need this step.

#### Metrics

The Kafka spec does not configure `metricsConfig`, a JMX Prometheus exporter or a PodMonitor. Its CiliumNetworkPolicy admits ingress from the observability namespace so that the platform's Prometheus can scrape the metrics port.

#### Delete

The delete workflow re-applies the ops identity and script, so that a delete also works after a create that failed early. It deletes the tier-topics CronJob, then deletes all `KafkaTopic` and `KafkaUser` resources while the entity operator can still process them, and removes their finalizers when it cannot (for example on a stopped instance). It then deletes the Kafka and KafkaNodePool CRs, waits for the pods to stop, deletes the PVCs, and empties the tiered storage bucket.

### ClickHouse with the Altinity operator

#### Cluster topology and Keeper

`deploymentMode` is create-only. In `single` mode one server runs without Keeper, and tables use plain MergeTree engines. In `ha` mode one shard has three replicas on separate VMs. The plan has no shards parameter and no replicas parameter. Every server also runs an embedded ClickHouse Keeper (`keeper_server` in its own configuration), and the three Keepers form one Raft ensemble. The plan uses no ZooKeeper and no ClickHouseKeeperInstallation. The operator does not manage embedded Keeper membership, so the replica count stays at 3.

The ops script renders the ClickHouseInstallation (CHI) with a heredoc and applies it with `kubectl apply --server-side`, because the manifest differs by mode in ways that are hard to express with workflow templating. The key parts for `ha` mode are these:

```yaml
apiVersion: clickhouse.altinity.com/v1
kind: ClickHouseInstallation
metadata:
  name: $NAME
  namespace: $NS
  annotations:
    deploymentMode: "$MODE"
    networkAccess: "$NETWORK_ACCESS"
    clickhouseVersion: "$VERSION"
    storageGiB: "$SIZE_GI"
    insertQuorum: "$INSERT_QUORUM"
    omnistrate.com/access-storage: "replicated"
spec:
  taskID: "$RUN_ID"          # the reconcile waits for this ID in status.taskIDsCompleted
  stop: "no"
  defaults:
    storageManagement:
      provisioner: Operator
      reclaimPolicy: Retain
    templates:
      podTemplate: server
      dataVolumeClaimTemplate: data
      serviceTemplate: chi
  configuration:
    zookeeper:
      nodes:
        - {host: $NAME-keeper-0.$NS.svc.cluster.local, port: 9181}
        - {host: $NAME-keeper-1.$NS.svc.cluster.local, port: 9181}
        - {host: $NAME-keeper-2.$NS.svc.cluster.local, port: 9181}
        - {host: 127.0.0.1, port: 9181}
    users:
      admin/password:
        valueFrom:
          secretKeyRef:
            name: $NAME-admin-password
            key: password
      admin/networks/ip: ["::/0"]
    settings:
      https_port: 8443
      tcp_port_secure: 9440
      openSSL/server/certificateFile: /etc/clickhouse-server/tls/tls.crt
      openSSL/server/privateKeyFile: /etc/clickhouse-server/tls/tls.key
      openSSL/server/disableProtocols: "sslv2,sslv3,tlsv1,tlsv1_1"
      merge_tree/fsync_after_insert: 1
      merge_tree/fsync_part_directory: 1
    files:
      config.d/omnistrate-keeper.xml: |
        <clickhouse>
          <keeper_server>
            <tcp_port>9181</tcp_port>
            <log_storage_path>/var/lib/clickhouse/coordination/log</log_storage_path>
            <snapshot_storage_path>/var/lib/clickhouse/coordination/snapshots</snapshot_storage_path>
            <coordination_settings><force_sync>true</force_sync></coordination_settings>
            <raft_configuration>
              <server><id>1</id><hostname>$NAME-keeper-0.$NS.svc.cluster.local</hostname><port>9234</port></server>
              <server><id>2</id><hostname>$NAME-keeper-1.$NS.svc.cluster.local</hostname><port>9234</port></server>
              <server><id>3</id><hostname>$NAME-keeper-2.$NS.svc.cluster.local</hostname><port>9234</port></server>
            </raft_configuration>
          </keeper_server>
        </clickhouse>
      config.d/omnistrate-replicated-access.xml: |
        <clickhouse>
          <user_directories replace="1">
            <users_xml><path>users.xml</path></users_xml>
            <replicated><zookeeper_path>/clickhouse/access/</zookeeper_path></replicated>
          </user_directories>
        </clickhouse>
      users.d/omnistrate-profiles.xml: |
        <clickhouse><profiles><default>
          <insert_quorum>$INSERT_QUORUM</insert_quorum>
          <insert_quorum_parallel>0</insert_quorum_parallel>
          <async_insert>0</async_insert>
          <default_table_engine>ReplicatedMergeTree</default_table_engine>
          <database_replicated_allow_only_replicated_engine>1</database_replicated_allow_only_replicated_engine>
          <constraints>
            <insert_quorum><min>$INSERT_QUORUM</min></insert_quorum>
            <insert_quorum_parallel><const/></insert_quorum_parallel>
          </constraints>
        </default></profiles></clickhouse>
    clusters:
      - name: c
        layout:
          shards:
            - replicas:
                - settings: {keeper_server/server_id: 1}
                - settings: {keeper_server/server_id: 2}
                - settings: {keeper_server/server_id: 3}
  templates:
    serviceTemplates:
      - name: chi
        generateName: "clickhouse-{chi}"
        spec:
          type: ClusterIP          # plaintext ports stay inside the cluster
          ports:
            - {name: http, port: 8123}
            - {name: tcp, port: 9000}
    volumeClaimTemplates:
      - name: data
        reclaimPolicy: Retain
        spec:
          accessModes: [ReadWriteOnce]
          resources:
            requests:
              storage: ${SIZE_GI}Gi
    podTemplates:
      - name: server
        spec:
          containers:
            - name: clickhouse
              image: "$IMAGE"
            - name: clickhouse-backup     # see Backup and restore
              image: "$BACKUP_IMAGE"
              args: [server]
```

In `single` mode the `zookeeper` block, the Keeper files and the replicated access storage file are empty, and the layout is `replicasCount: 1`.

The Keeper addresses are one ClusterIP Service per replica, applied by the ops script, with `publishNotReadyAddresses: true`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: $NAME-keeper-$i
  namespace: $NS
  labels:
    omnistrate.com/keeper-of: "$NAME"
spec:
  type: ClusterIP
  publishNotReadyAddresses: true
  selector:
    clickhouse.altinity.com/chi: "$NAME"
    clickhouse.altinity.com/replica: "$i"
  ports:
    - {name: keeper, port: 9181}
    - {name: raft, port: 9234}
```

A new `ha` instance starts in two phases. The operator creates the replicas one at a time, and a server with replicated access storage needs a Keeper session to start, so the first apply uses local access storage. Once all three replicas run and Keeper has a quorum, the second apply switches to replicated access storage and adds `127.0.0.1` to the ZooKeeper client list. The annotation `omnistrate.com/access-storage` records the phase, so later modifies skip the first apply.

In `ha` mode the default database is replaced with a `Replicated` database on every replica, and the admin user lacks `CREATE DATABASE` and `DROP DATABASE`. The `createDatabase` and `dropDatabase` custom workflows create and drop Replicated databases on all three replicas.

#### HTTP and native protocol endpoints

One Omnistrate endpoint carries both TLS ports. The plaintext ports 8123 and 9000 never reach the load balancer.

```yaml
endpointConfiguration:
  clickhouse:
    host: "$sys.network.externalClusterEndpoint"
    ports:
      - 8443
      - 9440
    primary: true
    networkingType: PRIVATE

network:
  ports:
    - 8443
    - 9440
```

The endpoint Service is a plan-owned LoadBalancer that selects only servers the operator marks ready, so a server that the operator takes out for a rolling update stops receiving connections first:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: "{{inputs.parameters.instanceId}}-clickhouse"
  namespace: "{{inputs.parameters.namespace}}"
  annotations:
    external-dns.alpha.kubernetes.io/hostname: "{{inputs.parameters.externalClusterEndpoint}}"
    external-dns.alpha.kubernetes.io/ttl: "60"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "{{inputs.parameters.lbScheme}}"   # cloud-specific
spec:
  type: LoadBalancer
  allocateLoadBalancerNodePorts: false
  loadBalancerSourceRanges: [0.0.0.0/32,{{inputs.parameters.sourceRanges}}]
  selector:
    clickhouse.altinity.com/app: chop
    clickhouse.altinity.com/chi: "{{inputs.parameters.instanceId}}"
    clickhouse.altinity.com/ready: "yes"
  ports:
    - {name: https, port: 8443, targetPort: 8443, protocol: TCP}
    - {name: native-tls, port: 9440, targetPort: 9440, protocol: TCP}
```

The read step publishes both endpoints as outputs:

```yaml
annotations:
  httpsEndpoint: "https://{{inputs.parameters.externalClusterEndpoint}}:8443"
  nativeEndpoint: "{{inputs.parameters.externalClusterEndpoint}}:9440"
```

#### Readiness in the reconcile action

The reconcile action waits in three steps. `wait_chi` waits until `status.taskIDsCompleted` contains this run's `taskID` and `status.status` is `Completed`, and fails on `Aborted`. `wait_healthy` waits until every replica's `clickhouse` container is ready and, in `ha` mode, until Keeper has exactly one leader and two followers (read from the `mntr` four-letter command on port 9181), every replica has a Keeper session, no replicated table is read-only, and every replication queue is empty. `setup_databases` then converts the default database.

#### Backup and restore

The plan uses clickhouse-backup as a sidecar of every server. It does not use `BACKUP TO S3`. The sidecar reads the bucket from a Secret written from the `backupBucket` outputs, and a restored instance also gets a `RESTORE_`-prefixed copy of the source bucket's read-only credentials:

```yaml
- name: clickhouse-backup
  image: "$BACKUP_IMAGE"
  args: [server]
  env:
    - {name: CLICKHOUSE_HOST, value: "127.0.0.1"}
    - {name: API_LISTEN, value: "127.0.0.1:7171"}
    - {name: REMOTE_STORAGE, value: s3}
    - {name: S3_PATH, value: backup}
    - {name: BACKUPS_TO_KEEP_LOCAL, value: "-1"}
    - {name: BACKUPS_TO_KEEP_REMOTE, value: "0"}    # Omnistrate's deleteBackup handles retention
    - {name: CLICKHOUSE_RESTART_COMMAND, value: "sql:SYSTEM RELOAD USERS"}
    - {name: S3_BUCKET, valueFrom: {secretKeyRef: {name: "$NAME-backup-s3", key: BUCKET}}}
    - {name: S3_REGION, valueFrom: {secretKeyRef: {name: "$NAME-backup-s3", key: REGION}}}
    - {name: S3_ACCESS_KEY, valueFrom: {secretKeyRef: {name: "$NAME-backup-s3", key: ACCESS_KEY_ID}}}
    - {name: S3_SECRET_KEY, valueFrom: {secretKeyRef: {name: "$NAME-backup-s3", key: ACCESS_SECRET_KEY}}}
  envFrom:
    - prefix: RESTORE_
      secretRef:
        name: "$NAME-restore-backup-s3"
        optional: true
  volumeMounts:
    - name: data
      mountPath: /var/lib/clickhouse
```

The resource enables Omnistrate's scheduled backups:

```yaml
capabilities:
  backupConfiguration:
    backupRetentionInDays: 7
    backupPeriodInHours: 1
    snapshotBeforeDeletion: false
```

The backup workflow runs the ops script's `backup` action, which runs `SYSTEM SYNC REPLICA` on every replicated table of one replica and then `clickhouse-backup create_remote --rbac <snapshot ID>` in that replica's sidecar. The backup Job carries the source bucket coordinates and its read-only key as annotations, and the backup outputs copy them into the snapshot metadata. The restore workflow reads them from `$sys.restore.metadata`, because the new instance has its own bucket and cannot read the source instance's Terraform outputs.

```yaml
backup:
  outputParameters:
    backupName: "$tasks.backupjob.resource.metadata.annotations.backupName"
    sourceBucketName: "$tasks.backupjob.resource.metadata.annotations.sourceBucketName"
    sourceS3Endpoint: "$tasks.backupjob.resource.metadata.annotations.sourceS3Endpoint"
    sourceBucketRegion: "$tasks.backupjob.resource.metadata.annotations.sourceBucketRegion"
    sourceAccessKeyId: "$tasks.backupjob.resource.metadata.annotations.sourceAccessKeyId"
    sourceSecretAccessKey: "$tasks.backupjob.resource.metadata.annotations.sourceSecretAccessKey"
  workflow:
    entrypoint: backup
    arguments:
      parameters:
        - name: snapshotId
          value: "{{ $sys.snapshot.id }}"
        - name: snapshotIdEncoded
          value: "{{ $func.base64encode($sys.snapshot.id) }}"
        - name: readerAccessKeyId
          value: "{{ $backupBucket.out.reader_access_key_id }}"
        - name: readerSecretAccessKey
          value: "{{ $backupBucket.out.reader_secret_access_key }}"
        # namespace, instanceId, runId and the bucket coordinates as in create
    templates:
      - name: backup
        dag:
          tasks:
            - name: backupjob
              template: run-backup-job
      - name: run-backup-job
        resource:
          action: apply
          successCondition: status.succeeded > 0
          failureCondition: status.failed > 0
          manifest: |
            apiVersion: batch/v1
            kind: Job
            metadata:
              name: "{{inputs.parameters.instanceId}}-b-{{inputs.parameters.runId}}"
              namespace: "{{inputs.parameters.namespace}}"
              annotations:
                backupName: "{{inputs.parameters.snapshotId}}"
                sourceBucketName: "{{inputs.parameters.backupBucketName}}"
                sourceS3Endpoint: "{{inputs.parameters.backupS3Endpoint}}"
                sourceBucketRegion: "{{inputs.parameters.backupBucketRegion}}"
                sourceAccessKeyId: "{{inputs.parameters.readerAccessKeyId}}"
                sourceSecretAccessKey: "{{inputs.parameters.readerSecretAccessKey}}"
            spec:
              # ops Job body with action "backup" and P1 = snapshotIdEncoded
```

The restore workflow runs instead of create. Its arguments use `$sys.targetInstanceId` for the new instance and the snapshot metadata for the source:

```yaml
restore:
  outputParameters: *clickhouseOutputs
  workflow:
    entrypoint: restore
    arguments:
      parameters:
        - name: instanceId
          value: "{{ $sys.targetInstanceId }}"
        - name: backupNameEncoded
          value: "{{ $func.base64encode($sys.restore.metadata.backupName) }}"
        - name: sourceBucketName
          value: "{{ $sys.restore.metadata.sourceBucketName }}"
        - name: sourceAccessKeyId
          value: "{{ $sys.restore.metadata.sourceAccessKeyId }}"
        - name: sourceSecretAccessKey
          value: "{{ $sys.restore.metadata.sourceSecretAccessKey }}"
        # externalClusterEndpoint is rebuilt from parts; see Gotchas.
        - name: externalClusterEndpoint
          value: "<RESOURCE_ID>.{{ $sys.targetInstanceId }}.{{ $sys.deploymentCell.ID }}.{{ $sys.deploymentCell.region }}.<ORG_DNS_LABEL>.example.com"
```

The restore DAG reuses the create tasks through YAML anchors on DAG tasks (`- *taskGuard`, `- *taskAdminSecret`) and adds these steps:

1. `applyinstancecertificate` applies the instance's wildcard cert-manager Certificate, because Omnistrate does not issue it for an instance created by a restore.
2. `applyrestoresecret` calls the backup Secret template with `instanceId: <id>-restore`, which writes `<id>-restore-backup-s3` with the source bucket's read-only key.
3. `restorecheck` runs `aws s3api head-object` on `backup/<name>/metadata.json` in the source bucket and fails fast when the source instance and its bucket are gone.
4. `guard`, the Secrets, the endpoint Service and `reconcile` run as in create.
5. `restorejob` runs `clickhouse-backup restore_remote --rbac <name>` on the first replica with the `RESTORE_*` variables. In `ha` mode it then creates each Replicated database on the other two replicas with the same engine arguments and waits until every replica reports the same tables and row counts.
6. `readchi` reads the outputs.

#### Custom workflows

The plan has `describeMembers`, `listTables`, `runQuery`, `createDatabase` and `dropDatabase`. `describeMembers` adds a `keeperRole`, `replicationQueue` and `replicationDelaySeconds` per member.

`runQuery` shows a different way to pass free-form input. The API parameter is already base64, validated by a regex, and is passed through without `$func.base64encode`. The query runs as a local `console` user whose profile sets `readonly 2`, caps rows at 1000 and caps run time at 300 seconds through settings constraints, and accepts connections only from `127.0.0.1`, so only `kubectl exec` reaches it.

```yaml
- verb: runQuery
  displayName: Run a read-only query
  description: Runs one read-only SQL query with a row limit and a time limit.
  readOnly: false
  apiParameters:
    - key: queryBase64
      displayName: Query (base64)
      description: The SQL query, base64-encoded (standard alphabet).
      type: String
      required: false
      defaultValue: ""
      regex: "^[A-Za-z0-9+/]*={0,2}$"
    - key: maxRows
      displayName: Maximum rows
      description: Row limit, 1 to 1000. Empty means 100.
      type: String
      required: false
      defaultValue: "100"
      regex: "^[0-9]{0,4}$"
    - key: timeoutSeconds
      displayName: Time limit (seconds)
      description: Time limit, 1 to 300 seconds. Empty means 30.
      type: String
      required: false
      defaultValue: "30"
      regex: "^[0-9]{0,3}$"
  outputParameters:
    result: "$tasks.runpod.resource.status.containerStatuses.0.state.terminated.message"
    phase: "$tasks.runpod.resource.status.phase"
  workflow:
    entrypoint: run
    arguments:
      parameters:
        - {name: namespace, value: "{{ $sys.namespace }}"}
        - {name: instanceId, value: "{{ $sys.instanceId }}"}
        - {name: runId, value: "{{ $func.uuidv4 }}"}
        - {name: action, value: runQuery}
        - {name: p1, value: "{{ $var.queryBase64 }}"}
        - {name: p2, value: "{{ $func.base64encode($var.maxRows) }}"}
        - {name: p3, value: "{{ $func.base64encode($var.timeoutSeconds) }}"}
    templates:
      - *runOpsDag
      - *deleteOpsPodTemplate
      - *runOpsPodTemplate
```

The console profile in the CHI:

```xml
<console>
  <readonly>2</readonly>
  <max_execution_time>30</max_execution_time>
  <max_result_rows>100</max_result_rows>
  <result_overflow_mode>break</result_overflow_mode>
  <constraints>
    <readonly><const/></readonly>
    <max_execution_time><max>300</max></max_execution_time>
    <max_result_rows><max>1000</max></max_result_rows>
    <result_overflow_mode><const/></result_overflow_mode>
  </constraints>
</console>
```

#### Stop and start

Stop patches `spec.stop: "yes"` and a new `spec.taskID` on the CHI, and the operator scales every server StatefulSet to zero, which also stops the embedded Keepers. Start patches `spec.stop: "no"`. In `ha` mode the start action also scales the three StatefulSets to 1 together, because the operator starts replicas one at a time and a replica with replicated access storage waits for the Keeper quorum. The guard rejects a modify of a stopped instance.

#### Metrics

The ClickHouse spec does not configure a ServiceMonitor or PodMonitor. Its network policy admits the Altinity operator namespace, whose metrics exporter queries each server on port 8123, and the observability namespace.

### MySQL with Percona XtraDB Cluster

#### Topology

`deploymentMode` has three values. `single` runs 1 PXC member and 1 HAProxy pod and needs the operator's `unsafeFlags.pxcSize` and `unsafeFlags.proxySize`. `ha-standby` runs 3 members and 2 HAProxy pods, and HAProxy sends every connection to one member. `ha-readable` runs 3 members and 2 HAProxy pods, and the reader endpoint spreads reads over the two standbys. `single` and `ha-standby` can change into each other with a modify. `ha-readable` is create-only, and a guard rejects a modify into or out of it.

The member count, the HAProxy count, the unsafe flag and the reader target port are derived in the workflow arguments:

```yaml
- name: memberCount
  value: '{{ $func.if($func.equals($var.deploymentMode, "single"), "1", "3") }}'
- name: haproxyCount
  value: '{{ $func.if($func.equals($var.deploymentMode, "single"), "1", "2") }}'
- name: unsafeSize
  value: '{{ $func.if($func.equals($var.deploymentMode, "single"), "true", "false") }}'
# HAProxy's replicas port (3307) in ha-readable, the writer port (3306) otherwise.
- name: readerTargetPort
  value: '{{ $func.if($func.equals($var.deploymentMode, "ha-readable"), "3307", "3306") }}'
```

#### Writer and reader endpoints

The plan uses HAProxy and disables ProxySQL. Two Omnistrate endpoints point at two plan-owned LoadBalancer Services in front of the HAProxy pods:

```yaml
endpointConfiguration:
  writer:
    host: "$sys.network.externalClusterEndpoint"
    ports:
      - 3306
    primary: true
    networkingType: PRIVATE
  reader:
    host: "reader-{{ $sys.network.externalClusterEndpoint }}"
    ports:
      - 3306
    primary: false
    networkingType: PRIVATE
```

The reader Service targets port 3307 in `ha-readable`, so reads reach only the standbys, and port 3306 in the other modes, so the reader endpoint reaches the writer:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: "{{inputs.parameters.instanceId}}-reader"
  namespace: "{{inputs.parameters.namespace}}"
  annotations:
    external-dns.alpha.kubernetes.io/hostname: "reader-{{inputs.parameters.externalClusterEndpoint}}"
    external-dns.alpha.kubernetes.io/ttl: "60"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "{{inputs.parameters.lbScheme}}"   # cloud-specific
spec:
  type: LoadBalancer
  allocateLoadBalancerNodePorts: false
  loadBalancerSourceRanges: [0.0.0.0/32,{{inputs.parameters.sourceRanges}}]
  selector:
    app.kubernetes.io/component: haproxy
    app.kubernetes.io/instance: "{{inputs.parameters.instanceId}}"
  ports:
    - name: mysql
      port: 3306
      targetPort: {{inputs.parameters.readerTargetPort}}
      protocol: TCP
```

The writer Service is identical except for its name, the hostname without the `reader-` prefix, and `targetPort: 3306`. The operator's own Services stay inside the cluster, because as a load balancer the primary Service would also publish ports 3309, 33060, 33062 and 8404 and allocate NodePorts:

```yaml
# PerconaXtraDBCluster, spec.haproxy
exposePrimary:
  type: ClusterIP
exposeReplicas:
  enabled: false
  onlyReaders: true      # keeps the writer out of HAProxy's replicas backend on 3307
```

#### Key PerconaXtraDBCluster excerpt

```yaml
apiVersion: pxc.percona.com/v1
kind: PerconaXtraDBCluster
metadata:
  name: "{{inputs.parameters.instanceId}}"
  namespace: "{{inputs.parameters.namespace}}"
  annotations:
    deploymentMode: "{{inputs.parameters.deploymentMode}}"
    networkAccess: "{{inputs.parameters.networkAccess}}"
  finalizers:
    - percona.com/delete-pxc-pods-in-order
    - percona.com/delete-pxc-pvc
    - percona.com/delete-ssl
spec:
  crVersion: <OPERATOR_CR_VERSION>
  secretsName: "{{inputs.parameters.instanceId}}-secrets"
  pause: false
  sslSecretName: "{{inputs.parameters.instanceId}}-public-tls"            # client TLS
  sslInternalSecretName: "{{inputs.parameters.instanceId}}-galera-tls"    # Galera mutual TLS
  tls:
    enabled: true
  unsafeFlags:
    pxcSize: {{inputs.parameters.unsafeSize}}
    proxySize: {{inputs.parameters.unsafeSize}}
  updateStrategy: SmartUpdate
  upgradeOptions:
    apply: disabled          # the image is pinned by a parameter
  storageScaling:
    enableVolumeScaling: true
  users:
    - name: "{{inputs.parameters.appUsername}}"
      hosts: ["%"]
      dbs: ["{{inputs.parameters.appDatabase}}"]
      grants: [ALL PRIVILEGES]
      withGrantOption: false
      passwordSecretRef:
        name: "{{inputs.parameters.instanceId}}-app-user"
        key: password
  pxc:
    size: {{inputs.parameters.memberCount}}
    image: "{{inputs.parameters.mysqlImage}}"
    autoRecovery: true
    configuration: |
      [mysqld]
      max_connections={{inputs.parameters.maxConnections}}
      require_secure_transport=ON
      ssl-ca=/etc/mysql/ssl/ca.crt
      ssl-cert=/etc/mysql/ssl/tls.crt
      ssl-key=/etc/mysql/ssl/tls.key
      pxc-encrypt-cluster-traffic=OFF
      wsrep_provider_options="pc.weight=10;socket.ssl=YES;socket.ssl_ca=/etc/mysql/ssl-internal/ca.crt;socket.ssl_cert=/etc/mysql/ssl-internal/tls.crt;socket.ssl_key=/etc/mysql/ssl-internal/tls.key"
      [sst]
      encrypt=4
      ssl-ca=/etc/mysql/ssl-internal/ca.crt
      ssl-cert=/etc/mysql/ssl-internal/tls.crt
      ssl-key=/etc/mysql/ssl-internal/tls.key
    podDisruptionBudget:
      maxUnavailable: 1
    volumeSpec:
      persistentVolumeClaim:
        resources:
          requests:
            storage: "{{inputs.parameters.storageGiB}}Gi"
    gracePeriod: 600
  haproxy:
    enabled: true
    size: {{inputs.parameters.haproxyCount}}
    image: <HAPROXY_IMAGE>
    healthCheck:
      interval: 3000
      fall: 2
      rise: 1
    # affinity.advanced.podAffinity places each HAProxy pod next to a PXC member.
    exposePrimary:
      type: ClusterIP
    exposeReplicas:
      enabled: false
      onlyReaders: true
  proxysql:
    enabled: false
  logcollector:
    enabled: false
  pmm:
    enabled: false
  backup:
    image: "{{inputs.parameters.backupImage}}"
    ttlSecondsAfterFinished: 3600
    pitr:
      enabled: false
    storages:
      s3-backup:
        type: s3
        verifyTLS: true
        s3:
          bucket: "{{inputs.parameters.backupBucketName}}"
          credentialsSecret: "{{inputs.parameters.instanceId}}-backup-s3"
          region: "{{inputs.parameters.backupBucketRegion}}"
          endpointUrl: "{{inputs.parameters.backupS3Endpoint}}"   # omit on AWS S3
          forcePathStyle: true                                     # needed for many S3-compatible stores
```

The `backupImage` argument picks the XtraBackup image that matches the MySQL image with `$func.if`.

#### Backup, point-in-time recovery and restore

Point-in-time recovery is disabled (`pitr.enabled: false`), and the CR declares no backup schedule. Omnistrate's `backupConfiguration` drives the schedule, and the backup workflow creates one `PerconaXtraDBClusterBackup` CR per snapshot. The CR carries the source bucket coordinates and its read-only key as annotations, as in the ClickHouse plan, and the backup gates on the CR status:

```yaml
backup:
  outputParameters:
    backupName: "$tasks.createbackup.resource.metadata.name"
    backupState: "$tasks.createbackup.resource.status.state"
    backupDestination: "$tasks.createbackup.resource.status.destination"
    sourceBucketName: "$tasks.createbackup.resource.metadata.annotations.sourceBucketName"
    sourceAccessKeyId: "$tasks.createbackup.resource.metadata.annotations.sourceAccessKeyId"
    sourceSecretAccessKey: "$tasks.createbackup.resource.metadata.annotations.sourceSecretAccessKey"
  workflow:
    entrypoint: backup
    arguments:
      parameters:
        - name: snapshotId
          value: "{{ $sys.snapshot.id }}"
        - name: snapshotTime
          value: "{{ $sys.snapshot.time }}"
        - name: readerAccessKeyId
          value: "{{ $backupBucket.out.reader_access_key_id }}"
        # namespace, instanceId and the other bucket outputs
    templates:
      - name: backup
        dag:
          tasks:
            - name: createbackup
              template: apply-backup
      - name: apply-backup
        resource:
          action: apply
          successCondition: status.state == Succeeded
          failureCondition: status.state == Failed
          manifest: |
            apiVersion: pxc.percona.com/v1
            kind: PerconaXtraDBClusterBackup
            metadata:
              name: "{{inputs.parameters.snapshotId}}"
              namespace: "{{inputs.parameters.namespace}}"
              annotations:
                omnistrate.io/snapshot-id: "{{inputs.parameters.snapshotId}}"
                omnistrate.io/snapshot-time: "{{inputs.parameters.snapshotTime}}"
                sourceBucketName: "{{inputs.parameters.backupBucketName}}"
                sourceAccessKeyId: "{{inputs.parameters.readerAccessKeyId}}"
                # sourceS3Endpoint, sourceBucketRegion, sourceSecretAccessKey
            spec:
              pxcCluster: "{{inputs.parameters.instanceId}}"
              storageName: s3-backup
```

The restore workflow creates the cluster in the snapshot's mode, waits until the empty cluster is ready, and applies a `PerconaXtraDBClusterRestore` CR that reads the backup from the source bucket. In the HA modes the operator restores member 0, and the other members join through SST.

```yaml
apiVersion: pxc.percona.com/v1
kind: PerconaXtraDBClusterRestore
metadata:
  name: "{{inputs.parameters.instanceId}}-restore"
  namespace: "{{inputs.parameters.namespace}}"
  annotations:
    omnistrate.io/restored-from-instance: "{{inputs.parameters.sourceInstanceId}}"
    omnistrate.io/restored-from-snapshot: "{{inputs.parameters.restoreSnapshotId}}"
spec:
  pxcCluster: "{{inputs.parameters.instanceId}}"
  backupSource:
    destination: "{{inputs.parameters.backupDestination}}"
    verifyTLS: true
    s3:
      bucket: "{{inputs.parameters.sourceBucketName}}"
      credentialsSecret: "{{inputs.parameters.instanceId}}-restore-backup-s3"
      region: "{{inputs.parameters.sourceBucketRegion}}"
      endpointUrl: "{{inputs.parameters.sourceS3Endpoint}}"
      forcePathStyle: true
```

The restore task uses `successCondition: status.state == Succeeded` and `failureCondition: status.state == Failed`. The restore arguments read `$sys.sourceInstanceId`, `$sys.restore.snapshotId`, `$sys.restore.snapshotTime` and `$sys.restore.metadata.backupDestination` together with the bucket fields from `$sys.restore.metadata`.

A restored data directory keeps the source instance's MySQL users. The operator resets root and the system users, but it re-applies the application user's password only when the password in its Secret changes. The restore workflow therefore writes a placeholder password first, derived with `$func.sha256($var.appPassword, "restore-placeholder")`, applies the real password after the restore, and runs a verification Pod that waits until root and the application user can log in through HAProxy.

#### Switchover custom workflow and failover system workflow

HAProxy normally sends writes to member 0 and fails over to members 2 and 1. The `switchover` custom workflow replaces the HAProxy configuration through `spec.haproxy.configuration` with one whose writer backend lists the target member first, and records the target in the annotation `omnistrate.io/writer-member`. The operator then rolls the HAProxy pods. The create and modify workflows never set `spec.haproxy.configuration`, so a later modify keeps the chosen writer.

The plan's `failover` system workflow runs the same Pod with `action: switchover` and an empty target, which picks the most up-to-date synced standby. HAProxy already fails over on its own when the writer's health checks fail, and the failover workflow makes the move permanent so that the old writer does not take the writes back when it returns.

```yaml
customWorkflows:
  - verb: switchover
    displayName: Switch over the writer
    description: Moves the writes to another member. An empty target picks the most up-to-date synced standby.
    readOnly: false
    apiParameters:
      - key: targetMember
        displayName: Target member
        description: Member that becomes the writer, for example pxc-1. Leave it empty to pick the most up-to-date standby.
        type: String
        required: false
    outputParameters:
      result: "$tasks.runmembers.resource.status.containerStatuses.0.state.terminated.message"
    workflow:
      entrypoint: run
      arguments:
        parameters:
          - {name: namespace, value: "{{ $sys.namespace }}"}
          - {name: instanceId, value: "{{ $sys.instanceId }}"}
          - {name: deploymentMode, value: "{{ $var.deploymentMode }}"}
          - {name: action, value: "switchover"}
          - {name: runId, value: "{{ $func.uuidv4() }}"}
          - {name: targetMember, value: "{{ $var.targetMember }}"}
      templates:
        - name: run
          inputs:
            parameters: [{name: namespace}, {name: instanceId}, {name: deploymentMode}, {name: action}, {name: targetMember}, {name: runId}]
          dag:
            tasks:
              - {name: applyserviceaccount, template: apply-members-service-account, arguments: {parameters: [{name: namespace, value: "{{inputs.parameters.namespace}}"}, {name: instanceId, value: "{{inputs.parameters.instanceId}}"}]}}
              - {name: applyrole, template: apply-members-role, arguments: {parameters: [{name: namespace, value: "{{inputs.parameters.namespace}}"}, {name: instanceId, value: "{{inputs.parameters.instanceId}}"}]}}
              - name: applyrolebinding
                template: apply-members-role-binding
                dependencies: [applyserviceaccount, applyrole]
                arguments: {parameters: [{name: namespace, value: "{{inputs.parameters.namespace}}"}, {name: instanceId, value: "{{inputs.parameters.instanceId}}"}]}
              - name: deleteoldpod
                template: delete-pod
                arguments: {parameters: [{name: namespace, value: "{{inputs.parameters.namespace}}"}, {name: name, value: "{{inputs.parameters.instanceId}}-members-{{inputs.parameters.action}}-{{inputs.parameters.runId}}"}]}
              - name: runmembers
                template: run-members-pod
                dependencies: [applyrolebinding, deleteoldpod]
                arguments:
                  parameters:
                    - {name: podName, value: "{{inputs.parameters.instanceId}}-members-{{inputs.parameters.action}}-{{inputs.parameters.runId}}"}
                    - {name: namespace, value: "{{inputs.parameters.namespace}}"}
                    - {name: instanceId, value: "{{inputs.parameters.instanceId}}"}
                    - {name: deploymentMode, value: "{{inputs.parameters.deploymentMode}}"}
                    - {name: action, value: "{{inputs.parameters.action}}"}
                    - {name: targetMember, value: "{{inputs.parameters.targetMember}}"}
              - name: deletepod
                template: delete-pod
                dependencies: [runmembers]
                arguments: {parameters: [{name: namespace, value: "{{inputs.parameters.namespace}}"}, {name: name, value: "{{inputs.parameters.instanceId}}-members-{{inputs.parameters.action}}-{{inputs.parameters.runId}}"}]}
        # The Role allows get and patch on this instance's perconaxtradbclusters,
        # get and list on pods, create on pods/exec, and get on statefulsets.
        - &applyMembersServiceAccountTemplate { name: apply-members-service-account }   # ServiceAccount <id>-members
        - &applyMembersRoleTemplate { name: apply-members-role }                         # Role <id>-members
        - &applyMembersRoleBindingTemplate { name: apply-members-role-binding }          # RoleBinding <id>-members
        - &deletePodTemplate { name: delete-pod }                                        # delete with --ignore-not-found=true
        - &runMembersPodTemplate
          name: run-members-pod
          inputs:
            parameters: [{name: podName}, {name: namespace}, {name: instanceId}, {name: deploymentMode}, {name: action}, {name: targetMember}]
          resource:
            action: apply
            successCondition: status.phase == Succeeded
            failureCondition: status.phase == Failed
            manifest: |
              apiVersion: v1
              kind: Pod
              metadata:
                name: "{{inputs.parameters.podName}}"
                namespace: "{{inputs.parameters.namespace}}"
              spec:
                serviceAccountName: "{{inputs.parameters.instanceId}}-members"
                restartPolicy: Never
                activeDeadlineSeconds: 1200
                # System-node affinity, so the pod works while a member's node is down.
                containers:
                  - name: members
                    image: <KUBECTL_IMAGE>
                    terminationMessagePolicy: File
                    env:
                      - {name: NS, value: "{{inputs.parameters.namespace}}"}
                      - {name: NAME, value: "{{inputs.parameters.instanceId}}"}
                      - {name: MODE, value: "{{inputs.parameters.deploymentMode}}"}
                      - {name: ACTION, value: "{{inputs.parameters.action}}"}
                      - {name: TARGET, value: "{{inputs.parameters.targetMember}}"}
                    command: [/bin/bash, -c, "<members script; see below>"]

systemWorkflows:
  failover:
    outputParameters:
      result: "$tasks.runmembers.resource.status.containerStatuses.0.state.terminated.message"
    workflow:
      # The same DAG and templates as switchover, with action "switchover"
      # and targetMember "".
```

The core of the members script:

```bash
result() { printf '%s' "$1" > /dev/termination-log; echo "$1"; exit 0; }
fail()   { result "$(jq -cn --arg e "$1" '{error: $e}')"; }
q() { kubectl -n "$NS" exec "$1" -c pxc -- bash -c 'MYSQL_PWD="$(cat /etc/mysql/mysql-users-secret/root)" mysql -uroot -NB -e "$1"' _ "$2"; }
status_of() { q "$1" "SELECT VARIABLE_VALUE FROM performance_schema.global_status WHERE VARIABLE_NAME = '$2'"; }

# The current writer is the member that HAProxy's writer port reaches.
writer=$(kubectl -n "$NS" exec "$first_ready" -c pxc -- bash -c \
  'MYSQL_PWD="$(cat /etc/mysql/mysql-users-secret/root)" mysql -uroot -h "$1" -P 3306 -NB -e "SELECT @@hostname"' _ "$NAME-haproxy")

[ "$MODE" = single ] && fail "switchover needs an HA deployment mode"
synced() { [ "$(ready_of "$1")" = true ] && [ "$(status_of "$1" wsrep_local_state)" = 4 ]; }
if [ -z "$TARGET" ]; then
  # The most up-to-date synced standby: the highest wsrep_last_committed.
  for n in $names; do
    [ "$n" = "$writer" ] && continue; synced "$n" || continue
    c=$(status_of "$n" wsrep_last_committed); [ "${c:-0}" -gt "$best" ] && { best=$c; target=$n; }
  done
fi

# Writer backend: the target first, the others as "backup" servers.
# Readers backend (port 3307): the others, with the target as "backup".
# The rest of the file repeats the operator's default HAProxy configuration,
# including "frontend stats" with "http-request use-service prometheus-exporter if { path /metrics }".
patch=$(jq -cn --arg c "$cfg" --arg w "$target" \
  '{metadata: {annotations: {"omnistrate.io/writer-member": $w}}, spec: {haproxy: {configuration: $c}}}')
kubectl -n "$NS" patch pxc "$NAME" --type merge -p "$patch" || fail "patching the cluster failed"

# Done when every HAProxy pod sends its writer port to the target (15-minute deadline).
result "$(jq -cn --arg p "$writer" --arg n "$target" '{previousPrimary: $p, newPrimary: $n}')"
```

`describeMembers` runs the same Pod with `action: describe` and reports each member's role (`writer`, `reader` in `ha-readable`, or `standby`) and its status from `wsrep_local_state`.

#### Stop and start

Stop patches `spec.pause: true` with `successCondition: status.state == paused`. Start patches `spec.pause: false` with `successCondition: status.state == ready`. The PVCs, Secrets and load balancers stay while the cluster is stopped.

#### Reconcile and storage growth

The reconcile Job uses `successCondition: status.succeeded == 1` and `failureCondition: status.failed > 2`. It finishes when `status.observedGeneration` equals `metadata.generation`, `status.state` is `ready`, and `status.pxc.ready` and `status.haproxy.ready` equal the mode's counts. In the original cloud the CSI driver expands only detached volumes, so the Job scales the PXC StatefulSet to 0, waits for the volumes to expand, and scales it back, which takes all members offline. A change from `ha-standby` to `single` leaves the volumes of members 1 and 2, and the Job deletes them once their pods are gone.

#### Metrics

PMM is disabled. The HAProxy configuration keeps the operator's stats frontend on port 8404, which serves Prometheus metrics at `/metrics`, and the network policy admits the observability namespace. The spec defines no ServiceMonitor or PodMonitor.

## Gotchas

These gotchas come from comments in running Plans. Each one cost at least one failed deployment or workflow to find.

### PostgreSQL and shared patterns

- Omnistrate splits `$func` arguments at commas, so a comma-separated value such as a CIDR list cannot pass through `$func.if` and must be passed as a raw `$var` value.
- A `readOnly: true` custom workflow may only use the `get` action, so a workflow that creates a pod must set `readOnly: false`.
- An empty `loadBalancerSourceRanges` list allows every source, so the plan prepends `0.0.0.0/32` and rejects public access without at least one range.
- A trailing comma in the YAML flow sequence `[0.0.0.0/32,]` is valid, so an empty range list renders safely.
- A NodePort on a node with a public address bypasses `loadBalancerSourceRanges`, so the Services set `allocateLoadBalancerNodePorts: false`.
- Cilium does not apply `loadBalancerSourceRanges` to traffic from inside the cluster, so tenant isolation needs a network policy.
- A LoadBalancer Service cannot change between internal and external in place, so the network mode is `modifiable: false` and also checked by a guard task.
- Pod and Job names that include a `{{ $func.uuidv4 }}` run ID prevent a later run from reusing a finished or failed pod of an earlier run.
- A failed workflow records no outputs, so action pods report errors as `{"error": "..."}` and exit 0.
- Kubernetes caps a termination message at 4096 bytes, so action queries limit their result size.
- The platform fails a custom workflow run whose input has no value, so callers must send empty strings explicitly.
- A server-side apply of an existing CNPG Cluster left `spec.managed.services` and a newly added `affinity.tolerations` list unchanged, so the plan sets them again with merge patches.
- Recreating the CNPG Database CR on every create and modify makes generation 1 the current spec, which lets the success condition check `status.observedGeneration == 1`.
- The Database CR has no failure condition, because CNPG reports `applied: false` while the primary restarts and then retries.
- CNPG rejects synchronous replication on a single instance, so the mode guard removes it before a scale-down to one member.
- Synchronous replication is set only after every member is ready, so a new standby does not block writes with `dataDurability: required`.
- A base backup taken on a standby shortly after a switchover can reference an unarchived checkpoint and fail to restore, so the Backup CR sets `target: primary`.
- The delete workflow removes the Cluster before it empties the bucket, so that nothing writes WAL during the cleanup, and Terraform can then delete the empty bucket.
- deleteBackup can run after the source namespace is gone, so its cleanup pod runs in `default` and exits 0 when anything it needs no longer exists.
- A failed deleteBackup leaves the snapshot FAILED and blocks the deletion of the instance.
- During a restore, `$sys.network.externalClusterEndpoint` does not resolve and the workflow fails with "unresolved workflow input parameters", so the restore builds the host name from `$sys.targetInstanceId` and `$sys.deploymentCell.*`.
- During a restore, `$sys.deployment.resourceID` resolves to another resource of the plan, so the restore uses a constant resource ID.
- The platform does not issue the wildcard certificate for an instance created by a restore, so the restore applies the cert-manager Certificate itself.
- The outputs of a restored instance are stored as their literal `$tasks...` paths until the next modify.
- Restore reads the source bucket with the read-only key stored in the snapshot metadata, so a restore needs the source instance and its bucket to still exist.
- A finished Job deleted by a workflow task leaves its pod behind, so cleanup Jobs set `ttlSecondsAfterFinished` and let the TTL controller remove both.
- The CR resource needs a `compute` block for per-instance platform pods even when the database pods use Karpenter nodes, because instance creation fails while rendering cluster parameters without it.
- Changing a Terraform variable that names the bucket, such as a name suffix, replaces the bucket of every existing instance on upgrade.
- Barman Cloud can need a bucket-level permission for HeadBucket in addition to object permissions, and some clouds limit the number of bucket policies per region, so grant bucket access per identity where possible.

### Kafka, ClickHouse and MySQL

- `$sys.network.externalClusterEndpoint` does not resolve in a restore workflow, so the restore builds the same host name from `<resource ID>.{{ $sys.targetInstanceId }}.{{ $sys.deploymentCell.ID }}.{{ $sys.deploymentCell.region }}` and a fixed DNS suffix.
- `$sys.deployment.resourceID` resolves to the bucket resource during a restore, so the metering label carries the database resource's ID as a fixed value.
- Omnistrate stores the outputs of a restored instance as their literal paths (for example `$tasks.readchi...`) until the next modify, so clients read the mode and network access from the input parameters.
- Every output also reads as its literal path while a workflow runs and after one fails.
- Omnistrate resolves output parameters only from fields that the task's own manifest sets, so the read step re-applies the annotations it outputs.
- A failed workflow records no outputs, so console workflows return errors as `{"error": "..."}` with exit code 0.
- Omnistrate splits `$func` arguments at commas, so a comma-separated parameter such as `allowedSourceRanges` cannot pass through `$func.if`.
- Omnistrate does not resolve a `$func` call nested inside another parameter's expression, so each derived value repeats the full mode logic on `$var`.
- An omitted input renders as an empty string, so every derived value needs a default for the empty case.
- A parameter with `options` must have a default, so a parameter that must be able to stay empty uses a `regex` such as `^(single|ha-standby|ha-readable)?$`.
- The ClickHouse spec states that Omnistrate does not enforce `modifiable: false`, so a guard step rejects a change of a create-only parameter.
- A `readOnly` custom workflow may only use the `get` action, so a workflow that creates a Pod sets `readOnly: false`.
- A termination message holds at most 4096 bytes, so list results are truncated with a `truncated` flag.
- Omnistrate renders `$var` from the snapshot's parameters and ignores parameter overrides on a restore, so a restore cannot choose another deployment mode.
- A snapshot restores only onto its own plan version, and a restore with `productTierVersionOverride` returns an internal error.
- Deleting an instance deletes its bucket and keys, so its snapshots can no longer be restored, and the restore checks the source bucket first.
- Omnistrate passes no snapshot metadata to `deleteBackup`, so the cleanup Pod reads the bucket and key from the instance's live backup Secret.
- Omnistrate does not issue the instance's wildcard certificate for an instance created by a restore, so the restore applies the cert-manager Certificate itself.
- Kubernetes treats an empty `loadBalancerSourceRanges` list as "allow every source", so every list starts with `0.0.0.0/32`.
- A NodePort on a node with a public address bypasses `loadBalancerSourceRanges`, so every client Service sets `allocateLoadBalancerNodePorts: false`.
- The CNI in the original cluster skips `loadBalancerSourceRanges` for in-cluster traffic, so each plan applies a namespace-wide CiliumNetworkPolicy with an explicit `ingressDeny` for other namespaces.
- Strimzi lists listener statuses by name, so the internal `tls` listener's certificate is `status.listeners.1`.
- A changed `strimzi.io/pause-reconciliation` annotation is not a new generation, so the Kafka start waits for the `ReconciliationPaused` condition to clear.
- Kafka has no broker default for `remote.storage.enable`, so a CronJob enables tiered storage on new topics.
- Deleting a Kafka topic also deletes its remote segments in the tiered storage bucket.
- `KafkaTopic` and `KafkaUser` finalizers block deletion when the entity operator is stopped, so the predelete step removes them.
- The Kafka JAAS configuration cannot contain quotes, backslashes, dollar signs or spaces, so the password regex excludes them.
- The Altinity operator does not manage embedded Keeper membership, so the ClickHouse replica count is fixed.
- The ClickHouse operator creates replicas one at a time, so a new `ha` instance starts with local access storage and switches to replicated access storage in a second apply.
- A ClickHouse server whose ZooKeeper list contains a local address waits for the Keeper quorum before it starts, so the Keeper addresses are ClusterIP Services with `publishNotReadyAddresses: true`.
- ClickHouse refuses asynchronous inserts together with sequential quorum inserts, so `async_insert` is off in `ha` mode.
- A plain `CREATE DATABASE` in a replicated ClickHouse cluster creates an Atomic database on one replica, so the admin user lacks that privilege and console workflows create Replicated databases.
- The ClickHouse operator applies `volumeClaimTemplates` metadata only when it creates a volume, so the reconcile labels existing volumes.
- The PXC operator needs `ca.crt` next to `tls.crt` and `tls.key`, and cert-manager's Secret has no `ca.crt`, so a sync Job writes a copy with the CA added.
- Galera traffic uses mutual TLS and needs a certificate that allows client authentication, so it uses a per-instance CA (`sslInternalSecretName`) because a public server certificate makes garbd fail with "unsuitable certificate purpose".
- With `pxc-encrypt-cluster-traffic=ON` PXC takes the Galera and SST files from the `[mysqld]` ssl lines, so it is OFF and the encryption is configured explicitly in `wsrep_provider_options` and `[sst]`.
- `affinity.advanced` replaces the PXC operator's default anti-affinity, so the one-member-per-node rule is restated.
- While its `percona.com/pvc-resize-in-progress` annotation is set, the PXC operator leaves the StatefulSets alone and ignores `spec.pause`.
- HAProxy rejects a configuration file without a final newline, which shell command substitution strips.
- A Galera cluster of 2 loses its majority when either member fails, so the HA modes use 3 members.
- The PXC operator re-applies an application user's password only when the password in its Secret changes, so a restore uses a placeholder password first.
- The original cloud's CSI driver expands a volume only while it is detached, so the reconcile steps stop one broker, one replica or all PXC members during a storage growth.
- Terraform can only delete an empty bucket, so the delete workflow empties it, including aborted multipart uploads.
- A `deleteBackup` Pod applied in a deleted namespace never starts, so it runs in `default` with a snapshot-scoped ClusterRole.

