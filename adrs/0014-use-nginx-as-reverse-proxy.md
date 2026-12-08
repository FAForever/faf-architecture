# Use Nginx as reverse proxy

* Status: superseded
* Deciders: Sheeo
* Date: 11.01.2015

## Context and Problem Statement

* In order to have a single entrypoint for http-based applications using the same default port a reverse proxy is required

## Decision Drivers <!-- optional -->

* The existing Apache web server had memory troubles
* FAF wants to use subdomains for its different services

## Considered Options

* Nginx
* Apache (keep the existing web server)
* Varnish (discussed as a cache in front of the services on 28.03.2015)

## Decision Outcome

Chosen option: "Nginx", there is no further reasoning documented.

Sheeo proposed switching from Apache to nginx on 11.01.2015 and deployed it on 20.01.2015, first as a frontend in front
of Apache during the transition. Varnish was not introduced, as it would have had to sit behind nginx; nginx caching was
preferred. With the move to Docker (see [ADR-0019](0019-use-docker-and-docker-compose.md)) on 31.01.2016 the setup changed to the jwilder/nginx-proxy container.
HTTPS with Let's Encrypt certificates followed from November 2016; from October 2017 the certificates were created and
renewed by a separate Let's Encrypt companion container.

Superseded by [ADR-0032](0032-switch-from-nginx-reverse-proxy-to-traefik.md).

### Positive Consequences <!-- optional -->

* Together with the Let's Encrypt companion container, certificates were created and renewed automatically

### Negative Consequences <!-- optional -->

* None
