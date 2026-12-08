# Introduce FAF Icebreaker

* Status: accepted
* Deciders: Brutus5000
* Date: 28.10.2023

## Context and Problem Statement

The ICE adapter (see [ADR-0020](0020-introduce-ice-adapter.md) and [ADR-0030](0030-rewrite-ice-adapter-in-java.md)) needs STUN and TURN servers to establish connections between
players. Until 2023 FAF operated its own coturn servers and the lobby server brokered them: it handed out the list of
coturn servers with credentials to the clients.

In October 2023 FAF was hit by DDoS attacks that also targeted the coturn servers, so games with more players could
often not be started. On 27.10.2023 Brutus5000 proposed using the managed TURN provider Xirsys (see [ADR-0060](0060-introduce-xirsys-as-global-turn-server.md)). Xirsys
works with "channels" that have their own credentials and must be created via a REST API, ideally one per game, and be
deleted once the game is over. Using a single global secret instead would have opened another attack vector.

The lobby server had no way to do this: it only published game results via RabbitMQ (see [ADR-0036](0036-introduce-rabbitmq-for-faf-lobby.md)), but no events about
lobbies being opened or closed.

## Decision Drivers

* Get FAF games working again during the DDoS attacks as fast as possible
* Create and clean up short-lived, per-game TURN credentials with external providers
* Support several TURN sources (self-hosted coturn and managed providers) side by side
* Make TURN usage traceable to a FAF account to be able to act on abuse

## Considered Options

* A dedicated service that brokers ICE servers
* Extend the coturn brokering of the lobby server
* Add the brokering to the Java API

## Decision Outcome

Chosen option: "A dedicated service that brokers ICE servers"

Brutus5000 created [faf-icebreaker](https://github.com/FAForever/faf-icebreaker) in the night to 28.10.2023 as a
Kotlin/Quarkus application and deployed it on the same night to production
([gitops-stack@153cbf3](https://github.com/FAForever/gitops-stack/commit/153cbf3def)). It
* authenticates users via their OAuth access token from Ory Hydra (see [ADR-0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md)),
* creates a session per game and returns the list of ICE servers with session credentials, both for the self-hosted
  coturn servers and dynamically for Xirsys,
* cleans up expired sessions on a schedule.

The FAF client switched to loading the ICE servers from the icebreaker in
[downlords-faf-client#3043](https://github.com/FAForever/downlords-faf-client/pull/3043) (merged 04.11.2023, released
with client 2023.11.0), and the coturn brokering was removed from the lobby server in
[server#982](https://github.com/FAForever/server/pull/982) (merged 12.11.2023).

The icebreaker was extended later:
* Self-signed, long-lived session tokens (December 2023)
* Signalling: ICE candidates can be exchanged via REST POST and a server-sent events stream, routed over RabbitMQ to
  allow running multiple instances (January 2024). This is used by the newer ICE adapters (see [ADR-0054](0054-rewrite-ice-adapter-in-kotlin.md) and [ADR-0064](0064-rewrite-ice-adapter-in-go.md)).
* Selection of the closest Xirsys region based on the users geolocation (July 2024)
* Cloudflare as an additional TURN provider (November 2024, see [ADR-0061](0061-introduce-cloudflare-turn-as-global-turn-server.md))
* Dynamic whitelisting of client IPs in the Hetzner firewall in front of the self-hosted TURN servers
  ([faf-icebreaker#147](https://github.com/FAForever/faf-icebreaker/pull/147), April 2026)

### Positive Consequences

* TURN providers can be added, switched or disabled with a configuration change, without client or lobby server
  releases; this was used several times during later DDoS waves
* Credentials are bound to a user and a game
* The lobby server no longer deals with ICE servers

### Negative Consequences

* One more service to operate, with its own database and a dependency on RabbitMQ
* The icebreaker becomes critical for every multiplayer game: if it is down, no ICE servers can be fetched
* The external provider APIs were not always reliable (e.g. Xirsys error responses that were not valid JSON), which
  needed additional error handling
