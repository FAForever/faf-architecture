# Introduce faf telemetry server

* Status: accepted
* Deciders: Brutus5000
* Date: 17.09.2022

## Context and Problem Statement

Players connect to each other via the ICE adapter (see [ADR-0030](0030-rewrite-ice-adapter-in-java.md)). Connectivity problems in games are hard to
analyse: each ICE adapter only knows its own view of the connections, and the only diagnostics available was a JavaFX
debug window inside the local adapter. To understand why a game has connection problems, one needs the state of all
connections of all players of that game at the same time, which was only possible by collecting logs from every
player.

In September 2022 Brutus5000 was refactoring the ICE adapter and concluded that the JavaFX debug window should be
dropped in favour of a web based UI fed via websocket.

## Decision Drivers

* Have a central view on the connection state of all players in a game, live and in one place
* Make debugging of connectivity problems possible without collecting logs from each player
* Get rid of the JavaFX based debug window in the ICE adapter

## Considered Options

* Central telemetry server that all ICE adapters report to, with a web UI
* Web based debug UI connecting only to the local ICE adapter
* Keep the local JavaFX debug window

## Decision Outcome

Chosen option: "Central telemetry server that all ICE adapters report to, with a web UI", because only a central
server can show the connection state of all peers of a game, while still also replacing the local debug window.

Brutus5000 created the [faf-telemetry-server](https://github.com/FAForever/faf-telemetry-server) repository on
17.09.2022 (Kotlin with Micronaut, web UI with Shoelace web components). ICE adapters connect via websocket and send
updates about the game, the GPGNet messages, the coturn servers and the state of each peer connection. The server
forwards this to a web UI that shows a connection matrix of all players in a game.

* The telemetry server was added to faf-stack as `ice-telemetry` subdomain on 02.10.2022
  ([faf-stack@4f1b9a1](https://github.com/FAForever/faf-stack/commit/4f1b9a1e9a7455ce8f0542a64f83d2db00c6b48e))
* The ICE adapter got the websocket debugger connecting to the telemetry server in
  [java-ice-adapter#40](https://github.com/FAForever/java-ice-adapter/pull/40), released as
  [v3.3-RC1](https://github.com/FAForever/java-ice-adapter/releases/tag/v3.3-RC1) on 18.10.2022

### Positive Consequences

* Connection problems of a game can be inspected live from a browser, for all players at once
* No more JavaFX UI code in the ICE adapter
* Foundation for further analysis of connectivity, e.g. which coturn servers are used

### Negative Consequences

* Another service to operate
* The ICE adapter depends on the telemetry server: when the server was unreachable the adapter did not connect
  ([java-ice-adapter#42](https://github.com/FAForever/java-ice-adapter/issues/42)), which needed follow-up fixes
* Players' connection data (e.g. which players play together and their connection states) is sent to a central
  server
