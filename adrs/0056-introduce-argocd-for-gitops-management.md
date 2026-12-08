# Introduce ArgoCD for GitOps management

* Status: accepted
* Deciders: Brutus5000
* Date: 20.09.2023

## Context and Problem Statement

With the switch to Kubernetes (see [ADR-0053](0053-switch-from-docker-compose-to-k8s.md)), one of the main goals was to manage the whole cluster state via Git:
every change is committed to a repository and then deployed automatically, making SSH logins for regular duties
obsolete. Application maintainers should be able to update versions and configuration through pull requests without
getting access to the server, and the actual state of the cluster should be visible.

Applying manifests from a Git repository manually or via scripts (as in Brutus5000's first, script-heavy Kubernetes
approach) does not ensure that the cluster matches the repository, and still requires cluster access for every change.

## Decision Drivers

* Git repository as single source of truth for the cluster state
* Automatic deployment of merged changes
* Visibility of the deployed state and of differences to the repository
* A web interface for maintainers, with access control (e.g. via GitHub login)
* Support for Helm charts and multiple environments (test and production)

## Considered Options

* ArgoCD
* Script-based deployment with kubectl/Helm
* Flux

## Decision Outcome

Chosen option: "ArgoCD", because it continuously syncs the cluster with the Git repository and offers a web UI that
shows the state of every application, which fits the goal of empowering maintainers without server access.

Brutus5000's second Kubernetes approach (`Brutus5000/gitops-stack`) was already built around ArgoCD in June 2023. In the
[gitops-stack](https://github.com/FAForever/gitops-stack) repository, ArgoCD ApplicationSets were introduced from
14.09.2023 on, generating one ArgoCD application per chart directory. On 20.09.2023 p4block added ArgoCD itself as a
Helm chart to the repository ([7c8935c](https://github.com/FAForever/gitops-stack/commit/7c8935c)), so that ArgoCD
manages its own installation and is reachable via an ingress.

The resulting workflow: changes are made via pull requests against `develop`, which ArgoCD deploys to the test cluster;
verified changes are then brought to `main`, which ArgoCD deploys to production. Renovate opens pull requests for
outdated images and Helm charts. GitHub SSO for the ArgoCD UI was configured in November 2023.

### Positive Consequences

* All changes to the cluster are traceable in Git and deployed automatically
* Maintainers can release new versions by opening a pull request in gitops-stack and can inspect logs and state in the
  ArgoCD UI without SSH access
* Renovate-based update PRs integrate naturally into the workflow
* ArgoCD itself is managed via the same repository

### Negative Consequences

* Another complex component that needs to be operated and kept up to date
* Some ArgoCD behaviour is surprising, e.g. it does not remove keys from a ConfigMap that were deleted in Git
* Misconfigured pruning can delete resources; data loss safeguards had to be added (e.g. not pruning cluster apps when
  an ArgoCD application is deleted, finalizers for ZFS volumes)
* If ArgoCD or its permissions break, the cluster can hardly be managed except via direct server access (as happened
  in April 2025)
