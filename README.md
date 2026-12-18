# idp-gitops

What each OpenShift cluster in the internal developer platform (IDP) runs. Argo CD (OpenShift GitOps) on each
cluster applies this repository, so a cluster rebuilt from nothing ends up running exactly what is here.

The clusters themselves (AWS, ROSA, IAM) are Terraform in the `idp-rosa` repository, which also holds the
architecture decisions (ADRs) and runbooks.

## Layout

| Path | Holds |
|---|---|
| `bootstrap/<cluster>/` | Applied once per cluster by a script: OpenShift GitOps and the root application |
| `clusters/<cluster>/` | The cluster's root application and ApplicationSets |
| `tenants/<team>.yaml` | One file per team: registers its request repository |
| `docs/` | Explanations: [the Argo CD applications on idp-sandbox](docs/argocd-applications.md), [Crossplane on idp-sandbox](docs/crossplane.md) |
| `services/` | Platform components: Crossplane, providers, policy (later `idp-services`) |
| `apis/` | Golden-path APIs: XRDs and Compositions (later `idp-apis`) |

## Working on this repository

Changes reach `main` only through pull requests, squash merged, with signed Conventional Commits and a generated
changelog: see [CONTRIBUTING.md](CONTRIBUTING.md). Run `make help` for the targets, and `make hooks` once after
cloning.

The repository is public: never commit account ids, emails, credentials or internal hostnames.
