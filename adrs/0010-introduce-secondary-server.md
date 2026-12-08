# Introduce secondary server for replay vault and statistics
(This is mostly guessed with the knowledge of 2025.)

* Status: superseded
* Deciders: ZePilOt
* Date: 11.08.2013

## Context and Problem Statement

* FAF needs additional features like replay vault search, statistics (ladder, league/divisions, coop), mod vault
  search and Galactic War information. (Vault uploads stayed in the lobby server.)
* We need to put these features "somewhere"

## Decision Drivers <!-- optional -->

* Using Python the lobby server is limited to using 1 cpu core.
* Other non-core tasks should not use up this limited capacity and should be handled by a separate server with its own
  connections.

## Considered Options

* Adding features to lobby server
* Creating the "secondary server"

## Decision Outcome

Chosen option: "secondary server", there is no further reasoning documented.

Superseded by [ADR-0024](0024-rewrite-python-api-with-java-api.md).

### Positive Consequences <!-- optional -->

* Deployments do not break running FAF games.

### Negative Consequences <!-- optional -->

* More deployment overhead
* Code cluttered around
