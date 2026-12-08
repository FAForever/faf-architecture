# Rewrite ice adapter in Go

* Status: accepted
* Deciders: Brutus5000
* Date: 25.02.2025

## Context and Problem Statement

The Java ICE adapter (see [ADR-0030](0030-rewrite-ice-adapter-in-java.md)) and its Kotlin rewrite (see [ADR-0054](0054-rewrite-ice-adapter-in-kotlin.md)) are both built on ice4j. Several problems
were traced back to it:
* Reconnects after connection losses often failed, and ice4j eliminated candidates after failed connection attempts.
* While the coturn servers were under DDoS, ice4j silently lacked the server-reflexive candidates instead of reporting
  an error.
* With the managed TURN providers Xirsys and Cloudflare (see [ADR-0060](0060-introduce-xirsys-as-global-turn-server.md) and [ADR-0061](0061-introduce-cloudflare-turn-as-global-turn-server.md)) the ratio of TURN to STUN sessions
  was far below normal, and Cloudflare reported unexplainably high traffic.

In February 2025 FAF was hit by another DDoS wave that overloaded the self-hosted coturn servers. Protecting
self-hosted coturn servers against DDoS was not considered possible, so FAF needed an ICE adapter that works well with
third-party TURN services.

[Pion](https://github.com/pion) is a widely used, actively developed WebRTC and ICE implementation written in Go. It is
regarded as the most complete one, while implementations for other languages were considered incomplete.

## Decision Drivers

* Reliable connection establishment and reconnects
* Compatibility with managed TURN providers to get independent of self-hosted, attackable coturn servers
* An actively maintained ICE library
* Testability and logs that allow to analyze connection problems remotely

## Considered Options

* Rewrite the ICE adapter in Go based on Pion
* Continue the Kotlin rewrite on ice4j
* Keep the Java ICE adapter on ice4j

## Decision Outcome

Chosen option: "Rewrite the ICE adapter in Go based on Pion"

The choice of Go was a consequence of choosing Pion, not a preference for the language. Brutus5000 created
[faf-pioneer](https://github.com/FAForever/faf-pioneer) on 25.02.2025 and introduced it to the other developers on
28.02.2025, initially as an experiment. It
* uses the FAF icebreaker (see [ADR-0059](0059-introduce-faf-icebreaker.md)) for session tokens, ICE servers and the exchange of ICE candidates,
* proxies the GPGNet messages between game and FAF client and the game's UDP traffic to the peers,
* sends its logs to a central log sink, which the old adapters lacked.

The first version used WebRTC data channels. Draiget joined the development and got games working over the internet
in March 2025 ([faf-pioneer#14](https://github.com/FAForever/faf-pioneer/pull/14),
[faf-pioneer#15](https://github.com/FAForever/faf-pioneer/pull/15)). In April 2025 Geosearchef reminded that the
mandatory DTLS encryption of WebRTC data channels was the reason the original C++ adapter was dropped (see [ADR-0020](0020-introduce-ice-adapter.md)),
since it doubles the packet size of the small game packets. Brutus5000 accepted that trade-off in favour of working
connectivity via third-party TURN. FAF client beta builds with the new adapter followed from May 2025. In
[faf-pioneer#44](https://github.com/FAForever/faf-pioneer/pull/44) (merged 05.12.2026) the adapter moved from WebRTC
data channels to plain ICE with pion/ice, so game packets are sent without SDP, DTLS and SCTP.

### Positive Consequences

* Based on an actively developed ICE library that is not tied to a single product, unlike ice4j to Jitsi
* Signalling through the icebreaker decouples the adapter from the lobby server
* Supports relay-only connections (`forceRelay`), which hide the players' IP addresses from each other

### Negative Consequences

* Go is a new language in the FAF stack, with few FAF developers knowing it
* A third ICE adapter implementation; the Java ICE adapter remains in production until the new one is stable and keeps
  needing maintenance
* Native binaries per platform need to be built and distributed, and ran into new issues on Windows (e.g. Windows
  Defender and UAC, write permissions in the installation directory)
* Without DTLS the game packets are neither encrypted nor authenticated beyond the ICE checks, the same as with the Java
  and Kotlin adapters
