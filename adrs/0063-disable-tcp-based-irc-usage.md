# Disable tcp based IRC usage (websocket only)

* Status: accepted
* Deciders: Brutus5000
* Date: 20.02.2025

## Context and Problem Statement

The FAF lobby chat is IRC (see [ADR-0009](0009-use-unrealircd-and-anope-for-lobby-chat.md), replaced by Ergochat in [ADR-0057](0057-switch-from-unrealircd-anope-to-ergochat.md)). IRC was reachable on the plain TCP ports
6667 (plaintext) and 6697 (TLS), exposed through a load balancer. During the DDoS attacks in October 2023 the lobby
connection was moved behind Cloudflare by tunneling it through websockets (see [ADR-0058](0058-tunnel-lobby-server-tcp-traffic-through-websockets.md)). IRC stayed on TCP, because the
IRC library of the FAF client (Kitteh IRC client) did not support websockets, although Ergochat does. This left the IRC
TCP ports as an attack surface that Cloudflare does not protect.

## Decision Drivers

* Get all public FAF services behind Cloudflare's DDoS protection
* Do not expose server IPs via raw TCP ports
* Ergochat supports websocket listeners natively

## Considered Options

* Use websockets only for IRC and close the TCP ports
* Keep the TCP ports open behind a (self-managed) load balancer
* Use websockets for the FAF client, but keep the TCP ports for external IRC clients and bots

## Decision Outcome

Chosen option: "Use websockets only for IRC and close the TCP ports"

The change happened in steps:
* On 15.01.2024 Sheikah added a websocket port to Ergochat in faf-stack, and added a websocket transport for the Kitteh
  IRC library to the client in
  [downlords-faf-client#3116](https://github.com/FAForever/downlords-faf-client/pull/3116) (merged 16.01.2024). From
  then on the FAF client connected to IRC via websocket through Cloudflare.
* The TCP ports remained available for bots and users of other IRC clients, also after the move to Kubernetes in May
  2024.
* On 20.02.2025, following another round of DDoS attacks, Brutus5000 permanently closed the remaining IRC TCP ports 6667
  and 6697 on the load balancer. Bots have to use the web IRC port 8097 with SASL authentication; the only exception are
  bots hosted on FAF servers. The unused TCP routes were removed from gitops-stack on 04.04.2025.

### Positive Consequences

* No public raw TCP port is left for IRC; all chat traffic goes through Cloudflare

### Negative Consequences

* Standard IRC clients, which usually only support TCP, can no longer connect. Some community members and moderators
  used them in addition to the FAF client.
* Bots need websocket support. QAI was switched to connect via websocket in
  [faf-qai#152](https://github.com/FAForever/faf-qai/pull/152).
