# Introduce OAuth login for clients with API as identity server

* Status: superseded
* Deciders: Downlord, Brutus5000
* Date: 20.12.2016

## Context and Problem Statement

The FAF client so far used the lobby server protocol for authentication. This does not scale for (web-)apps outside the client and also hinders adding personalized features / authorization features to the API.

The Python API (see [ADR-0017](0017-introduce-python-based-api.md)) already acted as an OAuth 2.0 provider since 10.04.2015; the website and the voting app
(see [ADR-0022](0022-introduce-voting-app-using-python.md)) used it in November 2016. With the move to the Java API (see [ADR-0024](0024-rewrite-python-api-with-java-api.md)) the question was where the
identity server should live in the future.

Therefore we want to use the OAuth 2.0 security standard for the api login of the clients as well, with the identity
server built into the Java API.

## Decision Drivers <!-- optional -->

* Spring Framework used in the Java-API supports a built-in OAuth 2 compliant identity server almost out-of-the-box.
* External tools add additional complexity and limitations (e.g. username change)

## Considered Options

* Add OAuth identity server to the (Java) API
* Keep the OAuth provider in the Python API
* Add additional service like Keycloak

## Decision Outcome

Chosen option: "Add OAuth identity server to the (Java) API"

The OAuth requirements were collected on 20.12.2016, and the first prototype of the Java API already contained OAuth
(via Spring Security OAuth2) on 23.12.2016.

Superseded by [ADR-0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md).

### Positive Consequences <!-- optional -->

* Other tools could use the FAF login via OAuth as well
* OAuth login is well-documented and libraries are available for all languages

### Negative Consequences <!-- optional -->

* For a while we have 2 authentication services, as the lobby authentication still remains