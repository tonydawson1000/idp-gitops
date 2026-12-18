# The Argo CD applications on idp-sandbox

Argo CD (OpenShift GitOps) on idp-sandbox shows eight applications. One is the root and seven are its children.
Six of them, the root included, read from this repository. One, `crossplane`, reads a Helm chart. None of them makes
anything in AWS or Azure on its own: only the request files under `clusters/idp-sandbox/requests/` (and, before it
was emptied, `smoke-test/`) do, through Crossplane.

## How they fit together

```text
make gitops-up (idp-rosa)        applies bootstrap/idp-sandbox/ once: operator, Argo CD settings, projects, root app
└── idp-sandbox-root             clusters/idp-sandbox/            creates the seven child Applications
    ├── idp-system               wave 0  (no wave set)            namespace + cluster-info config map
    ├── crossplane               wave 0  Helm chart               Crossplane itself
    ├── crossplane-packages      wave 1  crossplane-packages/     providers and functions
    ├── crossplane-config        wave 2  crossplane-config/       the AWS sign-in (ClusterProviderConfig)
    ├── crossplane-apis          wave 2  apis/                    the golden-path APIs (XRDs + Compositions)
    ├── requests                 wave 3  requests/                golden-path requests: these make cloud resources
    └── smoke-test               wave 3  smoke-test/              TEMPORARY raw managed resources (now empty)
```

This is the "app of apps" pattern. The root application's only job is to create the other applications. The bootstrap
script applies the root once, and everything after that comes from git.

Sync waves set the order. The root waits for every application in a wave to be Healthy before it starts the next
wave. Crossplane has to be running (wave 0) before its packages can install (wave 1). The packages have to create
their kinds before the provider configuration and APIs can use them (wave 2). The APIs have to exist before anyone
can make a request (wave 3).

## The eight applications

| Application | Project | Source | Deploys into | What it deploys | Cloud resources? |
|---|---|---|---|---|---|
| `idp-sandbox-root` | `platform-root` | this repo, `clusters/idp-sandbox` | `openshift-gitops` | The seven child `Application` objects, nothing else | No |
| `idp-system` | `platform` | this repo, `clusters/idp-sandbox/idp-system` | `idp-system` | The `idp-system` namespace and the `cluster-info` config map | No |
| `crossplane` | `platform-crossplane-install` | Helm chart `crossplane` 2.5.0 from `charts.crossplane.io/stable` | `crossplane-system` | Crossplane core: its two deployments (`crossplane`, `crossplane-rbac-manager`), webhook service, TLS secrets, service accounts and cluster roles | No |
| `crossplane-packages` | `platform-crossplane-config` | this repo, `clusters/idp-sandbox/crossplane-packages` | cluster-wide | 9 providers (the AWS and Azure families, plus AWS EC2, S3, Secrets Manager and Azure compute, DevTest Labs, Key Vault, network), 4 composition functions, and the activation policy that turns on only the managed-resource kinds the platform uses | No |
| `crossplane-config` | `platform-crossplane-config` | this repo, `clusters/idp-sandbox/crossplane-config` | cluster-wide | The AWS provider's `ClusterProviderConfig` named `default`, which signs in with the cluster's AWS role (IRSA) | No: it says *how* to sign in, it makes nothing |
| `crossplane-apis` | `platform-crossplane-config` | this repo, `apis` | cluster-wide | The four golden-path APIs, each an XRD (the API's schema) and a Composition (what it builds): `AWSBucket`, `AWSVirtualMachine`, `AzureResourceGroup`, `AzureVirtualMachine` | No: an API makes nothing until someone requests it |
| `requests` | `platform-requests` | this repo, `clusters/idp-sandbox/requests` | `idp-requests` | The `idp-requests` namespace and one file per golden-path request. **Each request makes real AWS or Azure resources** | **Yes**, one set per request file. Now none: the namespace only (PR #38) |
| `smoke-test` | `platform-smoke-test` | this repo, `clusters/idp-sandbox/smoke-test` | `idp-smoke` | TEMPORARY: the `idp-smoke` namespace, and raw S3 buckets and Azure resource groups that proved the providers before the APIs existed | **Yes**, while it held resources. Now none: the namespace only (PR #39) |

### idp-sandbox-root

The root. It reads `clusters/idp-sandbox/kustomization.yaml`, which lists one file per child application in
`clusters/idp-sandbox/apps/`. Adding a component means adding a file there and a line in that list. Its project,
`platform-root`, lets it create `Application` objects in `openshift-gitops` and nothing else. The root itself is not
in git under `clusters/`: the bootstrap applies it from `bootstrap/idp-sandbox/argocd/root-application.yaml`.

### idp-system

The smallest application. It holds a namespace for the platform's own objects and a `cluster-info` config map
(`cluster: idp-sandbox`, `environment: sandbox`, `managed-by: argocd`). It was the first thing deployed, to prove the
whole path from git through Argo CD to the cluster.

### crossplane

Crossplane itself: the controller that watches Kubernetes objects and creates the matching cloud resources. It is
the only application that doesn't read this repository. It installs the upstream Helm chart at a pinned version
(2.5.0), with values set in `clusters/idp-sandbox/apps/crossplane.yaml`. The namespace and Argo CD's rights to deploy
there come from the bootstrap.

### crossplane-packages

The plugins Crossplane needs:

- **Providers** each add one cloud service's resource kinds and a controller for them (for example `provider-aws-s3`
  adds `Bucket`). The two "family" providers hold the shared sign-in for AWS and for Azure.
- **Functions** are the steps a Composition runs to turn a request into resources (`function-patch-and-transform`,
  `function-go-templating`, `function-environment-configs`, `function-auto-ready`).
- **The activation policy** (`idp-platform`) switches on only the kinds the platform uses, so the cluster doesn't
  carry hundreds of unused CRDs.

How each package runs (its AWS role or Azure identity) is set by the bootstrap, not here.

### crossplane-config

The AWS provider's sign-in. It names no account or role: the bootstrap gives the provider pods the AWS role, and this
says "use it" (`source: IRSA`). The Azure sign-in is applied by the bootstrap instead (`bootstrap/idp-sandbox/
crossplane-azure/`), because it needs IDs filled in at apply time.

### crossplane-apis

The golden-path APIs teams request from. Each API is a pair:

- a **CompositeResourceDefinition (XRD)**, the schema: the fields a team fills in, such as a bucket's purpose or a
  VM's size;
- a **Composition**, the recipe: which managed resources to create for a request, with the platform's defaults
  (tags, encryption, network rules).

The four APIs are `AWSBucket`, `AWSVirtualMachine`, `AzureResourceGroup` and `AzureVirtualMachine`, all namespaced.

### requests

Golden-path requests kept in this repository, one file per request, in `idp-requests`. This is where cloud resources
come from: a file here becomes an XR (a request object), the Composition turns it into managed resources, and the
providers create them in AWS or Azure. Deleting the file deletes everything the request made, in the cloud too.

### smoke-test

TEMPORARY. Raw managed resources (no API in between) that proved the S3 and Azure providers worked before the
golden-path APIs existed. Emptied by PR #39, so the application now holds only its namespace and can be removed.

## What Argo CD does not manage

- **The bootstrap** (`bootstrap/idp-sandbox/`): the GitOps operator, Argo CD's own settings, its projects and rights,
  the admission policies, how each Crossplane package runs, and the Azure sign-in. `make gitops-up` in idp-rosa
  applies these, so a merge to this repository can never widen what Argo CD may do.
- **The cloud identities Crossplane uses**: the AWS IAM roles and the Azure managed identities are Terraform in
  idp-rosa (stacks 30, 35, 36, 37), not Kubernetes objects.
- **The cluster**: ROSA, its VPC and its IAM are Terraform in idp-rosa.

## Questions you might be asked

**Does Argo CD manage any AWS or Azure resources?** Not directly. Argo CD manages Kubernetes objects. Some of those
objects (the requests, and the smoke-test resources) are Crossplane resources, and Crossplane makes the matching
cloud resources. With `requests/` and `smoke-test/` empty, Crossplane manages nothing in either cloud
(`oc get managed -A` returns no resources).

**Why does deleting an Application not delete what it made?** No application has the `resources-finalizer`
(ADR-0019, ADR-0020 in idp-rosa), so deleting one leaves its objects, and their cloud resources, in place. To delete
cloud resources, delete the request's file from git and let Argo CD sync. That is why PRs #38 and #39 deleted files
and kept the applications.

**Why is one application a Helm chart?** Crossplane is third-party software that its maintainers publish as a Helm
chart. Installing their chart at a pinned version is simpler and safer than copying its manifests into this
repository.

**What are projects for?** Each project is an allow list: which repository an application may read, and which kinds
and namespaces it may deploy. A mistake in one application's folder can't deploy something outside its project.

**What happens when the cluster is destroyed?** All eight applications and everything they deployed go with it.
Nothing in AWS or Azure depends on them once the requests are gone. On the next `make sandbox-up` the bootstrap
recreates the root, and the root recreates the rest from git.
