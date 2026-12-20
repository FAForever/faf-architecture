# Rules for hosting services on FAF infrastructure

_Last update: 20.12.2026_

This document lists the rules a service has to follow before it runs on the FAF servers. They apply to new
services and should be applied when existing services are touched. The general development guidelines in the
[architecture manifesto](MANIFESTO.md) apply as well.

## Core and community-managed services

FAF hosts two kinds of services in the same Kubernetes cluster and the same [gitops-stack][gitops-stack]:

* **Core services** are required to run FAF (e.g. lobby server, API, user service, Ory Hydra, replay server).
  They are maintained by the FAF developers, and other services depend on their APIs.
* **Community-managed services** add something to FAF but are not required to play (e.g. tournaments,
  FAF Daily). They are maintained by their authors, and FAF provides the hosting.

Unless stated otherwise, all rules apply to both.

## What "official" means

A service is official if FAF hosts it. Only official services get:

* a `faforever.com` subdomain (and `faforever.xyz` on the test cluster),
* links from official FAF projects (client, website, forum, wiki), and
* binaries distributed via the FAF CDN.

Community projects may run on their own infrastructure and still use FAF login and the FAF API. They are then
unofficial: FAF neither links to them nor lends them a FAF domain. Past external tools disappeared, broke or
changed their behaviour without control by FAF, and linking them would make them official in all but name.
If you want to be official, let FAF host you.

Static frontends without a backend do not need the cluster. Host them on GitHub Pages with a custom domain.

## Rules for every hosted service

### Ownership and maintenance

1. If it's a custom developed app, **the source code has to live in the [FAForever GitHub organisation](https://github.com/FAForever).** Transfer
   your repository to the organisation; you keep admin rights. FAF does not fork or copy projects. 3rd party tools (e.g. Wordpress, WikiJS can be pulled from official sources)
2. **Every service has a named maintainer.** The maintainer remains responsible after the first deployment:
   updates, bug fixes and keeping it running. A service nobody looks after will break, and FAF will not
   maintain it for you.
3. **The maintainer keeps the service up to date on security patches.** Running in a container does not make
   an outdated service safe. We recommend tools like [Renovate](https://docs.renovatebot.com/) to keep
   dependencies and base images current. If a service goes stale and the maintainer does not react, it may be
   removed entirely to protect the security of all FAF services.
4. **The repository has a readme** that explains what the service does, how to build it and how to configure it.
5. **Third-party software must be free software** and self-hostable (see the buy-or-make criteria in the
   [manifesto](MANIFESTO.md#buy-or-make-decisions)).

### Build and release

6. **Every service is a container image.** The only way to deploy software on FAF is a container.
7. **Images are built by GitHub Actions and pushed to Docker Hub** under the FAForever organisation.
8. **Use release tags or branch tags, never `latest`.** Which one depends on the kind of service, see
   [Releases and compatibility](#releases-and-compatibility).

### Deployment

9. **Everything is deployed via the [gitops-stack][gitops-stack].** Each service is a Helm chart under `apps/`
   with per-environment values. ArgoCD keeps the clusters in sync with the repository.
10. **All changes go through pull requests.** This applies to defining the app, changing config or - if using tagged images - changing the version. Open them against `develop`, verify on the test cluster
   (`faforever.xyz`), then promote to `main` (production). See the gitops-stack readme for the process. (Deployments against stable branches do not fall under this rule.)
11. **Maintainers get no SSH or root access to the servers.** Updates and configuration changes are done via
    pull requests to the gitops-stack. This keeps the real configuration visible and the GDPR-protected data
    safe, while letting more people help.
12. **Secrets are stored in [Infisical](../adrs/0055-use-infisical-as-secret-manager.md)**, never in a
    repository. Use the `infisical-secret` chart from `common/`. Infisical is managed by the DevOps team:
    contact them when you need a secret added or changed.

### Runtime

13. **Define resource requests and limits.** One service must not be able to take down the server.
14. **Provide a health check** so that Kubernetes can restart a broken service.
15. **Log to stdout/stderr.** Logs are collected centrally (see
    [ADR-0050](../adrs/0050-introduce-loki-and-promtail-for-log-management.md)).

### Data and integration

16. **Use the persistence FAF provides** instead of running your own database server: a volume, an SQLite file,
    or a database or schema in the shared MariaDB or PostgreSQL. Tell us what you store and how much.
17. **Do not write to tables owned by another service.** Each table has one writer and many readers.
    New features get their own schema instead of extending the core schema.
18. **Do not put non-core logic into core services.** Build a separate service, consume events from RabbitMQ
    and use the FAF API. Then your release cycle is independent of the core services.
19. **Use FAF login.** Services with user accounts use OAuth2/OIDC via [Ory Hydra](
    ../adrs/0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md) instead of their own user
    management. OAuth clients are registered via a pull request to the gitops-stack.
20. **Bots use FAF accounts.** IRC bots authenticate with SASL like every other IRC user.

## Releases and compatibility

Core and community-managed services differ in how they are released and who takes care of compatibility.

### Core services

* **Core services follow a strict versioning scheme.** Releases are built from git tags, and the gitops-stack
  pins exact versions. Changes that span several core services are released together in a coordinated
  deployment.
* **Core services keep their APIs backwards compatible** as described in the
  [manifesto](MANIFESTO.md#api-design-and-backwards-compatibility).
* **Compatibility is only guaranteed between core services.** When core services change, community-managed
  services are usually not taken into account.

### Community-managed services

* **Community-managed services may deploy continuously.** They can track a single branch (e.g. `main` for
  production and `develop` for test) and get updated automatically when a new image is pushed. They do not
  need to take part in coordinated releases. This can be achieved by overriding a docker tag such a `main` in the Docker registry. Our cluster will automatically pull it. You can also have auto-deploy to the test server, but pinned images for production.
* **The maintainer is responsible for compatibility.** In return for this independence, the maintainer has to
  keep the service working with the current core services and make sure it does not break other features.

## Process for a new service

1. Ask in the `#development` channel on Zulip. Explain what the service does, what it needs (database,
   storage, login, domain) and who maintains it. The DevOps team decides whether FAF hosts it.
2. Transfer the repository to the FAForever organisation.
3. Set up the GitHub Actions workflow that builds and pushes the image. The DevOps team provides the Docker Hub
   credentials.
4. Open a pull request against `develop` in the gitops-stack with the Helm chart for the service. Request
   OAuth clients, databases and secrets as needed.
5. Verify the service on the test cluster, then it gets promoted to production.

[gitops-stack]: https://github.com/FAForever/gitops-stack
