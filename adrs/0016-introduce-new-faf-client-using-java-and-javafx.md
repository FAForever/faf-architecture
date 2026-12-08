# Introduce new FAF client using Java and JavaFX

* Status: accepted
* Deciders: Downlord, Brutus5000
* Date: 26.03.2015

## Context and Problem Statement

The FAF client was written in Python with PyQt (see [ADR-0002](0002-client-using-python-with-pyqt.md)). In early 2015, after FAF was open sourced, the codebase
had a reputation for poor code quality, the UI looked dated and was hard to change, and only a handful of developers
were working on the whole stack (lobby server, client, patcher). The few contributors were busy fixing the server,
so client work had low priority.

Downlord, an experienced Java developer, considered it more efficient to rewrite the client than to improve the Python
one, and started a new client in Java on 26.03.2015 in a private repository (`micheljung/faf-java-client`, today
[downlords-faf-client](https://github.com/FAForever/downlords-faf-client)). Within a few days it could connect to the
legacy FAF server and to IRC.

## Decision Drivers

* Maintainability of a growing codebase: static typing, mature tooling and IDE support
* A modern, more flexible UI
* Skills of the developer willing to do the work
* Limited developer capacity: a second client splits the few available contributors

## Considered Options

* Write a new client in Java with JavaFX
* Keep improving the existing Python/PyQt client

## Decision Outcome

Chosen option: "Write a new client in Java with JavaFX", because Downlord was willing to build and maintain it, and
saw static typing and the Java ecosystem as better suited for a large, multi-person project than Python. JavaFX 8 was
chosen for the UI, mainly for its FXML-based views and its property/binding concept.

The decision was not uncontested. When it came up in Slack (03.2015 and again 06.2015), Sheeo and ckitching argued
that FAF lacked the manpower for a rewrite and that two competing clients would split development effort, and that
salvaging the Python client was the smaller task. Visionik, the project owner at the time, considered a new JavaFX
client a valid way to improve FAF and in 11.2016 expected the Python client to be done once the Java client reached
feature parity.

The Java client was developed as an alternative ("Downlord's FAF client") next to the Python client:
* First alpha release [v0.4-alpha](https://github.com/FAForever/downlords-faf-client/releases/tag/v0.4-alpha) on
  22.06.2015
* Offered on the website download page next to the Python client since 11.12.2016, with the Python client still being
  the recommended one
* Promoted from alpha to beta on the website in 05.2018 ([website#138](https://github.com/FAForever/website/issues/138))

Over time new features were only implemented in the Java client, most importantly the usage of the Java API (see
[ADR-0024](0024-rewrite-python-api-with-java-api.md)) with OAuth login (see [ADR-0023](0023-introduce-oauth-login-for-clients-with-api-as-identity-server.md)), while the Python client still relied on legacy services (legacy updater,
legacy secondary server) and had no active maintainer anymore.

On 02.01.2019 the DevOps councilors (Downlord and Brutus5000) decided, as discussed in the previous developer
conference, to make the Java client the official FAF client. A three-month transition phase followed in which the
Python client was still downloadable as "legacy client". Rackover replaced the download with a direct link to the
latest Java client release in [website#180](https://github.com/FAForever/website/pull/180) (03.01.2019) and removed the
remaining legacy client link on 20.04.2019. Version 1.0.0 of the Java client was released on 16.10.2019.

With this the Java client replaced the Python client (see [ADR-0002](0002-client-using-python-with-pyqt.md)). The
Python client lives on as a community-maintained alternative client (e.g. migrated to PyQt6 in
[client#1135](https://github.com/FAForever/client/pull/1135) in 2024, with regular releases in 2025/2026).

### Positive Consequences

* A client with a modern UI and a codebase that attracted new Java developers (e.g. for the moderator client, the Java
  API and the Java ICE adapter, see [ADR-0030](0030-rewrite-ice-adapter-in-java.md))
* New backend features (Java API, OAuth, new update mechanisms) could be rolled out without waiting for the Python
  client
* Legacy services only needed by the Python client could be shut down later (e.g. [ADR-0040](0040-replace-faf-legacy-updater-with-api-deployment-features.md))

### Negative Consequences

* For almost four years FAF maintained two clients in parallel, splitting the already small development capacity and
  causing long discussions about which client to recommend
* For a long time the Java client depended on very few contributors (mainly Downlord)
* Every protocol change in the lobby server still has to consider the community-maintained Python client
