# orbia-scuba-app - Scuba Dive Log (application code)

Sample application for the Orbia NKP POC: FastAPI backend, MySQL database and an
nginx frontend (non-root, port 8080).

This repository holds only code and Dockerfiles. Deployment lives in
`orbia-scuba-gitops`, which NKP Project CD (Flux) watches. Jenkins never deploys
to a cluster: it pushes images to ghcr.io and commits the new image tag to the
GitOps repository.

## Layout

```
backend/            FastAPI app + pytest tests + multi-stage Dockerfile
  tests/            API tests, run with SQLite during the image build
frontend/           index.html + nginx.conf + Dockerfile (nginx-unprivileged)
ci/update-gitops.sh writes the new tag to the GitOps repository
compose.yml         local run with Docker or Podman Compose
Jenkinsfile         CI pipeline used by Jenkins on NKP
```

## What the pipeline does

1. **Backend:** kaniko builds the Dockerfile inside the cluster, without Docker.
   The `tests` stage runs pytest; if a test fails, no image is pushed.
2. **Frontend:** kaniko builds and pushes the nginx image.
3. **Tag:** `ci/update-gitops.sh` writes the tag (first 7 characters of the commit)
   to `envs/demo/values.yaml` in `orbia-scuba-gitops`. Flux applies it.

Images: `ghcr.io/<owner>/scuba-backend` and `ghcr.io/<owner>/scuba-frontend`.

## Run locally

```bash
docker compose up --build      # or: podman compose up --build
# open http://localhost:8080
```

Credentials in `compose.yml` are demo values only.
