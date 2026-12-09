# Movies on Distribution

An SRE and DevOps portfolio project built around the SUPINFO team application SUPCONTENT/SUPMOVIES. The application source for this project is maintained in the controlled [supmovies-sre repository](https://github.com/sfdhafsa/supmovies-sre). The project will develop a production-style delivery and operations platform for a Node.js/Express and React application, with PostgreSQL as its data store.

The goal is to demonstrate how an application can be built, delivered, operated, observed, and recovered—not just how to provision infrastructure.

## Project status

**Current phase:** local CI. Jenkins runs in Docker Compose and discovers application branches through a multibranch job. The application Jenkinsfile tests the backend and web client, builds their deployment images, and pushes both to GitHub Container Registry (GHCR) with the same commit-SHA tag. The pipeline has been exercised locally.

PostgreSQL, the backend, and the web client also run in a local kind cluster. Login and movie data have been tested through local port-forwards. Helm, Argo CD, Terraform-managed GCP infrastructure, observability, and SLOs remain planned. See [ADR 0001](docs/adr/0001-cost-guardrails.md), [ADR 0002](docs/adr/0002-jenkins-docker-builds-with-dind.md), and [ADR 0003](docs/adr/0003-multibranch-ci-and-container-images.md) for the decisions behind the current setup.

## Current delivery workflow

```text
supmovies-sre branch → Jenkins multibranch job
  → backend tests → web-client tests
  → build backend image → build web-client image
  → push both images to GHCR with the checked-out commit SHA
```

Jenkins checks out the application's Jenkinsfile from each discovered branch. The test stages use short-lived Node containers. The backend deployment image runs Express as a non-root user; the web-client deployment image serves the Vite build with Nginx. Each Dockerfile also has a development target.

The GHCR packages contain images built from the backend and web-client source and Dockerfiles in [supmovies-sre](https://github.com/sfdhafsa/supmovies-sre). The images are `ghcr.io/sfdhafsa/supmovies-backend:<sha>` and `ghcr.io/sfdhafsa/supmovies-web-client:<sha>`. Both use the same 12-character Git commit SHA as their tag. The pushes are separate operations, so one can succeed while the other fails. Only use the pair after the pipeline succeeds.

The local frontend reaches the backend through a host port-forward. API and Socket.IO routing for a deployed environment and persistent storage for backend avatar uploads remain to be configured. Jenkins tests and the backend image both use Node 26.

## Planned platform

- **Application:** Node.js, Express, React, PostgreSQL
- **Containers and orchestration:** Docker, Kubernetes, Helm
- **Infrastructure and configuration:** Terraform, Ansible
- **Delivery and GitOps:** Jenkins, Argo CD
- **Cloud:** Google Cloud Platform (GCP), using a cost-controlled GKE environment
- **Observability:** Prometheus, Grafana, and service-level objectives (SLOs)

Components will be introduced as the project reaches each phase; this list describes the target, not features already implemented.

## Repository layout

| Path | Purpose |
| --- | --- |
| `app/` | Integration notes and helper files; application source stays in the controlled [supmovies-sre repository](https://github.com/sfdhafsa/supmovies-sre) |
| `terraform/bootstrap/` | Terraform state and administrative bootstrap resources |
| `terraform/envs/` | Environment-specific infrastructure configuration |
| `terraform/modules/` | Reusable Terraform modules |
| `ansible/` | Host configuration and automation |
| `jenkins/` | Jenkins controller image, plugins, and Configuration as Code for the multibranch job |
| `kubernetes/` | Local PostgreSQL, backend, and web-client manifests and setup instructions |
| `helm/` | Helm charts for application components |
| `gitops/` | Argo CD and GitOps configuration |
| `observability/` | Metrics, dashboards, alerting, and SLO material |
| `scripts/` | Local workflows and operational helper scripts |
| `docs/adr/` | Architecture Decision Records |
| `docs/runbooks/` | Operational procedures |
| `docs/postmortems/` | Reliability incident reviews and learning |

## Cost guardrails

Cloud resources are used only for short, intentional deployment and validation sessions. Local development is the default. The GCP plan uses a separate administrative project for shared setup and remote Terraform state, and a zonal workload cluster with small or Spot-capable nodes where suitable.

Before provisioning cloud resources, the project will provide budget alerts, resource labels including an expiry/TTL, and checks for orphaned resources. Every cloud session must include explicit teardown and a post-session resource check. Budgets and labels support visibility and cleanup; they do not by themselves guarantee a spending cap or delete resources.

The rationale and trade-offs are recorded in [ADR 0001: Cost guardrails](docs/adr/0001-cost-guardrails.md).

## Development approach

Work proceeds in stages so each layer can be exercised locally before adding cloud cost or operational complexity:

1. Establish repository, secret-scanning, documentation, and cost-control foundations.
2. Set up WSL2 as the Linux workspace, then run Ansible, Jenkins, and local Kubernetes there. Vagrant is not part of the current plan.
3. Configure Jenkins to build from the controlled [supmovies-sre repository](https://github.com/sfdhafsa/supmovies-sre), then add CI and DevSecOps checks.
4. Package the app with Helm and use Argo CD to deploy it to local Kubernetes from GitOps configuration.
5. After the local delivery workflow works, prepare GCP budgets and remote Terraform state, then use Terraform for the zonal workload environment. Deploy the same versioned app image and Helm configuration there.
6. Add observability, SLOs, and actionable alerting.
7. Exercise reliability scenarios and publish runbooks, a postmortem, and portfolio documentation.

## Local setup

The SUPMOVIES source is maintained in the controlled [supmovies-sre repository](https://github.com/sfdhafsa/supmovies-sre), under `SUPCONTENT/`. From this repository's root, start the local Jenkins controller and Docker-in-Docker daemon with Docker Desktop running:

```powershell
docker compose up -d --build
docker compose ps
```

Open Jenkins at `http://localhost:8080`. On a fresh Jenkins home, retrieve the initial unlock password with `docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword`, then complete the setup. Existing Jenkins data is stored in the `jenkins-home` volume.

The push stage expects a Jenkins **Username with password** credential with ID `ghcr-credentials`. Its username is the GitHub account and its password is a GitHub personal access token (classic) with `write:packages` permission. Create and manage that credential in Jenkins; keep the token out of Git and logs. New GHCR packages are private by default, so configure package visibility and Kubernetes pull access for the intended environment.

Open `supmovies-multibranch` and select **Scan Multibranch Pipeline Now** to discover branches. The versioned job configuration does not define a periodic scan or webhook. Changes to `jenkins/jenkins.yaml` require a Configuration as Code reload in Jenkins. Changes to the application Jenkinsfile are picked up from the branch Jenkins builds.

To stop the local services without removing their volumes:

```powershell
docker compose down
```

To enable the repository's Gitleaks hook in a new clone, install Gitleaks and run `git config --local core.hooksPath .githooks` from the repository root. Kubernetes and app integration instructions will be added as those parts are implemented.

## Security

Potential secrets must not be committed. The repository ignores common local credential and Terraform state files, and the versioned pre-commit hook scans staged changes with Gitleaks. Keep real credentials in local or managed secret stores, never in tracked files. The hook is a safeguard, not a replacement for careful secret handling.

## License

See [LICENSE](LICENSE).
