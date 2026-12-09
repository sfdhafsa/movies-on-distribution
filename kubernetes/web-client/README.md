# Local web client on Kubernetes

This directory contains the local SUPMOVIES web-client resources.

- `deployment.yaml` runs the commit-SHA-tagged frontend image and checks that Nginx serves requests.
- `service.yaml` exposes the frontend inside the cluster as `web-client:80`.

## Prerequisites

- Docker Desktop and the kind cluster `movies` are running.
- The `movies` namespace exists.
- PostgreSQL and the backend are running. Follow the [PostgreSQL](../postgres/README.md) and [backend](../backend/README.md) setup instructions.
- The backend Secret has a valid TMDB API key for movie data.
- The cluster can pull the GHCR image in `deployment.yaml`. If the package is private, configure an image pull Secret in the `movies` namespace and reference it in the Pod specification.

Run the following commands from the root of `movies-on-distribution`.

## Deploy and check the web client

```powershell
kubectl --context kind-movies apply `
  -f kubernetes/web-client/deployment.yaml `
  -f kubernetes/web-client/service.yaml

kubectl --context kind-movies -n movies rollout status deployment/web-client
kubectl --context kind-movies -n movies get deployment,pods,service
```

## Test the local application

In one PowerShell terminal, forward the frontend Service and leave the command running:

```powershell
kubectl --context kind-movies -n movies port-forward service/web-client 5173:80
```

In a second terminal, forward the backend Service:

```powershell
kubectl --context kind-movies -n movies port-forward service/backend 3000:3000
```

Open `http://localhost:5173`, sign in with a local account, and check that movie data loads. The React app runs in the browser and currently defaults to the API at `http://localhost:3000/api`; the second port-forward makes that address reach the backend. Stop both port-forwards with `Ctrl+C` when finished.

The Deployment and backend Deployment currently use images tagged with the same application commit SHA. When changing image versions, update and verify both tags together. Ingress and environment-specific API and Socket.IO routing remain future work.
