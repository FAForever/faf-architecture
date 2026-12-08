# Introduce FAF League server

* Status: accepted
* Deciders: cleborys, BlackYps
* Date: 05.07.2020

## Context and Problem Statement

FAF players only got their raw TrueSkill rating as feedback. With team matchmaking (TMM) in development in mid 2020,
the wish came up to present players a league / division system instead of (or in addition to) a bare rating number,
and to reward active play rather than just group players by rating.

The only existing "league" was the ladder league on the website. It persisted nothing: on every page visit it fetched
the raw `game_player_stats` of the whole period from the API and recomputed the league, which caused needless load. The
`league_*` and `ladder_division_*` tables in the core database were unused leftovers of earlier attempts.

BlackYps had written a concept for a league system: leagues per rating type (e.g. global, ladder1v1, TMM), seasons,
divisions and subdivisions, a league score that goes up or down by one point per rated game and gets a boost if a
player's score lags behind or runs ahead of their TrueSkill rating, and placement games before entering a division.
In June 2020 cleborys and BlackYps picked it up together and designed a matching database scheme.

## Decision Drivers

* Give players a feedback system that rewards active play and is easier to understand than TrueSkill
* Persist league state instead of recomputing it on the fly
* Keep league logic out of the lobby server
* Allow multiple leagues (one per leaderboard) without hardcoding them

## Considered Options

* Standalone league service that consumes rating events from the lobby server via RabbitMQ
* Implement leagues inside the lobby server
* Keep computing leagues on the fly in the website

## Decision Outcome

Chosen option: "Standalone league service that consumes rating events from the lobby server via RabbitMQ", because
it keeps the lobby server untouched apart from publishing its events, and RabbitMQ was being introduced for exactly
this kind of consumer (see [ADR-0036](0036-introduce-rabbitmq-for-faf-lobby.md)).

cleborys pushed the first working prototype of the Python based
[faf-league-service](https://github.com/FAForever/faf-league-service) on 05.07.2020. BlackYps added the rating logic
in [faf-league-service#1](https://github.com/FAForever/faf-league-service/pull/1). The service listens to rating update
messages published by the lobby server on RabbitMQ, computes the league scores and writes them to its own database
(see [ADR-0039](0039-split-up-monolithic-sql-database-schema.md)). On 03.09.2020 both presented the finished proposal to the developers.

The service was added to faf-stack in [faf-stack#152](https://github.com/FAForever/faf-stack/pull/152) (merged
02.12.2020). The data is exposed through the Java API
([faf-java-api#439](https://github.com/FAForever/faf-java-api/issues/439)), and the old unused league tables were
dropped from the core database ([db#274](https://github.com/FAForever/db/issues/274)). The service processed messages
in production from May 2021 on.

### Positive Consequences

* League logic can be developed and released independently of the lobby server
* The lobby server does not need to know about leagues at all
* League state is persisted, no more recomputing from the full game history

### Negative Consequences

* One more service to operate and configure in faf-stack; misconfigurations (e.g. changed environment variable names or
  RabbitMQ routing keys) kept the service from working in production for months
* At the time the core team considered the league system to have no priority on the roadmap, so review and deployment
  capacity was scarce
* Clients and website need to fetch league data via the API in addition to the rating data
