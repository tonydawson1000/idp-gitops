# Tenants

One file per team, `tenants/<team>.yaml`. Onboarding a team is adding its file: it registers the team's
`idp-team-<team>-requests` repository with Argo CD and the namespaces its requests go to.
