# Bootstrap

What a script applies **once per cluster** to get GitOps running: the OpenShift GitOps operator subscription,
the Argo CD settings the platform needs, and the root application. After that, Argo CD manages everything else,
itself included.

One folder per cluster: `bootstrap/<cluster>/`. Nothing here yet: it arrives with the GitOps bootstrap work.
