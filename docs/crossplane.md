# Crossplane on idp-sandbox

Crossplane lets the platform make AWS and Azure resources from Kubernetes objects. A team commits a short request
(for example an `AWSBucket` with a `team` and a `ttl`), and Crossplane builds the real bucket, with every platform
default, in AWS. It then keeps the bucket matching the request: if someone changes the bucket in the console,
Crossplane changes it back.

It is the engine behind the platform's golden paths. Argo CD puts the objects on the cluster from git; Crossplane
turns them into cloud resources. How Argo CD installs it is in
[the Argo CD applications on idp-sandbox](argocd-applications.md).

The rules behind it are ADRs in the `idp-rosa` repository: ADR-0019 (keep resources across rebuilds), ADR-0022
(install and AWS sign-in), ADR-0025 (Azure sign-in), ADR-0026 and ADR-0027 (VMs), ADR-0028 (adopting VMs after a
rebuild) and ADR-0029 (every resource through a team request API).

## How a request becomes a cloud resource

```text
git: clusters/idp-sandbox/requests/my-bucket.yaml          kind: AWSBucket   (team: platform, ttl: 2027-01-15)
 │  Argo CD (requests application) applies it to idp-requests
 ▼
AWSBucket "my-bucket"                    the request: a composite resource (XR), shape set by the XRD
 │  Crossplane runs the AWSBucket Composition's pipeline of functions:
 │    1. function-environment-configs   reads platform settings (name prefix, tags) from EnvironmentConfig idp-platform
 │    2. function-go-templating         renders the managed resources from a template
 │    3. function-auto-ready            marks the request Ready once every resource is Ready
 ▼
Bucket, BucketPublicAccessBlock, BucketVersioning, ...      managed resources (MRs), one per cloud object
 │  provider-aws-s3 signs in with the cluster's AWS role (ClusterProviderConfig default) and calls the AWS API
 ▼
S3 bucket mlz-idp-sandbox-platform-my-bucket in eu-west-2, tagged with team, env, ttl, request
```

Crossplane then reconciles: it regularly (by default about once a minute) checks every managed resource against the cloud, and fixes
any difference. Deleting the request deletes its managed resources, and they delete the cloud objects.

## The building blocks

| Term | What it is | On idp-sandbox |
|---|---|---|
| **Crossplane core** | The controller that runs compositions and installs packages. Two pods in `crossplane-system`: `crossplane` and `crossplane-rbac-manager` | Helm chart 2.5.0, from the `crossplane` Argo CD application |
| **Provider** | A package that teaches Crossplane one cloud service: it adds that service's resource kinds and runs a pod that calls the cloud's API | 9 providers (below) |
| **Managed resource (MR)** | A Kubernetes object that stands for exactly one cloud object, such as `Bucket` or `Instance`. Its `spec.forProvider` is what the cloud object should look like | None now: the requests were removed (PRs #38 and #39) |
| **ProviderConfig** | How a provider signs in to the cloud. `ClusterProviderConfig` is the cluster-wide kind | AWS `default`; Azure `default` and `vm` |
| **CompositeResourceDefinition (XRD)** | Defines a new API: its kind, group and the fields a team fills in. Crossplane makes a CRD from it | 4: `AWSBucket`, `AWSVirtualMachine`, `AzureResourceGroup`, `AzureVirtualMachine` |
| **Composite resource (XR)** | One request: an object of an XRD's kind. In Crossplane v2 it lives in a namespace, so there are no separate "claims" | None now |
| **Composition** | The recipe for an XRD: a pipeline of functions that turns one request into managed resources | 4, one per XRD |
| **Function** | A package that runs one step of a composition pipeline | 4 functions (below) |
| **EnvironmentConfig** | Cluster-wide settings a composition can read, so account-specific values stay out of git | `idp-platform`, `idp-aws-vm`, `idp-azure-vm`, written by `make gitops-up` |
| **ManagedResourceActivationPolicy** | Says which managed-resource kinds to switch on. Inactive kinds get no CRD and no controller | `idp-platform`: 21 kinds active, about 570 inactive |
| **DeploymentRuntimeConfig** | How a package's pod runs: its service account, and so its cloud identity | 14: one per package from the bootstrap, plus Crossplane's own `default` |

## Are these CRDs?

Mostly, yes. A CRD (CustomResourceDefinition) adds a new kind of object to Kubernetes. Crossplane uses them in three
layers:

| Layer | Who makes the CRD | Examples | Count on idp-sandbox |
|---|---|---|---|
| Crossplane's own kinds | The Helm chart | `Provider`, `Function`, `Composition`, `CompositeResourceDefinition`, `EnvironmentConfig` (groups `pkg.crossplane.io`, `apiextensions.crossplane.io`, `ops.crossplane.io`, `protection.crossplane.io`) | 21 |
| Managed resource kinds | Each provider, for the kinds the activation policy switches on | `buckets.s3.aws.m.upbound.io`, `instances.ec2.aws.m.upbound.io`, `linuxvirtualmachines.compute.azure.m.upbound.io`, plus each provider family's `ProviderConfig` kinds | 31 |
| The platform's own APIs | Crossplane, one per XRD | `awsbuckets.storage.idp.internal`, `awsvirtualmachines.compute.idp.internal`, `azureresourcegroups.resources.idp.internal`, `azurevirtualmachines.compute.idp.internal` | 4 |

So "the resources we use" are really two things: the **kinds** (CRDs, always there while Crossplane runs) and the
**objects** of those kinds (requests and managed resources, which only exist while something is requested). Today
the kinds are all installed, and there are no objects: `oc get managed -A` returns nothing.

The `.m.` in a group such as `s3.aws.m.upbound.io` marks Crossplane v2's namespaced managed resources. The older
cluster-wide groups (`aws.upbound.io`, `azure.upbound.io`) still exist only for the providers' own configuration kinds.

## What is installed

### Providers

| Provider | Adds (switched on) | Used by |
|---|---|---|
| `provider-family-aws` | AWS `ClusterProviderConfig`; the shared AWS sign-in | every AWS provider |
| `provider-aws-s3` | `Bucket`, `BucketPublicAccessBlock`, `BucketOwnershipControls`, `BucketServerSideEncryptionConfiguration`, `BucketVersioning`, `BucketLifecycleConfiguration`, `BucketPolicy` | `AWSBucket` |
| `provider-aws-ec2` | `Instance`, `SecurityGroup`, `SecurityGroupEgressRule` | `AWSVirtualMachine` |
| `provider-aws-secretsmanager` | `Secret` (the VM's admin password secret) | `AWSVirtualMachine` |
| `provider-family-azure` | Azure `ClusterProviderConfig`, and `ResourceGroup` | every Azure provider; `AzureResourceGroup` |
| `provider-azure-network` | `VirtualNetwork`, `Subnet`, `SecurityGroup`, `SubnetNetworkSecurityGroupAssociation`, `NetworkInterface` | `AzureVirtualMachine` |
| `provider-azure-compute` | `LinuxVirtualMachine` | `AzureVirtualMachine` |
| `provider-azure-keyvault` | `Vault`, `AccessPolicy` (the VM's admin password vault) | `AzureVirtualMachine` |
| `provider-azure-devtestlab` | `GlobalVMShutdownSchedule` (switches the VM off daily) | `AzureVirtualMachine` |

All come from crossplane-contrib (`xpkg.crossplane.io`) and are pinned by digest, so a rebuild months later pulls
exactly the same code.

### Functions

| Function | What it does |
|---|---|
| `function-environment-configs` | First step of every composition: loads the platform's settings from an `EnvironmentConfig` |
| `function-go-templating` | Renders the managed resources from a Go template in the composition |
| `function-auto-ready` | Marks a request Ready once everything it made is Ready |
| `function-patch-and-transform` | Copies fields between objects. Installed first (ADR-0022), not used by today's compositions, which use templating |

### The four golden-path APIs

| API (kind) | Group | One request builds |
|---|---|---|
| `AWSBucket` | `storage.idp.internal` | An S3 bucket and six settings objects: public access blocked, owner-enforced, encrypted, versioned, a lifecycle rule and a bucket policy |
| `AzureResourceGroup` | `resources.idp.internal` | An empty resource group in `uksouth` |
| `AWSVirtualMachine` | `compute.idp.internal` | An EC2 instance with no public IP, a security group with outbound HTTPS only, and an empty Secrets Manager secret the VM writes its admin password to on first boot |
| `AzureVirtualMachine` | `compute.idp.internal` | A Linux VM with its virtual network, subnet, network security group, network interface, a Key Vault for its admin password, and a daily shutdown schedule |

All four are namespaced, and every request sets `team` and `ttl`. The composition, not the requester, adds the
platform's tags (`idp:managed-by`, `idp:env`, `idp:cluster`, `idp:team`, `idp:request`, and the cost tags), names
the resources from the platform's prefix, and sets the security defaults (ADR-0029).

## How it signs in to the clouds

No keys or passwords are stored anywhere. Each provider pod gets a short-lived token from the cluster for its own
service account, and swaps it for cloud credentials:

- **AWS (IRSA, web identity).** The cluster's OIDC provider is trusted by IAM roles made in Terraform (stacks 30 and
  36). Each AWS provider assumes its own role, and each role has a permission boundary that limits it to the
  platform's resources.
- **Azure (workload identity federation).** A user-assigned managed identity trusts the same OIDC issuer for the
  provider's service account (stacks 35 and 37). Its role and Azure Policy limit it to groups named with the
  platform's prefix in `uksouth`.

The OIDC configuration and the roles are kept across cluster rebuilds, so a new cluster signs in as the old one did.

## Where each piece comes from

| Piece | Applied by | Where |
|---|---|---|
| Crossplane core | Argo CD, `crossplane` application | Helm chart, values in `clusters/idp-sandbox/apps/crossplane.yaml` |
| Providers, functions, activation policy | Argo CD, `crossplane-packages` | `clusters/idp-sandbox/crossplane-packages/` |
| AWS sign-in | Argo CD, `crossplane-config` | `clusters/idp-sandbox/crossplane-config/` |
| XRDs and Compositions | Argo CD, `crossplane-apis` | `apis/` |
| Requests | Argo CD, `requests` | `clusters/idp-sandbox/requests/` |
| How each package runs (its identity) | The bootstrap, `make gitops-up` | `bootstrap/idp-sandbox/crossplane/` |
| Azure sign-in | The bootstrap (it fills in IDs) | `bootstrap/idp-sandbox/crossplane-azure/` |
| EnvironmentConfigs | `make gitops-up` (it looks up account IDs) | not in git |
| IAM roles, managed identities, OIDC | Terraform | `idp-rosa` stacks 30, 35, 36, 37 |

## Deleting and rebuilding

- **Delete a resource: delete its request from git.** Argo CD prunes the request, Crossplane deletes its managed
  resources, and the providers delete the cloud objects. A bucket is deleted only if it is empty.
- **Destroying the cluster does not delete cloud resources** (ADR-0019). Crossplane goes with the cluster and the
  cloud objects stay. On the next build Argo CD applies the same requests, and Crossplane **adopts** the existing
  objects instead of making new ones: by their fixed names for buckets and resource groups, and by a tag lookup
  at `make gitops-up` for VMs (ADR-0028). That's why all requests were removed before this Christmas teardown:
  otherwise the resources would have kept running, and billing, with no cluster to manage them.
- **Removing a package never removes its CRDs.** Packages carry `Prune=false,Delete=false` for Argo CD, because
  deleting a CRD deletes every object of that kind, and so every cloud resource of that kind.

## Useful commands

```bash
oc get managed -A                          # every managed resource, all namespaces
oc get awsbucket,awsvirtualmachine,azureresourcegroup,azurevirtualmachine -A   # every request
oc get providers.pkg.crossplane.io         # providers, installed and healthy
oc get functions.pkg.crossplane.io
oc get xrd                                 # the platform's APIs
oc get managedresourcedefinitions | grep Active
oc describe awsbucket <name> -n idp-requests   # why a request isn't Ready: events and conditions
```

## Questions you might be asked

**What is Crossplane, in one sentence?** A Kubernetes controller that creates and manages cloud resources from
Kubernetes objects, so infrastructure is requested the same way as anything else on the cluster.

**How is it different from Terraform?** Terraform runs once when someone applies it and compares against a state
file. Crossplane runs all the time and compares against the cloud itself, so it corrects drift on its own. Here
Terraform builds the long-lived foundations (cluster, network, identities), and Crossplane makes what teams
request on top.

**What is the difference between a managed resource and a composite resource?** A managed resource is one cloud
object (`Bucket`). A composite resource is a request for a whole package of them (`AWSBucket` makes a bucket and six
settings objects), built by a Composition.

**What is an XRD, and why do we write our own?** It defines a new API. Our XRDs give teams a few simple fields
(`team`, `ttl`, a size) and hide everything else, so a team can't leave out a tag or weaken a security setting.

**Are Crossplane resources CRDs?** The kinds are. Crossplane's own kinds, every switched-on managed resource kind
and every XRD each have a CRD: 56 on idp-sandbox. The objects of those kinds (requests and managed resources)
are custom resources, and there are none right now.

**Why are only 21 of about 600 managed resource kinds switched on?** Each active kind costs a CRD and memory in
its provider. The activation policy switches on only the kinds the compositions use.

**How does Crossplane sign in to AWS and Azure without storing keys?** Each provider pod gets a short-lived token
for its service account and swaps it for cloud credentials: an IAM role in AWS (IRSA), a managed identity in Azure
(workload identity federation). Both trust the cluster's OIDC issuer, which Terraform keeps across rebuilds.

**What happens to a bucket if the cluster is destroyed?** It stays in AWS. The next cluster adopts it by name
when the same request is applied from git. To delete it, delete the request first.

**What does Crossplane manage right now?** Nothing in either cloud. The kinds and APIs are installed, but there are
no requests and no managed resources.

**What is `function-patch-and-transform` for, if nothing uses it?** It was the first composition function
installed (ADR-0022). Today's compositions use `function-go-templating` instead, so it can be removed in a later
change.
