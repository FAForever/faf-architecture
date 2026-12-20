# FAF architecture

This repository documents the software architecture of the [FAForever](https://www.faforever.com) project:
how the server-side services and the FAF client fit together, which rules guide their development and why
things are the way they are.

## Contents

* [**Architecture manifesto**](architecture/MANIFESTO.md): the guidelines and rules for software development at FAF
  (architecture, technology choices, buy-or-make decisions, API design, testing, releases, naming).
* [**Service hosting rules**](architecture/SERVICE-HOSTING.md): what a core or community-managed service needs before it
  can run on FAF infrastructure, and how to get it deployed.
* [**System landscape**](architecture/README.md): an overview of the current FAF landscape from several views
  (services, shared infrastructure, scenarios, deployment).
* [**Architecture decision records (ADRs)**](adrs/README.md): the history of architecture decisions,
  from the first lobby in 2011 to today, with context, options and consequences.

## Area of application

This repository refers exclusively to the server-side services and the FAF client.
The development of the base game as well as maps and mods are explicitly excluded.
