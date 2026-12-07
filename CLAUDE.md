# idp-gitops

What each OpenShift cluster runs, applied by Argo CD (OpenShift GitOps). Part of the internal developer platform (IDP); the clusters, ADRs and runbooks live in the
sibling `idp-rosa` repository. Read its `CLAUDE.md` and ADRs before changing how things work here.

## Rules

- Git workflow (ADR-0018): never commit to `main`; branch as `<type>/<short-desc>`; commit only when asked.
  Conventional Commits with a required scope from: `bootstrap clusters tenants services apis scripts docs claude repo ci deps changelog`.
  Lowercase imperative subject, `!` for breaking (see CONTRIBUTING.md). Commits are SSH-signed. Never use
  `--no-verify`, `--no-gpg-sign` or force-push. Before opening/updating a PR: `make changelog TITLE="<pr title>"`
  and commit `CHANGELOG.md`. Use the `conventional-pr` skill.
- Host-neutral: say "the git host" or "the git repo", never a provider name, except in the git host adapter files
  (`.github/`, `scripts/git-host-settings.sh`, `cliff.toml`).
- The repo is public: never commit secrets, account ids, emails or internal hostnames.
- Every IDP repository name starts with `idp-` (team request repos: `idp-team-<name>-requests`).
- Nothing here creates cloud resources directly: Crossplane does, from requests in `idp-team-*-requests`.
  Resources survive cluster rebuilds; deleting them is an explicit purge, never a side effect (ADR-0019).
- Teardown must never delete the root application or request objects: Argo CD would prune them and
  Crossplane would delete the AWS resources.
- Pin every version (operator channels and CSVs, Helm charts, providers). Environments are folders, not branches.

## Commands

```bash
make help          # all targets
make hooks         # once after cloning
make lint          # every pre-commit hook on all files
make changelog TITLE="<pr title>"
make git-host-settings   # read-only; APPLY=1 applies main protection
```
