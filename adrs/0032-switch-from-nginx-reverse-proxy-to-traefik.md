# Switch from Nginx reverse proxy to Traefik

* Status: accepted
* Deciders: Brutus5000
* Date: 22.07.2019

## Context and Problem Statement

All FAF web services in faf-stack are exposed via an Nginx reverse proxy (see [ADR-0014](0014-use-nginx-as-reverse-proxy.md)) using the
jwilder/nginx-proxy + Let's Encrypt companion combination. This setup was outdated (old Nginx version), the
nginx-proxy project was hardly maintained anymore, and the configuration was poorly understood by the remaining
admins. Changing it was considered risky, and manual tweaks inside the container did not survive a container
recreation.

## Decision Drivers

* Replace an outdated and barely maintained component
* Configuration that is easy to understand and lives next to the service it belongs to
* Dynamic configuration without restarting the proxy (e.g. ad-hoc blacklisting)
* Ability to protect internal tools (e.g. Prometheus, proxy dashboard) with basic auth

## Considered Options

* Keep and update the jwilder/nginx-proxy setup
* Switch to Traefik

## Decision Outcome

Chosen option: "Switch to Traefik", because it covers all decision drivers out of the box and natively integrates with
Docker.

The migration was done in [faf-stack#94](https://github.com/FAForever/faf-stack/pull/94) (Traefik 1.7), tested on the
test server and rolled out to production on 27.07.2019.

### Positive Consequences

* Routing of a service is declared via labels on the service in `docker-compose.yml` instead of in its env file
* Dynamic settings for the reverse proxy
* Secured dashboard to inspect the reverse proxy setup
* Path towards TCP routing and TLS termination for non-HTTP services with Traefik 2.0, which was done in
  [faf-stack#126](https://github.com/FAForever/faf-stack/pull/126) (January 2020)

### Negative Consequences

* Initial migration issues in production (Docker network detection, routes for services with undocumented legacy
  configuration such as the unit database)
* Traefik becomes an additional required container for running faf-stack locally
