# Bootstrap

What `make gitops-up` in the `idp-rosa` repository applies **once per cluster** to get GitOps running. One folder
per cluster, `bootstrap/<cluster>/`, in four phases:

| Phase | Folder | Holds |
|---|---|---|
| 1 | `operator/` | The OpenShift GitOps operator: namespace, operator group, and a subscription pinned to one version with manual approval |
| 2 | `argocd/` | Settings for the default Argo CD instance (OpenShift login only, no local admin, aggregated controller roles, health checks for child applications); the controller's rights (`clusterrole-controller-*.yaml`, `rbac-crossplane-system.yaml`); the admission policies that limit what Argo CD may do with RBAC, which Azure resource groups anyone may name, and which provider images may run with a cloud identity; the emptied `default` project and the locked-down projects; the root application |
| 3 | `crossplane/` | How Crossplane runs each package (`DeploymentRuntimeConfig`), including the S3 provider's AWS role, filled in at apply time, and the Azure provider's service account and token. Applied as soon as Crossplane's kinds exist |
| 4 | `crossplane-azure/` | The Azure provider's sign-in (`ClusterProviderConfig`): tenant, subscription and managed-identity IDs filled in at apply time, after a read-only check of the identity's trust. Applied as soon as the Azure provider family has created the kind (ADR-0025) |

The bootstrap script, not Argo CD, owns everything here: Argo CD doesn't manage its own operator, settings, rights or
projects, so a merge can never widen what Argo CD may do, and `make gitops-down` can remove them cleanly. The script
applies this folder at a pinned commit (set in `idp-rosa`), so a change here takes effect only when that pin moves.
The rules are in ADR-0020 to ADR-0023 and ADR-0025 in the `idp-rosa` repository.

The projects:

| Project | From | May deploy |
|---|---|---|
| `platform-root` | this repo | Child `Application` objects in `openshift-gitops` only |
| `platform` | this repo | Namespaces, and config maps in `idp-system` |
| `platform-crossplane-install` | the Crossplane Helm chart repository | The chart's ClusterRoles and bindings; service accounts, secrets, services and deployments in `crossplane-system` |
| `platform-crossplane-config` | this repo | Crossplane `Provider` and `Function` packages and the AWS `ClusterProviderConfig`; nothing namespaced |
| `platform-smoke-test` | this repo | TEMPORARY: raw S3 resources and an Azure resource group in `idp-smoke`, until the golden-path API exists |

Every project is an allow list. A new component needs a project entry and, usually, a controller role here, both
reviewed as security changes.

Rules for everything under `bootstrap/` and `clusters/`:

- No `resources-finalizer` on any Application: deleting an Application must never delete what it manages.
- Local files only: no remote kustomize bases. The script renders each phase and applies only the kinds that phase
  is expected to contain.
- Upgrading the operator is a reviewed change to `channel` and `startingCSV`, tested on `idp-sandbox` first.
- A role with the `argocd/aggregate-to-admin` label adds rights to Argo CD: only this folder may contain one, and
  the admission policy refuses it from Argo CD.
