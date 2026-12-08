# Introduce RabbitMQ for FAF lobby

* Status: accepted
* Deciders: Downlord, Brutus5000
* Date: 20.06.2020

## Context and Problem Statement

Several services need to know what happens in the lobby server, most importantly when a game ends and with which
result:
* The replay server waits for all peers to disconnect before it saves a replay. It could save the replay as soon as the
  game has ended if it knew about it.
* Galactic War needs game results to process the outcome of battles.
* Rating could be moved to services outside the lobby server.
* Achievement updates are a similar case.

So far the only ways to get this information were polling the database or adding direct calls between the services.

RabbitMQ was already running in faf-stack since February 2018, when Downlord added it as a dependency for the Postal
mail server and Mautic.

## Decision Drivers

* Decouple the lobby server from the services consuming its events
* Allow any number of consumers without changes to the lobby server
* Reuse infrastructure that is already deployed and operated

## Considered Options

* Broadcast lobby events via RabbitMQ
* Let consumers poll the database
* Direct calls from the lobby server to each interested service

## Decision Outcome

Chosen option: "Broadcast lobby events via RabbitMQ"

Brutus5000 proposed broadcasting game results via RabbitMQ in
[server#582](https://github.com/FAForever/server/issues/582) on 07.05.2020. The rules agreed on:
* The lobby server publishes messages to an exchange; interested services bind their own queue to it
* Messages are JSON
* A separate RabbitMQ vhost and user are used for the lobby, separated from the existing mail server usage
* Each application declares the exchanges and queues it needs itself
* The RabbitMQ port is not exposed publicly from faf-stack

The first implementation, broadcasting game results (game id, rating type, map, featured mod, sim mods, validity, teams
with outcome and players, commander kills), was implemented by cleborys and merged in
[server#586](https://github.com/FAForever/server/pull/586) on 20.06.2020.

### Positive Consequences

* New consumers (e.g. replay server, Galactic War, external rating services) can be added without touching the lobby
  server
* Foundation for further events, e.g. achievement updates

### Negative Consequences

* RabbitMQ becomes a critical dependency of the lobby server. Its operational risk was already visible in March 2020,
  when a broken RabbitMQ made the API unresponsive and thereby blocked game creation and logins.
* Local development of the lobby server requires a running RabbitMQ
