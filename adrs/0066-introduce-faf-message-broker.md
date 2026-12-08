# Introduce FAF message broker as gateway between clients and backend services

* Status: accepted
* Deciders: Sheikah, Brutus5000
* Date: 11.10.2026

## Context and Problem Statement

The FAF client talked to the backend through a single long-lived connection to the Python lobby server. Since the DDoS
protection work this connection runs over websockets (see
[ADR-0058](0058-tunnel-lobby-server-tcp-traffic-through-websockets.md)). In June 2026 the lobby server started to accept
websockets itself instead of relying on the `ws_bridge_rs` sidecar
([server#1093](https://github.com/FAForever/server/pull/1093)).

The lobby server was therefore responsible for much more than the lobby: it managed the client connections,
authenticated players, and was the only way to push live events to clients. Other services had to expose data over
HTTP and rely on the client polling, or route their messages through the lobby server. In June 2026 Brutus5000 added a
RabbitMQ routing key that lets internal services hand messages to the lobby server for delivery to clients
([server#1094](https://github.com/FAForever/server/pull/1094)), building on the RabbitMQ setup of
[ADR-0036](0036-introduce-rabbitmq-for-faf-lobby.md). That still left the lobby server as the bottleneck for all
client communication.

The long-term goal is to break the lobby server apart into independent services that are easier to understand. For
that, connection handling and authentication have to move out of it.

## Decision Drivers

* Remove connection handling and authentication from the lobby server and all other backend services
* Let any backend service send messages to clients (single session, player or everyone), not only the lobby server
* Validate client messages before they reach backend services
* Prepare splitting the lobby server into smaller services without changing the client connection again
* Keep the existing client protocol, so the change is invisible to clients

## Considered Options

* Introduce a separate message broker service as gateway between clients (websockets) and backend services (RabbitMQ)
* Keep the lobby server as the only client endpoint and relay messages of other services through it
* Let each backend service offer its own client connection or HTTP polling

## Decision Outcome

Chosen option: "Introduce a separate message broker service as gateway between clients (websockets) and backend
services (RabbitMQ)", because it moves connection handling and authentication into one place and decouples the backend
services from the client connection.

Sheikah created [faf-message-broker](https://github.com/FAForever/faf-message-broker) on 11.10.2026, written in Java 25
with Quarkus and virtual threads. It:

* Accepts the client websocket connections and verifies the client's JWT against Ory Hydra (requires the `lobby` scope,
  see [ADR-0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md))
* Validates every incoming message against a JSON schema. Backend services register their schemas via RabbitMQ, and the
  broker stores them in PostgreSQL. Invalid or unknown messages are answered with a `failed_message`.
* Publishes valid client messages to RabbitMQ and delivers messages from backend services to a session, a player or all
  connected clients
* Tracks sessions and active players, sends heartbeats, and lets services that start up ask which players are online

The gitops-stack received the deployment on 19.10.2026
([gitops-stack#336](https://github.com/FAForever/gitops-stack/pull/336)). The lobby server switched to the broker on
21.10.2026 with release 1.19.0 "Message Broker" ([server#1108](https://github.com/FAForever/server/pull/1108)). It no
longer accepts websocket connections or authenticates players, and exchanges all client messages via RabbitMQ queues.
This was done as a minimally invasive change in preparation for splitting up the server.

### Positive Consequences

* Authentication and connection handling happen in one place; backend services only deal with messages
* Any trusted backend service can talk to clients in real time without going through the lobby server
* Client messages are validated against schemas before they reach a backend service
* The lobby server can be split into independent services later without changing the client connection

### Negative Consequences

* One more critical component: every lobby message now passes through the broker and RabbitMQ. Shortly after the
  switch, lobby latency went up at peak times, because every outgoing message to every session became its own
  persistent AMQP message (about 1,300 to 2,200 messages per second at about 850 sessions). The messages were made
  non-persistent ([server#1110](https://github.com/FAForever/server/pull/1110),
  [faf-message-broker#7](https://github.com/FAForever/faf-message-broker/pull/7)).
* Behavior that relied on the lobby server owning the connection broke: the lobby server can no longer close a client
  connection ([server#1113](https://github.com/FAForever/server/issues/1113)), and the client's user agent was no
  longer recorded after the login moved to the broker
* The broker needs its own PostgreSQL database for the schema registry
