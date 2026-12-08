# Replace API as identity server with Ory Hydra and FAF User Service

* Status: accepted
* Deciders: Brutus5000
* Date: 03.06.2021

## Context and Problem Statement

Since 2016 the Java API acted as the OAuth 2.0 identity server of FAF (see [ADR-0023](0023-introduce-oauth-login-for-clients-with-api-as-identity-server.md)). It was built on the Spring
Security OAuth library, which had been deprecated for years and was no longer maintained. Its successor in the Spring
ecosystem only covers OAuth clients and resource servers, but not an authorization server. Extending or fixing the
existing custom solution (e.g. for token lifetimes, refresh tokens or token revocation) was considered risky, as
security code should not be tinkered with by non-experts.

At the same time more and more applications needed a FAF login: the client (which so far still sent username and
password to the lobby server), the lobby server, the website, the forum and other web apps.

## Decision Drivers

* Get rid of an unmaintained, deprecated security library
* Use standardized, widely used software for security-critical OAuth 2.0 / OpenID Connect flows instead of a custom
  solution
* Keep FAF's existing user data, login rules and bans in the FAF database
* Full control over the look and texts of the login and consent pages
* One login for all FAF applications, including the lobby server

## Considered Options

* Ory Hydra as OAuth 2.0 / OpenID Connect server with a custom login and consent app (FAF User Service)
* Keycloak
* Keep and extend the OAuth authorization server in the Java API

## Decision Outcome

Chosen option: "Ory Hydra as OAuth 2.0 / OpenID Connect server with a custom login and consent app (FAF User Service)",
because Hydra only implements the OAuth 2.0 / OIDC protocol and delegates login and consent to an external app. This
way FAF can keep its user database and implement the login against it, while relying on widely used software for the
token handling. If Hydra does not support a feature, FAF does not get it, rather than building a custom solution again.

Keycloak was evaluated and rejected: it is a heavy enterprise application, templating its web views is difficult, and
using it with the existing FAF database would require developing a "user federation" plugin within its application
server. Using it as the full identity provider would move registration and account management into Keycloak, which
did not fit FAF's needs (e.g. mandatory fields like first and last name, no events for username changes).

Brutus5000 started the [faf-user-service](https://github.com/FAForever/faf-user-service) (Kotlin, Spring Boot) in
December 2020 as login and consent backend for Hydra. It checks credentials against the FAF database, checks for
global bans, throttles failed login attempts and adds the user's roles to the access and id tokens. Hydra and the user
service were added to faf-stack in January 2021
([faf-stack@4155834](https://github.com/FAForever/faf-stack/commit/415583485c2053bac5860fcd23662e48483136b6)).

Migration path, as a big-bang switch was not possible:
* The API accepted Hydra tokens in parallel to its own legacy tokens
  ([faf-java-api#434](https://github.com/FAForever/faf-java-api/issues/434), merged 19.02.2021)
* The lobby server got token-based login
  ([server#784](https://github.com/FAForever/server/pull/784), merged 12.06.2021)
* The client switched to the Hydra authorization flow
  ([downlords-faf-client#2175](https://github.com/FAForever/downlords-faf-client/pull/2175), merged 08.07.2021);
  other apps such as the forum followed
* The API stopped being an OAuth authorization server and became a pure resource server
  ([faf-java-api#545](https://github.com/FAForever/faf-java-api/pull/545), merged 22.01.2022)

On 03.06.2021 [faf-user-service 1.0.0](https://github.com/FAForever/faf-user-service/releases/tag/1.0.0) was released
and deployed together with Ory Hydra v1.10.2 to production.

### Positive Consequences

* Security-critical OAuth 2.0 / OIDC handling is done by a maintained, widely used product
* Standard OpenID Connect allows any application (website, forum, wiki, IRC, external tools) to use the FAF login
* Login and consent pages are under FAF's control and match the FAF design
* Token revocation is supported by Hydra
* The lobby server no longer needs to handle passwords

### Negative Consequences

* Two more services to deploy and operate, both critical for every login
* Features not supported by Hydra are not available, e.g. renewing refresh tokens for a persistent "remember me" in
  the client required extra handling
* Hydra's token tables grow large in the database and need cleanup
* Users now log in through a web view in the client, which changed the familiar login experience
