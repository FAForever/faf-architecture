# Introduce FAF player service and move player state communication out of the lobby server

* Status: accepted
* Deciders: Sheikah
* Date: 24.10.2026

## Context and Problem Statement

With the introduction of the FAF message broker (see [ADR-0066](0066-introduce-faf-message-broker.md)) the lobby server
no longer handles client connections or authentication. It still owned everything about players, though: on top of
lobby, game and matchmaking logic it tracked which players were online, sent the `welcome` and `social` messages on
login, broadcast `player_info` updates (ratings, avatar, clan, country) to all clients, sent the `ping` heartbeat, and
handled the `social_add`/`social_remove`, `avatar` and `admin` commands.

Player state is independent of games and matchmaking, and it is the part of the lobby server that every client sees
all the time. The goal of the message broker was to split the lobby server into smaller services without touching the
client connection again; player state communication is the first piece to move.

## Decision Drivers

* Shrink the lobby server feature service to only games and matchmaking
* Use the message broker's routing so that client commands reach the service that owns them
* Keep the existing client protocol, so the change is invisible to clients
* Allow switching back to the lobby server's player handling if the new service misbehaves

## Considered Options

* Introduce a separate player service that tracks player state and talks to clients through the message broker
* Keep player state in the lobby server and split it later together with other parts

## Decision Outcome

Chosen option: "Introduce a separate player service that tracks player state and talks to clients through the message
broker", because the message broker made it possible to move the feature without any client change, and player state is
a self-contained part of the lobby server.

Sheikah created [faf-player-service](https://github.com/FAForever/faf-player-service) on 24.10.2026, written in Java 25
with Quarkus, virtual threads and SmallRye Reactive Messaging, using the same stack as the message broker. It:

* Tracks online players and their sessions from the broker's session events (`new`, `existing`, `gone`), and asks the
  broker for all active sessions on startup
* Sends the `welcome`, `social` (friends, foes and autojoin chat channels) and initial `player_info` messages to new
  sessions
* Loads ratings from MariaDB on login, polls for rating changes every minute and broadcasts changed players as one
  batched `player_info` message every second
* Resolves the player's country from the IP address with the MaxMind GeoLite2 database
* Handles the `social_add`/`social_remove`, `avatar` and `admin` (`broadcast`, `closelobby`, `closeFA`) commands
* Registers JSON schemas for its messages with the broker, so the broker routes these commands to the player service
  instead of the lobby server (which receives the remaining `legacy` commands)

The gitops-stack received the deployment on 25.10.2026
([gitops-stack#339](https://github.com/FAForever/gitops-stack/pull/339)), which also set `TRACK_PLAYER_STATE: false` for
the lobby server. The lobby server got that switch with release 1.19.2 on 31.10.2026
([server#1111](https://github.com/FAForever/server/pull/1111),
[server#1112](https://github.com/FAForever/server/pull/1112)). With it disabled, the lobby server no longer sends the
welcome messages, `player_info` broadcasts or `ping`. Its handlers for the moved commands are still in the code but no
longer receive messages. The switch was kept so the lobby server can take over again; the code is to be removed once
the player service has proven itself.

### Positive Consequences

* The lobby server no longer sends player state, which removes a large part of its outbound traffic
* Player state can be developed, deployed and scaled without touching the lobby server
* Moved commands are validated against the player service's schemas before they reach it
* Shows that the message broker allows splitting the lobby server without client changes

### Negative Consequences

* Behavior that was implicitly tied to the old login flow broke at first: with tracking disabled the lobby server also
  stopped sending the game list on connection, fixed in release 1.19.3 on 01.11.2026. Message formats needed fixes in the
  first weeks as well (e.g. the `social` message and the default `#aeolus` channel,
  [faf-player-service#7](https://github.com/FAForever/faf-player-service/pull/7)).
* Players are now tracked twice: the lobby server still keeps its own player objects for games and matchmaking, and
  still loads friends and foes on login for game visibility and foe checks. Social changes made through the player
  service only reach the lobby server on the next login.
* The old player handling stays in the lobby server as dead code until it is removed
* One more service with direct access to the MariaDB database, which has to stay compatible with the schema version
  (the service refuses to start below the minimum Flyway version)
* The GeoLite2 database has to be provided to the service and kept up to date
