# Switch from Docker Compose to K8s

* Status: accepted
* Deciders: Brutus5000
* Date: 26.05.2023

## Context and Problem Statement

Since 2016 all FAF services have been deployed with Docker and docker-compose (see [ADR-0019](0019-use-docker-and-docker-compose.md)) from the
[faf-stack](https://github.com/FAForever/faf-stack) repository. By 2023 the stack had grown to more than 20 services,
split into three compose files (core services, `faf-extra.yml` and monitoring), on a single NixOS server (see [ADR-0035](0035-switch-os-to-nixos-with-zfs.md)).

The setup had been optimized for years, but hit several limits:
* Every change required SSH access to the server, which also grants access to all (GDPR-protected) data. This made it
  hard to hand over work to application maintainers.
* Configuration and secrets were edited in files directly on the server, so the real state regularly diverged from what
  was described in the Git repository.
* There were no resource limits, so a single misbehaving service could overload the whole server (e.g. the OOM
  incidents in December 2022), and broken services were not restarted based on health checks.
* Updates and configuration changes meant downtime; e.g. the lobby server could not be updated without disconnecting
  all players.

Kubernetes had been proposed before (by sheeo in 2018), but was rejected back then as overkill that would make it almost
impossible for volunteers to set up a production-like environment.

## Decision Drivers

* Manage the state of the server declaratively in Git (GitOps), making SSH logins for regular duties obsolete
* Empower application maintainers to update versions and configuration via a Git workflow without server access
* Make the real configuration visible
* Automated detection of application updates
* Resource limits per service
* Stability: health checks with automatic restarts, multiple replicas where possible, changes without downtime

Explicitly not a goal: a multi-node cluster, scalability, high availability or a managed cloud cluster.

## Considered Options

* Kubernetes (k3s) on the existing bare metal server
* Keep Docker Compose
* Docker Swarm

## Decision Outcome

Chosen option: "Kubernetes (k3s) on the existing bare metal server", because it is the only option that covers all of
the goals above, and a single-node k3s keeps the cost-effective bare metal setup.

Brutus5000 experimented with Kubernetes on test clusters from late 2021 on; a trial migration of faf-stack to
Kubernetes worked in March 2022. A first, script-heavy approach (`Brutus5000/k8s-config`) was followed by a second one
based on GitOps (`Brutus5000/gitops-stack`). With the move to a new production server in May 2023, the
[gitops-stack](https://github.com/FAForever/gitops-stack) repository was created on 26.05.2023, k3s was installed next
to Docker, and Traefik (see [ADR-0032](0032-switch-from-nginx-reverse-proxy-to-traefik.md)) was set up to route traffic to both. A "Road to K8s" project board was started in
June 2023. The lobby server was prepared for rolling updates via
[server#960](https://github.com/FAForever/server/pull/960).

Services were moved piece by piece: Ory Hydra, the user service and some smaller apps in September 2023; the core
services (API, lobby server, replay server, IRC, ...) followed on 16.05.2024. Shared base services such as MariaDB
stayed on the host at first and are exposed to the cluster as services; the data stays on host ZFS datasets mounted via
OpenEBS ZFS. Secrets are managed with Infisical (see [ADR-0055](0055-use-infisical-as-secret-manager.md)) and deployments with ArgoCD (see [ADR-0056](0056-introduce-argocd-for-gitops-management.md)).

### Positive Consequences

* Cluster state, versions and configuration are managed in Git and can be changed via pull requests
* Maintainers can manage the cluster via a web interface without SSH access to the server
* Resource limits, health checks and graceful rolling updates (e.g. a one hour shutdown grace period for the lobby
  server)
* Automated update PRs via Renovate
* A single node cluster is a first step towards multiple nodes, should that ever be needed

### Negative Consequences

* Kubernetes is much more complex than docker-compose and introduces many new concepts and potential bugs
* Additional resource overhead for the Kubernetes components
* Additional tooling is needed (Helm, Infisical, ArgoCD)
* Running only some of the services locally for development is no longer as simple as with faf-stack; a minimal
  docker-based test setup no longer works
* For a long transition period two deployment systems (faf-stack and gitops-stack) had to be operated side by side
