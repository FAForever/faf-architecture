# Rewrite ice adapter in Kotlin

* Status: rejected
* Deciders: Brutus5000
* Date: 27.08.2023

## Context and Problem Statement

All FAF games connect their players through the Java ICE adapter
([java-ice-adapter](https://github.com/FAForever/java-ice-adapter), see [ADR-0030](0030-rewrite-ice-adapter-in-java.md)), which is built on the ice4j library.
Since early 2023 players reported more and more connection problems, most notably reconnects that did not work after a
connection loss. The root cause could not be found:
* The adapter had no central telemetry, so problems could only be analyzed from individual log files.
* The code base was hard to test: it relied on static state and was tightly coupled to the GPGNet protocol of the game
  and the RPC interface to the FAF client.
* In autumn 2023 the self-hosted coturn servers were under DDoS attacks at the same time, which made it hard to tell
  adapter issues apart from infrastructure issues.

## Decision Drivers

* Connectivity issues directly affect every multiplayer game
* Testability (unit and integration tests) to be able to reproduce connection issues
* Avoid race conditions in the heavily multi-threaded connection handling
* Stay compatible with the existing protocol between FAF client, game and ICE adapter

## Considered Options

* Rewrite the ICE adapter in Kotlin (on the JVM, still using ice4j)
* Keep improving the Java ICE adapter
* Replace the ICE adapter with one based on a different ICE library

## Decision Outcome

Chosen option: "Keep improving the Java ICE adapter" for production and later "Replace the ICE adapter with one based
on a different ICE library" (see [ADR-0064](0064-rewrite-ice-adapter-in-go.md))

Brutus5000 started [kotlin-ice-adapter](https://github.com/FAForever/kotlin-ice-adapter) on 27.08.2023 as a structural
rewrite of the Java adapter. It kept the protocol and ice4j, but focused on
* a component-oriented architecture with strict boundaries,
* testability with unit and integration tests,
* safety from race conditions through synchronization, null-safety and immutability.

What was achieved:
* On 05.09.2023 an integration test confirmed connectivity between two local adapter instances.
* In November 2023 it connected real games, but still lacked reconnects and telemetry.
* In January 2024 the plan was to exchange ICE candidates via the new faf-icebreaker (see [ADR-0059](0059-introduce-faf-icebreaker.md)) instead of via the
  lobby server. hieberr contributed telemetry support
  ([kotlin-ice-adapter#14](https://github.com/FAForever/kotlin-ice-adapter/pull/14),
  [kotlin-ice-adapter#16](https://github.com/FAForever/kotlin-ice-adapter/pull/16)), and the FAF client was adapted to
  start it with an access token and the icebreaker
  ([downlords-faf-client#3174](https://github.com/FAForever/downlords-faf-client/pull/3174), 18.05.2024).

The rewrite never replaced the Java adapter in production. The last feature work on the `feature/icebreaker-sessions`
branch happened in April 2024.

### Rejection

On 03.03.2025 Brutus5000 added a deprecation notice to the repository and pointed to
[faf-pioneer](https://github.com/FAForever/faf-pioneer), the new Go adapter (see [ADR-0064](0064-rewrite-ice-adapter-in-go.md)).

Reasons:
* The rewrite kept ice4j and therefore its limitations. During the analysis of the reconnect issues ice4j turned out to
  drop candidates after failed connection attempts and could not easily be restarted without changing ports. While the
  coturn servers were under DDoS, ice4j silently lacked the server-reflexive candidates. Both Xirsys and Cloudflare TURN
  did not work as expected with the ice4j-based adapter (see [ADR-0060](0060-introduce-xirsys-as-global-turn-server.md) and [ADR-0061](0061-introduce-cloudflare-turn-as-global-turn-server.md)).
* Reliable integration tests needed mocks for game and client that play through the whole connection process on both
  sides. This turned out to be a project of its own (started in February 2024) and stalled the rewrite.
* Reconnect handling remained unsolved: in tests in June 2024, keeping the connection after unplugging the network cable
  and recovering after switching networks (e.g. from mobile to DSL) required conflicting behaviour.
* ice4j is mainly maintained as a support library for Jitsi, while Pion is actively developed beyond that.

### Negative Consequences

* Considerable development effort between August 2023 and April 2024 went into a rewrite that never reached production
* Meanwhile the Java ICE adapter received less attention, although its issues persisted
