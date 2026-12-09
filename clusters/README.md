# Clusters

What each cluster runs, one folder per cluster: `clusters/<cluster>/`. The cluster's root application syncs its
folder from `main` with automated sync, pruning and self-heal: removing a manifest from git removes it from the
cluster (ADR-0020 in the `idp-rosa` repository).

The root application (project `platform-root`) may only create child Applications: one per component, in
`clusters/<cluster>/apps/`, each deploying its own folder in the project made for it in the bootstrap. Order them
with sync waves; the root waits for each wave to be Healthy. Child Applications never carry a
`resources-finalizer`. To retire a component, remove its manifests first and merge; then remove its Application.

`idp-sandbox` today:

| Wave | Application | Project | What |
|---|---|---|---|
| - | `idp-system` | `platform` | The `idp-system` namespace and a `cluster-info` config map |
| 0 | `crossplane` | `platform-crossplane-install` | Crossplane 2.5.0 from its Helm chart, OpenShift-safe values |
| 1 | `crossplane-packages` | `platform-crossplane-config` | The S3 provider and AWS provider family, the Azure provider family (which also runs the resource group controller), and the patch-and-transform function, pinned by digest; the `idp-platform` activation policy, which switches on only the managed resource kinds the platform uses (S3 and Azure's ResourceGroup) |
| 2 | `crossplane-config` | `platform-crossplane-config` | AWS credentials by web identity (`ClusterProviderConfig` `default`); the Azure one is applied by the bootstrap (phase 4) because it holds IDs |
| 3 | `smoke-test` | `platform-smoke-test` | TEMPORARY: bucket `mlz-idp-sandbox-platform-smoke-test` with every platform default, from raw S3 resources, and Azure resource group `mlz-idp-sandbox-platform-smoke-test` in `uksouth` |

The packages can't become healthy until `make gitops-up` in `idp-rosa` has applied their runtime configuration
(bootstrap phase 3), which carries the S3 provider's AWS role. Package objects carry
`argocd.argoproj.io/sync-options: Prune=false,Delete=false`: removing one from git must not remove its CRDs, which
would delete every resource of those kinds.
