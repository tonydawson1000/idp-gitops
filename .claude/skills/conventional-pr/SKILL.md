---
name: conventional-pr
description: Commit work and open or update a pull request following this repo's Git workflow (ADR-0018) - feature branch, signed Conventional Commits with a required scope, regenerated CHANGELOG.md, push, and a PR whose title is the squash-merge commit. Use when the user asks to commit, open a PR, or "ship" changes. Never merges.
---

# Conventional commit + PR

Rules: `CONTRIBUTING.md` (types, scopes, breaking-change definition). Only commit or push when the user asked.

1. **Branch:** if on `main`, `git switch -c <type>/<short-desc>`. Never commit to `main`.
2. **Review the diff:** `git status`, `git diff`. Make sure no secrets, kubeconfigs, account ids, emails or internal hostnames are included.
   Check that the README updates required by the change are there.
3. **Pick the PR title** (it becomes the squash commit on `main`): `type(scope)[!]: lowercase imperative subject`, using a
   scope from the allowed list. Add `!` if it meets the breaking definition. Propose it to the user if it's ambiguous.
4. **Gates:** `make lint` (never `--no-verify`).
5. **Commit** the work (signed by git config; never `--no-gpg-sign`). Small logical commits are fine. Each message must
   pass the commit-msg hook. End messages with the attribution footer this session specifies.
6. **Changelog:** `make changelog TITLE="<pr title>"`, then commit with `chore(changelog): update`.
7. **Push and PR** (ask before pushing): `git push -u origin HEAD`, then open the pull request on the git host with
   the PR title, using the host CLI if it is installed (see Workstation setup in the `idp-rosa` repository docs),
   otherwise give the user the push output's link. Fill the repo's PR template honestly,
   including what Argo CD will create, change or delete.
8. **Checks:** watch the PR checks with the host CLI, or ask the user to check them. If **Changelog** fails (for example after a title edit or rebase onto a newer `main`),
   re-run step 6 and push.
9. **Never merge.** Tell the user it's ready to squash merge on the git host.
