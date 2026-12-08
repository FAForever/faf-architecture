# Use infisical as secret manager

* Status: accepted
* Deciders: Brutus5000
* Date: 17.09.2023

## Context and Problem Statement

In faf-stack (see [ADR-0019](0019-use-docker-and-docker-compose.md)) secrets such as database passwords and OAuth client secrets lived in environment and
configuration files directly on the server. They were not versioned, could only be changed by people with SSH access,
and their real state was not visible to anyone else.

With the move to Kubernetes (see [ADR-0053](0053-switch-from-docker-compose-to-k8s.md)) all configuration is described in the public
[gitops-stack](https://github.com/FAForever/gitops-stack) repository and deployed via GitOps (see [ADR-0056](0056-introduce-argocd-for-gitops-management.md)). Secrets
must not be committed to this repository, but still need to end up as Kubernetes secrets mounted into the pods.

## Decision Drivers

* No secrets in the public Git repository
* Native Kubernetes integration that syncs secrets into the cluster and keeps them up to date
* Secrets can be managed by maintainers via a web interface without SSH access to the server
* Low operational effort for a small team of volunteers
* Usable for other purposes too, e.g. Docker or GitHub Actions secrets

## Considered Options

* Infisical (cloud hosted)
* Infisical (self-hosted)
* Bitwarden / Vaultwarden (via External Secrets)
* Secret files on the server as before

## Decision Outcome

Chosen option: "Infisical (cloud hosted)", because it offers a working Kubernetes operator that syncs secrets into the
cluster, and using the hosted version avoids operating yet another service.

Brutus5000 created an Infisical account for FAF on 17.09.2023 and invited the server admins. On the same day the
Infisical operator was added to gitops-stack
([9bc3e1c](https://github.com/FAForever/gitops-stack/commit/9bc3e1c)). Bitwarden, which FAF already used, was brought up
as an alternative, but its Kubernetes integration was considered too immature at that time (beta). Secrets are pulled
into the cluster per application via a shared `infisical-secret` Helm library chart, with separate Infisical
environments for test and production.

### Positive Consequences

* No secrets in the Git repository, while all other configuration is public
* Secrets are managed centrally with access control and can be changed without server access
* Changed secrets are synced automatically, and pods are restarted via the Reloader operator

### Negative Consequences

* FAF depends on an external SaaS. An Infisical outage on 01.03.2024 caused all secrets to be re-synced and services to
  be restarted, which temporarily broke Ory Hydra's database login.
* FAF did not get the promised pro plan for open source projects
* Breaking changes on the Infisical side require follow-up work, e.g. the migration from service tokens to universal
  auth in June 2024
* Contributors who want to run the gitops-stack locally need their own Infisical project with matching secrets
* Login problems with Infisical can lock admins out of the secrets (happened in July 2026)
