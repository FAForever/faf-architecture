# Introduce FAF game service and rating service and move games out of the lobby server

* Status: proposed
* Deciders: Sheikah
* Date: 08.11.2026

## Context and Problem Statement

After the player service took over player state (see [ADR-0067](0067-introduce-faf-player-service.md)), the Python
lobby server still owned everything about games: hosting and joining custom and coop games, relaying the GPGNet
messages between the game clients, the `game_info` listings, recording launched and finished games, and rating them.
The matchmaker was built into the same process and created its games directly as `LadderGame` objects.

Rating was tied to games inside the process as well. When a game ended, the lobby server's `GameService` published
`success.gameResults.create` to RabbitMQ, but the lobby server's own `RatingService` did not listen to it: valid games
were handed to it directly in memory (marked in the code as a TODO until the rating service listens to the message
queue). The `RatingService` then wrote the new TrueSkill ratings, published `success.rating.update` (consumed by the
league service) and refreshed the ratings of the in-memory player objects used by the matchmaker.

Two problems came from that:

* **Only the lobby server can launch games.** Any feature that wants to start a game (the matchmaker today; tournaments,
  galactic war or other community services later) has to be written inside the lobby server, because the game objects
  and the GPGNet connections only exist there.
* **Games do not survive a restart.** All game state lives in the lobby server's memory. On shutdown the lobby server
  stops accepting games, kills the games still in the lobby and waits up to the shutdown grace period (the Kubernetes
  deployment allows an hour) for the live games to end. Games still running after that are lost, and so are their
  results. Every lobby server release has to be timed around player activity, and a crash loses every game.

The message broker (see [ADR-0066](0066-introduce-faf-message-broker.md)) and the player service showed that a feature
can be moved out of the lobby server without changing the client protocol. Games are the next and largest piece.

## Decision Drivers

* Let any trusted backend service launch games, not only the lobby server
* Let games survive a restart or crash of the service that runs them, so it can be deployed at any time
* Shrink the lobby server to matchmaking and the remaining legacy commands
* Keep the existing client and GPGNet protocol, so the change is invisible to clients and the game
* Keep rating every valid game once games leave the lobby server process
* Keep writing games, results and ratings to the FAF database in the same format, and keep the `success.gameResults.create`
  and `success.rating.update` messages, so the API, the league service and other consumers keep working

## Considered Options

* Introduce a separate game service that runs all games, offers launches to other services and restores its games
  after a restart
* Keep games in the lobby server and add an internal RabbitMQ API there for other services to launch games
* Split only the matchmaker out of the lobby server and leave games where they are

## Decision Outcome

Chosen option: "Introduce a separate game service that runs all games, offers launches to other services and restores
its games after a restart", because games are a self-contained part of the lobby server, the message broker already
routes the client `game` commands and GPGNet messages by schema, and only a service that owns the games can make them
outlive a restart. Adding a launch API to the lobby server would still tie every game to the lobby server's process and
its release cycle, and splitting out the matchmaker first would require the very launch API that the game service
provides.

Sheikah created [faf-game-service](https://github.com/FAForever/faf-game-service) on 08.11.2026, written in Java 25 with
Quarkus 4, virtual threads and SmallRye Reactive Messaging, using the same stack as the message broker and the player
service. It talks to clients and other services only through RabbitMQ and:

* Runs each game as its own state machine (initializing, lobby, live, ended) with its own ordered GPGNet executor, and
  relays the GPGNet messages between the game clients (`HostGame`, `JoinGame`, `ConnectToPeer`, ICE messages)
* Handles the client `game` commands `game_host`, `game_join` and `restore_game_session`, and registers JSON schemas
  for them with the broker, so the broker routes them and all GPGNet messages to the game service
* Tracks per player whether they are free, locked by a service, starting or playing, so a player is never in two games
  at once
* Publishes the batched `game_info` listings with the same visibility rules (friends, foes, rating ranges) as before
* Writes launched and finished games, player scores, teamkills, desyncs, coop results and mod plays to MariaDB, and
  publishes the results (`success.gameResults.create`) for rating and the achievement and event updates for the API,
  ported from the lobby server's `GameService` and `GameStatsService`
* Continues the game ids from the highest id in `game_stats`, so ids stay unique across the switch

### Launching games from other services

Games are no longer only started by players. Any trusted backend service can launch a game for a service controlled
game type over the `faf-lobby` exchange:

* **Player locks** (`player.lock.request`): a service reserves a free player for its game type, for example while they
  search for a match, so the player can't host, join or be launched into anything else. Locks expire unless renewed,
  so a service that dies can keep a player locked only briefly.
* **Game launches** (`game.launch.request`): a service asks for a game with a title, map, game options, featured mod,
  leaderboard, host and per-player team, faction and start position. Every player must be free or locked for that game
  type. The service is answered with the game id or a rejection, and is told later whether the game actually launched
  (`game.launch.success`) or which players failed to launch (`game.launch.failure`).
* Service launched games get their own validity rules, and are cancelled as soon as a player leaves before launch.

The lobby server's matchmaker is the first user: on the `external-game-service` branch of the lobby server, the ladder
service locks searching players in the game service, renews the locks while they search, and launches matched games
through a `GameServiceClient` instead of creating `LadderGame`s itself. The lobby server stops listening for GPGNet
messages and only receives the `legacy` client commands. Other services, such as a tournament or galactic war service,
can launch games the same way without any change to the lobby server.

### Surviving restarts

The game service records each open game's latest state as a snapshot in its own PostgreSQL database after every change
a restore needs, and deletes it when the game closes. On startup it restores the recorded games before it consumes any
message that touches games, players or sessions:

* Every player of a restored game starts as disconnected, and is reconnected once the broker reports their session
  again (the game service asks the broker for all active sessions on startup, like the player service)
* The game clients keep running during the restart. They don't talk to the game service directly, but through the
  broker and RabbitMQ.
* The queues for client `game` commands, GPGNet messages and launch requests are durable and shared between restarts
  (single active consumer), with a message TTL, so messages sent while the service is down reach the restored games
* Games last changed longer ago than the maximum snapshot age (10 minutes by default) are restored only to be closed,
  so their players are freed and the results of a live game are still recorded

The service therefore runs as a stateful set with a PostgreSQL database, and can be redeployed while games are being
played instead of draining them.

### Rating games in a separate rating service

Because the lobby server only rated games handed to it in memory, its `RatingService` would stop rating anything once
games move to the game service. Instead of rating inside the game service, Sheikah created
[faf-rating-service](https://github.com/FAForever/faf-rating-service) in December 2026, a stateless service on the same
Java 25 / Quarkus 4 stack. The game service only decides and records a game's outcome; the rating service turns that
outcome into ratings:

* The game service writes the finished game's validity and each player's result to MariaDB, then publishes
  `success.gameResults.create` with the game id and the leaderboard, exactly as the lobby server did
* The rating service consumes it from a durable, shared queue with a single active consumer and rates one game at a
  time, so games are rated strictly in the order they finished and two games of the same player are never rated at
  once. Games published while the rating service is down are rated when it is back.
* It ignores games that are not `VALID`, repeats the result check and marks games whose results don't decide them as
  `UNKNOWN_RESULT`, and rates the rest with TrueSkill on the game's leaderboard, starting players without a rating from
  the leaderboard's initializer chain
* After games on other leaderboards it raises a player's global rating when the game shows it is too low, as the lobby
  server did
* It writes the new ratings and journal entries to `leaderboard_rating` and `leaderboard_rating_journal`, and publishes
  one `success.rating.update` per change, so the league service keeps working unchanged. The player service picks the
  new ratings up from the database with its periodic rating poll and broadcasts them to clients.

Keeping rating out of the game service keeps the game service focused on running games, lets the rating algorithm be
changed and deployed without touching games, and finally implements the message based rating the lobby server's TODO
asked for.

### Rollout

The game service and its PostgreSQL database are added to the gitops-stack on the `game-service` branch, which also
runs the lobby server from its `external-game-service` branch. Neither is merged or deployed yet, and the rating
service has not been added to the gitops-stack yet; both services have to go live together, or finished games are not
rated. Like the player service, the lobby server keeps its own game and rating code for now; it no longer receives game
commands or GPGNet messages once the broker routes them to the game service, and is to be removed after the new
services have proven themselves.

### Positive Consequences

* Any trusted backend service can launch games through a defined RabbitMQ contract, without touching the lobby server
* Games survive restarts and crashes of the game service, so it can be deployed at any time and the long shutdown
  grace period is no longer needed for games
* The lobby server shrinks to matchmaking and the remaining legacy commands, and no longer handles the GPGNet traffic
  of every game
* Game commands are validated against the game service's schemas before they reach it
* Player locks make it explicit which service holds a player, instead of relying on state inside the lobby server
* Rating is driven by the `success.gameResults.create` message instead of an in-process call, so it can be developed
  and deployed on its own, and a rating service outage only delays ratings instead of losing them

### Negative Consequences

* The largest and most behavior-rich part of the lobby server is rewritten, so differences in edge cases (validity
  rules, results, coop, achievements) are expected at first and have to be found by comparing with the Python
  implementation
* The matchmaker now depends on a remote service: lock and launch requests can time out, and launch results arrive
  asynchronously, which makes the ladder service more complex
* Players are tracked in three places (lobby server, player service and game service), each from the broker's session
  events
* All GPGNet messages of all games now pass through the broker and RabbitMQ, which adds latency and load to the most
  frequent message type
* One more service with direct access to the MariaDB database, which has to stay compatible with the schema version
  (the service refuses to start below the minimum Flyway version), plus its own PostgreSQL database for snapshots whose
  format has to stay compatible across releases (snapshots in another format are discarded)
* Two new services instead of one, and the game service and rating service have to be rolled out together
* The result check now runs in two places (game service and rating service), which have to agree
* Ratings are no longer updated in the lobby server's memory right after a game, so the matchmaker sees a player's new
  rating only once it reloads it (for example on the next login) unless it starts listening to `success.rating.update`
* The old game and rating handling stays in the lobby server as dead code until it is removed
