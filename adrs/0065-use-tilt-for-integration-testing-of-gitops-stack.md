# Use Tilt for integration testing of the gitops-stack

* Status: accepted
* Deciders: Sheikah, Brutus5000
* Date: 23.12.2025

## Context and Problem Statement

With the move from Docker Compose to Kubernetes (see [ADR-0053](0053-switch-from-docker-compose-to-k8s.md)) the FAF
infrastructure is defined in the gitops-stack repository as Helm charts, which ArgoCD rolls out to the test and
production clusters (see [ADR-0056](0056-introduce-argocd-for-gitops-management.md)). A push to `develop` or `main` is
deployed right away.

The old Docker Compose stack (faf-stack) had a rudimentary CI test that started the stack and ran a Postman collection
against it. The gitops-stack had no automated test at all: broken charts, missing secrets or wrong startup ordering were
only noticed after the deployment to the test cluster. In March 2024 Brutus5000 asked for a CI/CD testing strategy
similar to the old one ([gitops-stack#31](https://github.com/FAForever/gitops-stack/issues/31)).

In July 2024 Sheikah had started [tilt-stack](https://github.com/Sheikah45/tilt-stack), a separate repository that used
[Tilt](https://tilt.dev) to run the charts of the gitops-stack on a local Kubernetes cluster for development. It became
the recommended way to run the FAF infrastructure locally, but as a separate repository it often drifted from the
gitops-stack (different names, configuration and client IDs).

## Decision Drivers

* Catch broken infrastructure changes in pull requests before ArgoCD deploys them
* Test the actual Helm charts and configuration used in production, not a separate copy
* Reuse the same setup for local development and CI, so that both are maintained together
* Run in GitHub Actions without a real cluster or access to production secrets

## Considered Options

* Tilt (`tilt ci`) on a throwaway kind cluster in GitHub Actions
* Keep tilt-stack as a separate repository for local development only and test manually on the test cluster
* An API-level test suite (like the Postman collection of faf-stack) against a deployed environment

## Decision Outcome

Chosen option: "Tilt (`tilt ci`) on a throwaway kind cluster in GitHub Actions", because the Tiltfile already starts
the full stack in dependency order and waits for the health checks of all services, so the same setup that developers
use locally can serve as an integration test.

Sheikah implemented this in two steps, both approved by Brutus5000:

* [gitops-stack#264](https://github.com/FAForever/gitops-stack/pull/264) (13.12.2025) and
  [gitops-stack#267](https://github.com/FAForever/gitops-stack/pull/267) (20.12.2025) prepared the charts for local
  use (local secrets, init jobs for MariaDB, PostgreSQL, MongoDB and RabbitMQ, startup probes) and moved the Tilt
  configuration into the gitops-stack. tilt-stack was archived.
* [gitops-stack#268](https://github.com/FAForever/gitops-stack/pull/268) (opened 23.12.2025, merged 27.12.2025) added
  the `Checks` workflow, which closed gitops-stack#31. It creates a kind cluster with a local registry and runs
  `tilt ci` with the local configuration. The test fails if any resource fails to start or never becomes healthy.

### Positive Consequences

* Every pull request to `develop` is tested by starting the whole infrastructure, including startup ordering and health
  checks
* Local development and CI share one Tiltfile in the gitops-stack, so the local setup can no longer drift from it
* Developers can start everything or only selected services, and run their own services from source against the
  cluster

### Negative Consequences

* The test only checks that services start and become healthy, not that features work end to end
* The full stack is heavy (about 4 GB of memory for the containers alone) and makes CI runs slow, which needed extra
  work (caching of Helm output and container images)
* Charts need local-only additions (local secrets, init jobs, test data), which have to be maintained next to the
  production configuration
