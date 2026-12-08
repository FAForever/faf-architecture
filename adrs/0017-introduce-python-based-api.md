# Introduce Python based API

* Status: superseded
* Deciders: Sheeo, Eximius
* Date: 01.04.2015

## Context and Problem Statement

* All interaction with the FAF client was either via embedded PHP pages (e.g. map vault and mod vault) with special JS logic for the client or custom TCP protocol to the lobby or secondary server.
* The web API best practices have improved and got simpler with e.g. REST and OAuth 

## Decision Drivers <!-- optional -->

* We want to provide more features to the client
* Web development is faster and easier to deploy via a separate API
* We want to deprecate the PHP code as it was unsafe (unsafe ways to check for user login data etc.)

## Considered Options

* Add new application using Python with Django
* Add new application using Python with flask
* Add more php code
* Extend lobby server tcp protocol

## Decision Outcome

Chosen option: "Add new application using Python with flask"

Django was planned first (31.03.2015). On 01.04.2015 the developers went with flask instead, as Eximius had already
written code with flask and it was considered more lightweight and flexible.

Superseded by [ADR-0024](0024-rewrite-python-api-with-java-api.md).

### Positive Consequences <!-- optional -->

* faster development due to using standard libraries and tooling

### Negative Consequences <!-- optional -->

* additional architectural complexity for a transitioning period (until e.g. all PHP code is removed)
