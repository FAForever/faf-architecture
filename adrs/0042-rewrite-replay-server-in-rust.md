# Rewrite replay server in Rust

* Status: accepted
* Deciders: Wesmania
* Date: 14.11.2020

## Context and Problem Statement

The replay server receives the replay streams of all players of a running game, merges them into one replay, serves
live replays (with a 5 minute delay) to watchers and finally writes the replay file to disk. The current implementation
is [faf-aio-replayserver](https://github.com/FAForever/faf-aio-replayserver), written by Wesmania in Python with
asyncio.

In autumn 2020 FAF hit new player records (over 2300 concurrent users in November 2020). During peaks the replay server
reached up to 75% CPU, more than the lobby server. Being a Python asyncio application it is effectively limited to a
single CPU core, so it was considered the service most likely to hit a hard limit as the player base grows.

Rust had been discussed as a candidate language for FAF before: Askaholic had written a replay parser in Rust
([faf-replay-parser](https://gitlab.com/Askaholic/faf-replay-parser)) and suggested the replay server as the best
candidate for a rewrite, as it is small, has real performance concerns and its code was already structured in a way
that maps well to Rust.

## Decision Drivers

* Remove the single-core CPU bottleneck of the replay server
* Lower CPU (and potentially memory) usage per game
* Keep the proven architecture and merge algorithm of the Python server
* Stronger typing to catch errors at compile time
* Interest of the maintainer in Rust and tokio

## Considered Options

* Rewrite the replay server in Rust (tokio)
* Keep the Python server and run multiple instances behind some load balancing (lobby server assigns ports)
* Keep the Python server and try to speed it up (e.g. compiling it with GraalVM as a stopgap)

## Decision Outcome

Chosen option: "Rewrite the replay server in Rust (tokio)", because it removes the single-core limitation and the
maintainer of the replay server was willing to do it. Load balancing and a GraalVM build were brought up as alternatives
or stopgaps, but not pursued.

Wesmania started the rewrite on 14.11.2020 (first commit of
[faf-rust-replayserver](https://github.com/FAForever/faf-rust-replayserver)), at first in their own GitHub account. The
Rust version keeps the architecture of the Python server (connection acceptor, per-replay merging of N matching streams,
delayed live stream), but runs replays on a pool of worker threads, with each replay pinned to one thread to keep shared
state simple. It reuses Askaholic's Rust replay parser.

The first test server deployable version (0.2.1) was added to faf-stack in
[faf-stack#162](https://github.com/FAForever/faf-stack/pull/162) on 25.03.2021. A first production deployment in May 2022
lost replays due to bugs, so the Python server was switched back on temporarily. The Rust server has been used in
production since November 2022, and faf-aio-replayserver was archived in 2023.

### Positive Consequences

* The replay server can use multiple CPU cores
* Compile-time checks caught errors (e.g. wrong types in database queries) that the Python server only showed at runtime
* The server later received websocket support (0.4.0, 2025), so that replay traffic can go through DDoS protection

### Negative Consequences

* Rust is a new language in the FAF stack with very few people able to maintain it
* Long period (about two years) in which two replay server implementations existed in parallel; the switch to production
  was delayed several times and the first attempt lost replays
* Fixes and features (e.g. zstd compression, see [ADR-0044](0044-change-replay-compression-from-zip-to-zstd.md)) had to be implemented in both servers during the transition
