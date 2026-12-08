# Use Github SSO for Grafana

* Status: accepted
* Deciders: Brutus5000
* Date: 19.01.2025

## Context and Problem Statement

Grafana has been FAF's dashboard for metrics (and since [ADR-0050](0050-introduce-loki-and-promtail-for-log-management.md) also logs). In the Docker Compose based faf-stack it
used local Grafana user accounts that were created manually on request. Access was invite-only, partly because too
many people opening dashboards during incidents overloaded Prometheus.

With the move to Kubernetes (see [ADR-0053](0053-switch-from-docker-compose-to-k8s.md)) a new Grafana instance was set up in the
[gitops-stack](https://github.com/FAForever/gitops-stack) monitoring stack. For months the developers had no usable
Grafana: scraping of the services did not work yet, and the old user accounts were not migrated. In January 2025 the
game team needed the lobby server metrics to evaluate a matchmaker change. Brutus5000 fixed the scraping on 14.01.2025
and then needed a way to give people access again, without having the old users or knowing their GitHub names.

## Decision Drivers

* No manual user and password management for Grafana
* Permissions should follow the existing FAF team structure
* Access is needed mostly by developers, who all have GitHub accounts and are organized in the FAForever GitHub
  organization
* ArgoCD in the same cluster already used GitHub SSO with team based access since November 2023

## Considered Options

* GitHub SSO with role mapping from GitHub teams
* FAF login via Ory Hydra (OpenID Connect, see [ADR-0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md))
* Local Grafana user accounts

## Decision Outcome

Chosen option: "GitHub SSO with role mapping from GitHub teams"

Brutus5000 configured Grafana's GitHub OAuth integration in
[gitops-stack@ac4154c](https://github.com/FAForever/gitops-stack/commit/ac4154cd81848eeed9707746cd60fe9400ef42d7) on
14.01.2025 (tested on the test cluster). Only members of the FAForever GitHub organization can sign in. Roles are mapped
from GitHub teams:
* `gitops-argocd` (the cluster administrators) become Grafana admins
* `grafana-editor-<environment>` become editors
* `grafana-viewer-<environment>` become viewers

Grafana persistence was added and a GitHub scope issue fixed shortly after. The change was rolled out to production
in the night to 19.01.2025. People asking for access in Zulip were invited to the GitHub organization and the matching
team; the old lobby server dashboards were migrated by Sheikah on 23.01.2025.

### Positive Consequences

* No passwords to manage in Grafana; access is granted and revoked via GitHub team membership
* Same login and permission concept as for ArgoCD
* Separate teams per environment allow different permissions on test and production

### Negative Consequences

* Users without a GitHub account (e.g. moderators or other non-developers) need one and must be invited to the
  FAForever GitHub organization
* Access depends on an external provider
* Existing local users and dashboards of the old Grafana had to be recreated or migrated manually
