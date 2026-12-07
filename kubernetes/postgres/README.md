# Local PostgreSQL on Kubernetes

This directory contains the Kubernetes resources for the local SUPMOVIES
PostgreSQL database.

- `pvc.yaml` requests persistent storage for database files.
- `service.yaml` exposes PostgreSQL inside the cluster as `database:5432`.
- `deployment.yaml` runs one PostgreSQL Pod and connects it to the storage,
  password, and initialization script.

## Prerequisites

- Docker Desktop is running.
- A kind cluster named `movies` is running and accessible through the
  `kind-movies` kubectl context.
- The `supmovies-sre` application repository is cloned locally. It contains
  `SUPCONTENT/database/init/init.sql`.

Run the following commands from the root of the `movies-on-distribution`
repository.

## 1. Create the namespace

If the `movies` namespace doesn't already exist:

```powershell
kubectl --context kind-movies create namespace movies
```

## 2. Create the database Secret

Create `kubernetes/postgres/secret.local.yaml` with a password of your choice:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: postgres-auth
  namespace: movies
type: Opaque
stringData:
  password: "replace-with-a-local-password"
```

This file is ignored by Git. Keep the real password out of version control.

Apply the Secret:

```powershell
kubectl --context kind-movies apply -f kubernetes/postgres/secret.local.yaml
```

## 3. Create the initialization ConfigMap

The SQL script comes from the application repository. Adjust the path if
`supmovies-sre` is cloned elsewhere:

```powershell
kubectl --context kind-movies -n movies create configmap postgres-init `
  --from-file=init.sql=D:\projects\SREproject\supmovies-sre\SUPCONTENT\database\init\init.sql
```

The PostgreSQL image runs the initialization script when it creates a new,
empty database. Changing the ConfigMap later does not automatically rerun it
against an existing database.

## 4. Apply the PostgreSQL resources

```powershell
kubectl --context kind-movies apply `
  -f kubernetes/postgres/pvc.yaml `
  -f kubernetes/postgres/service.yaml `
  -f kubernetes/postgres/deployment.yaml
```

## 5. Verify the setup

```powershell
kubectl --context kind-movies -n movies get deployment,pods,pvc,service
kubectl --context kind-movies -n movies rollout status deployment/postgres
```

The Deployment should be available, the Pod should be running, and the PVC
should be bound. To check that the initialization script created tables:

```powershell
kubectl --context kind-movies -n movies exec deployment/postgres -- `
  psql -U supcontent -d supcontent -c "\dt"
```

The `postgres-data` PVC keeps database files when the Pod is replaced. The
storage is local to the kind environment, so preserve or back up any data you
need before removing the cluster or its storage.