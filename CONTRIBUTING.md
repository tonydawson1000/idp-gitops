# Contributing

How changes get to `main`. This repository follows the same Git workflow as the `idp-rosa` repository, where the
rationale is recorded (ADR-0018). It works the same on any git host and from macOS, Linux and Windows (WSL2).

## One-time setup

1. Tools: `git`, `make`, `pre-commit`, `git-cliff`, and signed commits, as in Workstation setup in the `idp-rosa`
   repository docs. Your git host's CLI is optional.
2. In the repo: `make hooks`. This installs the `pre-commit` and `commit-msg` hooks.

## The flow

```bash
git switch -c feat/short-desc                               # <type>/<short-desc>
# ...change, commit as often as you like (each commit message is checked)...
make lint                                                   # same gates as the hooks, all files
make changelog TITLE="feat(bootstrap): install the openshift gitops operator"
git commit -am "chore(changelog): update"                   # changelog commits are excluded from the changelog
git push -u origin HEAD
# Open a pull request on the git host (web UI or its CLI), titled exactly as TITLE above.
```

After the checks pass, **squash merge** on the git host. The PR title becomes the one commit on `main`, and the
branch is deleted. If you edit the PR title later, run `make changelog TITLE="<new title>"` again and push.

## Commit and PR title format

```text
<type>(<scope>)[!]: <lowercase imperative subject>

[optional body: why]

[optional footers]
BREAKING CHANGE: <what people must do>
Refs: #123
```

### Types

`feat` `fix` `perf` `refactor` `docs` `test` `build` `ci` `chore` `revert`, as in the `idp-rosa` repository.

### Scopes (required)

| Scope | Area |
|---|---|
| `bootstrap` | `bootstrap/`: what a script applies once per cluster to install OpenShift GitOps and the root application |
| `clusters` | `clusters/`: each cluster's root application and ApplicationSets |
| `tenants` | `tenants/`: onboarding a team (one file per team) |
| `services` | `services/`: platform components such as Crossplane, its providers and policy |
| `apis` | `apis/`: golden-path APIs (Crossplane XRDs and Compositions) |
| `scripts` | `scripts/`, `Makefile` |
| `docs` | Documentation: `README.md` files, `CONTRIBUTING.md` |
| `claude` | `CLAUDE.md`, `.claude/` skills and settings |
| `repo` | Repository-wide files: `.gitignore`, `.gitattributes`, pre-commit and lint config |
| `ci` | Git host adapter files (ADR-0018 in the `idp-rosa` repository) |
| `deps` | Tool and version bumps |
| `changelog` | Changelog regeneration (excluded from the changelog itself) |

Adding a type or scope means updating `.pre-commit-config.yaml`, the PR title check
(`.github/workflows/pr-checks.yml`, a git host adapter file) and this page together.

### Breaking changes

Add `!` after the scope (and optionally a `BREAKING CHANGE:` footer) when the change:

- makes Argo CD delete or replace something a cluster runs, or a resource it manages, or
- changes a golden-path API so that existing requests must change, or
- renames or moves a path that Argo CD or another repository points at.

### Examples

```text
feat(bootstrap): install the openshift gitops operator
feat(services): add crossplane with the aws s3 provider
feat(apis)!: rename the bucket retention field
feat(tenants): onboard the platform team
```

## What `main` enforces

The settings are code, kept in the git host adapter files (`.github/`, `scripts/git-host-settings.sh`, `cliff.toml`)
and applied with `make git-host-settings APPLY=1`.

| Rule | Effect |
|---|---|
| Pull request required, squash merge only | No direct pushes; one commit per PR |
| Required checks: **PR title**, **Changelog** | Conventional title, and `CHANGELOG.md` already includes it |
| Signed commits | Unsigned commits are rejected on `main` |
| Linear history, no force push, no deletion | History can't be rewritten |
| No bypass | Applies to admins too |

## Never

- `git commit --no-verify`, `--no-gpg-sign`, or force-pushing a shared branch
- Editing `CHANGELOG.md` by hand
- Committing secrets, account ids, emails or internal hostnames (gitleaks and `.gitignore` back this up)
