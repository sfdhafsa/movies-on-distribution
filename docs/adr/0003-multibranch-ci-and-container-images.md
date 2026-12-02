# ADR 0003: Multibranch CI and separate application images

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

The backend and web client share the `supmovies-sre` repository. A Jenkins job configured for one branch required a configuration reload whenever a feature branch needed testing. The project also needs versioned application images for local Kubernetes and, later, GKE.

## Decision

Use a Jenkins multibranch pipeline that discovers branches containing a Jenkinsfile. Keep the job definition in this repository's Jenkins Configuration as Code and the pipeline in the application repository. Scan the multibranch job to discover changes; automatic indexing is not configured in the current job definition.

Test the backend and web client before building separate deployment images. Push both images to GitHub Container Registry using the same abbreviated Git commit SHA as their tag. Store the registry token in Jenkins credentials and supply it to Docker login through standard input.

Keep development and deployment targets in each service's Dockerfile. The backend deployment target starts Express with `npm start`; the web-client deployment target builds the Vite application and serves its static files with Nginx. PostgreSQL uses a separate image and persistent storage.

## Options considered

- A single branch-specific job is simple but requires reconfiguration to test other branches. A multibranch job gives each discovered branch its own pipeline.
- Docker Hub can also store the images. GHCR keeps the images under the existing GitHub account and can be used by both local Kubernetes and GKE. Artifact Registry remains an option during the GCP phase.
- A combined frontend and backend image would simplify publication. Separate images support independent Kubernetes workloads and scaling, which are part of the project's learning goals.

## Consequences

- The SHA tag associates both images with the same source commit. Tags can be moved, so future deployment configuration can use image digests when exact immutable image identity is required.
- Both tests and builds must pass before the push stage. The two pushes are sequential and can partially succeed; a successful pipeline is required before using the pair.
- Feature-branch builds can publish images as well as `main` builds. Branch discovery and retention should be reviewed as the number of images grows.
- New GHCR packages default to private. Package visibility and Kubernetes authentication must be configured for each deployment environment.
- CI publishes images but does not deploy them to Kubernetes. API routing, database storage, and an end-to-end frontend-to-backend check remain future work.
