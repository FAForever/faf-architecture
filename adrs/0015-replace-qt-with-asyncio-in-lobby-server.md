# Replace Qt (PySide) with asyncio in Lobby server

* Status: accepted
* Deciders: Sheeo
* Date: 06.02.2015

## Context and Problem Statement

* The lobby server was built on Qt via the PySide bindings (e.g. QTcpServer, QTimer for networking and timers).
* The future of the Qt framework and especially its integration with Python are unknown.
* PySide caused a few packaging issues in the past
* Python has finally its own model for handling multiple io streams: asyncio

## Decision Drivers <!-- optional -->

* Asyncio is a native part of the Python ecosystem
* Qt is rarely used for server applications

## Considered Options

* Migrate to asyncio
* Keep using Qt (PySide)

## Decision Outcome

Chosen option: "Migrate to asyncio", there is no further reasoning documented.

See also [ADR-0027](0027-rewrite-lobby-server-in-java.md) (rejected rewrite of the lobby server in Java) and [ADR-0042](0042-rewrite-replay-server-in-rust.md) (replay server rewritten in Rust).

### Positive Consequences <!-- optional -->

* (in theory) more performance

### Negative Consequences <!-- optional -->

* potentially new bugs introduced
