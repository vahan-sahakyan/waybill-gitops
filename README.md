# waybill-gitops

What runs of [waybill-platform](https://github.com/vahan-sahakyan/waybill-platform). Argo CD keeps a local k3d cluster equal to this repo.

| Path | Contents |
|---|---|
| `bootstrap` | applied once by `make cluster-up` in waybill-platform: Argo CD's settings, the root application, throwaway passwords |
| `apps` | one Argo CD application per component, in order: secret store, secrets, infra, services and monitoring |
| `envs/local` | image digests, written by the pipeline, and the secret store's settings |
| `secrets` | which secrets go from OpenBao into the cluster |

- A merge to `main` in waybill-platform ends as a `[deploy]` commit here: new digests, and the commit of the charts that belong to them
- To go back, `git revert` that commit and push. Argo CD looks every minute. The database keeps its new schema
- A change made by hand in the cluster is undone
