# orbia-scuba-gitops - deployment of Scuba Dive Log

GitOps repository of the Orbia NKP POC. It holds what runs on the cluster: the
`scuba` Helm chart and the values of each environment. NKP Project CD (the Flux
embedded in NKP) watches this repository and applies every change.

Application code lives in `orbia-scuba-app`. Its Jenkins pipeline pushes images
to ghcr.io and commits here only to update the image tags.

## Layout

```
charts/scuba/          Helm chart: backend, frontend, MySQL (StatefulSet + volume), Ingress
envs/demo/values.yaml  registry, image tags (written by CI) and environment settings
flux/                  GitRepository + HelmRelease applied by NKP Project CD
```

## NKP Project CD

NKP UI: Project > Continuous Deployment (CD) > Add GitOps Source:

- Repository URL: `https://github.com/<owner>/orbia-scuba-gitops`
- Branch: `main`
- Path: `./flux`

NKP applies the `flux/` folder in the project namespace. The `GitRepository`
fetches the chart and values; the `HelmRelease` installs the `scuba` release.

## Changing the application

- New code: commit to `orbia-scuba-app`; Jenkins updates the tags here.
- Configuration (for example `frontend.replicaCount`): edit `envs/demo/values.yaml`,
  commit and push. Flux applies it within about a minute.
- Rollback: `git revert` the commit and push.

## Credentials

MySQL passwords are plain text in the chart Secrets for the demo only. In
production, use Sealed Secrets or External Secrets.
