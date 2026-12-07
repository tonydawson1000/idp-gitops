# Bootstrap

What `make gitops-up` in the `idp-rosa` repository applies **once per cluster** to get GitOps running. One folder
per cluster, `bootstrap/<cluster>/`, in two phases:

| Phase | Folder | Holds |
|---|---|---|
| 1 | `operator/` | The OpenShift GitOps operator: namespace, operator group, and a subscription pinned to one version with manual approval |
| 2 | `argocd/` | Settings for the default Argo CD instance (OpenShift login only, no local admin), the emptied `default` project, the `platform-root` project (child Applications only) and the `platform` project (components, never RBAC, Secrets or Argo CD objects), and the root application |

The bootstrap script, not Argo CD, owns everything here: Argo CD doesn't manage its own operator or settings, so
`make gitops-down` can remove them cleanly. The script applies this folder at a pinned commit (set in `idp-rosa`),
so a change here takes effect only when that pin moves. The rules are in ADR-0020 in the `idp-rosa` repository.

Rules for everything under `bootstrap/` and `clusters/`:

- No `resources-finalizer` on any Application: deleting an Application must never delete what it manages.
- Local files only: no remote kustomize bases. The script renders each phase and applies only the kinds that phase
  is expected to contain.
- Upgrading the operator is a reviewed change to `channel` and `startingCSV`, tested on `idp-sandbox` first.
