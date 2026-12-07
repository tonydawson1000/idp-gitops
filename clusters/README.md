# Clusters

What each cluster runs, one folder per cluster: `clusters/<cluster>/`. The cluster's root application syncs its
folder from `main` with automated sync, pruning and self-heal: removing a manifest from git removes it from the
cluster (ADR-0020 in the `idp-rosa` repository).

Platform components are added as child Applications in the `platform` project, ordered with sync waves (Crossplane,
then its provider, then provider config, then the golden-path APIs). Child Applications never carry a
`resources-finalizer`. To retire a component, remove its manifests first and merge; then remove its Application.
