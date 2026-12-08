# Rewrite lobby server in Java

* Status: rejected
* Deciders: Downlord, Brutus5000
* Date: 05.01.2017

## Context and Problem Statement

After the move to the new servers at the end of 2016 the Python lobby server (see
[ADR-0015](0015-replace-qt-with-asyncio-in-lobby-server.md)) caused a series of issues (e.g. wrong or missing game
results and scores, rating issues, connectivity issues). The code involved was considered hard to understand and to
debug, and development and deployments depended on very few maintainers with little time, so fixes and releases took
long.

At the same time the Java projects (Java client, Java API, see
[ADR-0024](0024-rewrite-python-api-with-java-api.md)) showed good progress and attracted new contributors.

## Decision Drivers

* Lobby server bugs directly affect every player and were fixed slowly
* Low maintainability of the existing server code base
* Local setup of the Python server was considered cumbersome, even established contributors had trouble getting it to
  run, which drove away new contributors
* The Python server is limited to one CPU core and might become a performance bottleneck
* Reuse of the Java ecosystem and know-how already established with client and API (Spring Boot, shared code via
  faf-java-commons, see [ADR-0028](0028-introduce-faf-java-commons.md))
* New features were planned that needed server support (ICE networking, Galactic War, ladder divisions)

## Considered Options

* Rewrite the lobby server in Java (Spring Boot)
* Keep improving the Python lobby server

## Decision Outcome

Chosen option: "Rewrite the lobby server in Java (Spring Boot)"

Downlord started [faf-java-server](https://github.com/FAForever/faf-java-server) on 05.01.2017 and presented it to the
other developers on 25.01.2017 with its own `#java-server` channel. The goals were:
* Drop-in replacement: compatible with the legacy client protocol and the existing database
* Abstract the protocol so that new protocols (e.g. a websocket interface) can be added alongside the legacy one
* Easy local setup via Docker / faf-stack

Downlord listed further reasons in the project's
[readme](https://github.com/FAForever/faf-java-server/blob/develop/readme.md#why-i-made-this).

The Java server got quite far: it ran with the Python client, supported ICE networking only, implemented ladder
divisions and offered a websocket interface that was used by the Galactic War backend to launch games. Its go-live was
however coupled to ICE (Java server only supported ICE networking) and was postponed several times.

### Rejection

On 05.10.2020 Brutus5000 removed faf-java-server from faf-stack
([faf-stack#155](https://github.com/FAForever/faf-stack/issues/155)), which effectively rejected the rewrite.

Reasons:
* The Java server was essentially a one-man project by Downlord. After Downlord stepped back from FAF development in
  2019, development stalled for more than a year.
* In the meantime new developers started working on the Python server, which kept improving.
* The remaining core contributors were Java experts, but did not have the capacity to maintain yet another critical
  software component.
* Replacing a key component of the FAF infrastructure is risky: despite its bugs, the Python server was known, while
  there was little insight into the new bugs a rewrite would introduce. It could have exchanged one set of problems for
  another.
* In hindsight it was a proof of concept that would have suffered from the same monolithic structure as the Python
  server.
* Keeping it in faf-stack prevented a simple `docker-compose up -d` since it competed with the Python server for the
  same ports.

### Negative Consequences

* Features only implemented in the Java server (e.g. the websocket interface used by Galactic War) were lost and need to
  be reimplemented in the Python server
* Considerable development effort between 2017 and 2019 was split between two server implementations
