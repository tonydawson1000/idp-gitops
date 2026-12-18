# Changelog

All notable changes to this repository, generated from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
by [git-cliff](https://git-cliff.org). **Do not edit by hand.** Run `make changelog` (see `docs/contributing.md`).

## 2026-12

- **docs(docs):** explain crossplane on idp-sandbox
- **docs(docs):** explain the seven argo cd applications on idp-sandbox
- **chore(clusters)!:** remove the temporary smoke-test application
- **chore(clusters)!:** remove the smoke-test buckets and resource groups
- **chore(clusters)!:** remove all golden-path requests on aws and azure
- **fix(apis):** drop the duplicate ready column from the request apis
- **chore(clusters)!:** remove the monday vms on aws and azure
- **feat(clusters):** request a wednesday bucket and resource group as team requests
- **feat(apis):** add the azure resource group team request
- **feat(apis):** add the aws bucket team request
- **feat(clusters):** request a mixed set of wednesday resources on both clouds
- **feat(clusters):** request the tuesday azure vm
- **feat(clusters):** request the tuesday aws vm
- **fix(apis):** adopt aws vm resources whose earlier create failed
- **feat(apis):** adopt aws golden-path vms after a cluster rebuild
- **fix(apis):** give the azure vm network interface its subnet id directly
- **fix(apis):** adopt the azure vm subnet link and shutdown schedule after a rebuild
- **feat(clusters):** request the monday azure vm for the overnight adoption test
- **feat(clusters):** request the monday aws vm for the overnight adoption test
- **fix(apis)!:** name azure vm resources from the request so a rebuild adopts them
- **chore(clusters)!:** remove the demo azure virtual machine request
- **chore(clusters)!:** remove the demo aws virtual machine request
- **feat(clusters):** request a demo azure virtual machine
- **feat(apis):** add the azure virtual machine golden path api and its providers
- **fix(apis):** keep existing vms when the first-boot script changes
- **fix(apis):** install the aws cli over https only on first boot and replace the vm when it changes
- **feat(clusters):** request a demo aws virtual machine
- **fix(bootstrap):** name the golden-path request kind in the requests controller role
- **feat(apis):** add the aws virtual machine golden path api and its providers
- **fix(clusters):** let crossplane manage the demo bucket and resource group
- **feat(clusters):** add a demo bucket and azure resource group
- **feat(clusters):** switch on managed resource kinds from a git-managed activation policy
- **fix(clusters):** sign in to azure from the provider family, not a second package
- **feat(clusters):** add the azure provider, a smoke-test resource group and provider identity guardrails
- **fix(bootstrap):** request an sts audience token for the s3 provider
- **fix(clusters):** pass crossplane helm values as a string so nulls apply
- **fix(clusters):** sync the crossplane chart with server-side apply
- **feat(clusters):** install crossplane, its s3 provider and a smoke-test bucket on idp-sandbox
- **feat(bootstrap):** add argo cd aggregated rights, admission guardrail and crossplane projects
- **feat(bootstrap):** bootstrap openshift gitops and the root application on idp-sandbox
- **chore(repo):** set up the git workflow and repository layout
