# Local backend on Kubernetes

This directory contains the Kubernetes resources for the SUPMOVIES backend.

- `configmap.yaml` provides the port and PostgreSQL connection settings.
- `deployment.yaml` runs the backend image and configures its readiness probe.
- `service.yaml` exposes the backend inside the cluster as `backend:3000`.

## Prerequisites

- Docker Desktop and the kind cluster `movies` are running.
- PostgreSQL is initialized and available in the `movies` namespace. Follow the [PostgreSQL setup](../postgres/README.md), including the `postgres-auth` Secret.
- The cluster can pull the GHCR image specified in `deployment.yaml`. If the package is private, configure an image pull Secret in the `movies` namespace and reference it from the Pod specification.

Run the following commands from the root of the `movies-on-distribution` repository.

## 1. Create the backend Secret

Create `kubernetes/backend/secret.local.yaml` and replace the placeholders with local values:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-auth
  namespace: movies
type: Opaque
stringData:
  JWT_SECRET: "replace-with-a-long-random-value"
  ADMIN_PASSWORD: "replace-with-a-local-admin-password"
  GOOGLE_CLIENT_ID: "replace-with-local-value"
  GOOGLE_CLIENT_SECRET: "replace-with-local-value"
  TMDB_API_KEY: "replace-with-your-tmdb-api-key"
```

The file is ignored by Git. The backend uses `ADMIN_PASSWORD` when creating the initial admin account; changing it does not update an existing account's password. The backend initializes its Google OAuth strategy on startup. Valid OAuth credentials and a suitable callback URL are needed to use Google sign-in. `TMDB_API_KEY` is required for movie data from TMDB.

Apply the ConfigMap and Secret:

```powershell
kubectl --context kind-movies apply `
  -f kubernetes/backend/configmap.yaml `
  -f kubernetes/backend/secret.local.yaml
```

If the backend is already running and its Secret is updated, restart the Deployment to load the new environment values:

```powershell
kubectl --context kind-movies -n movies rollout restart deployment/backend
kubectl --context kind-movies -n movies rollout status deployment/backend
```

## 2. Deploy the backend

The Deployment references a specific commit-SHA-tagged GHCR image. Apply the Deployment and Service:

```powershell
kubectl --context kind-movies apply `
  -f kubernetes/backend/deployment.yaml `
  -f kubernetes/backend/service.yaml
```

## 3. Verify the backend

```powershell
kubectl --context kind-movies -n movies rollout status deployment/backend
kubectl --context kind-movies -n movies get deployment,pods,service
kubectl --context kind-movies -n movies logs deployment/backend
```

To check the health endpoint from the host, start a port-forward and leave it running:

```powershell
kubectl --context kind-movies -n movies port-forward service/backend 3000:3000
```

In a second terminal, run:

```powershell
curl.exe http://localhost:3000/api/health
```

The endpoint should return `{"status":"ok"}`. Stop the port-forward with `Ctrl+C` when finished.

Avatar uploads are stored inside the backend container. Persistent upload storage and external routing are still to be configured.
