# Tunnel lobby server TCP traffic through websockets

* Status: accepted
* Deciders: Brutus5000
* Date: 09.10.2023

## Context and Problem Statement

The lobby server speaks a custom protocol over plain TCP (port 8001 for QDataStream, port 8002 for UTF-8 JSON). To hide
the IP of the main server (see [ADR-0052](0052-hide-faf-servers-behind-cloudflare.md)), these ports (and other TCP services like IRC and the replay server) were
exposed through a Hetzner cloud load balancer, which passed the original client IP on via the PROXY protocol. All HTTP
based services were already proxied and protected by Cloudflare.

FAF had been the target of DDoS attacks for about a year. In early October 2023 the attackers flooded the load balancer
(Hetzner sent an attack notice on 08.10.2023) and the API, which made it impossible for players to log in and play.
Options to protect raw TCP were limited:
* Cloudflare only proxies arbitrary TCP traffic with its enterprise offering (Spectrum).
* Traefik, the reverse proxy in use (see [ADR-0032](0032-switch-from-nginx-reverse-proxy-to-traefik.md)), does not offer rate limiting for TCP.

## Decision Drivers

* Get the lobby connection behind Cloudflare's DDoS protection
* Do not expose the IP of the main server
* Act fast, while the attacks were ongoing
* Avoid changes to the lobby server protocol

## Considered Options

* Tunnel the lobby TCP traffic through websockets, proxied by Cloudflare
* Run an own TCP load balancer / proxy with per-source bandwidth limiting and traffic monitoring
* Route the traffic through a community member's datacenter router for analysis and filtering
* Pay for Cloudflare Spectrum

## Decision Outcome

Chosen option: "Tunnel the lobby TCP traffic through websockets, proxied by Cloudflare", because websockets are HTTP
traffic that Cloudflare proxies in all plans.

The websocket is terminated by a small bridge that forwards the raw bytes to the lobby server, so the lobby server
itself stays unchanged:
* Brutus5000 forked [ws_bridge_rs](https://github.com/FAForever/ws_bridge_rs) (a generic TCP-over-websocket bridge
  written in Rust) on 09.10.2023, and Sheikah added handling for websocket text messages.
* `faf-ws-bridge` was added to faf-stack on 11.10.2023 and exposed via Traefik and Cloudflare as
  `wss://ws.faforever.com`.
* Sheikah switched the client to websockets in
  [downlords-faf-client#3037](https://github.com/FAForever/downlords-faf-client/pull/3037) (merged 14.10.2023). After
  the forced client update on 16.10.2023 the lobby port was removed from the load balancer.
* Askaholic added PROXY protocol support ([ws_bridge_rs#2](https://github.com/FAForever/ws_bridge_rs/pull/2)) and
  later reading the original IP from a configurable HTTP header (as set by Cloudflare), so that the lobby server sees
  the real client IP again.

With the migration to Kubernetes in May 2024 the bridge was moved to gitops-stack.

### Positive Consequences

* The lobby is only reachable through Cloudflare; the TCP lobby port is no longer exposed
* No changes to the lobby server or its protocol were needed
* The same pattern was applied to IRC (see [ADR-0063](0063-disable-tcp-based-irc-usage.md))

### Negative Consequences

* An additional component to build and operate
* Until the bridge supported the PROXY protocol, the lobby server saw only internal IPs, breaking e.g. country flags
* The extra hop complicates reconnects: a dropped websocket also drops the TCP connection to the lobby server. Client
  reconnect problems were reported in November 2023.
* Third-party clients (e.g. a C# client developed in parallel) had to switch to websockets and the new URL, and
  required an HMAC token to pass the websocket endpoint.
