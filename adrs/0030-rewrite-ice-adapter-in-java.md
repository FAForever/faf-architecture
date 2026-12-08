# Rewrite ice adapter in Java

* Status: accepted
* Deciders: Geosearchef, muellni
* Date: 20.06.2018

## Context and Problem Statement

FAF decided in 2016 to connect players via ICE using a separate ICE adapter process (see [ADR-0020](0020-introduce-ice-adapter.md)). By mid 2018 muellni
had written three implementations of that adapter (C++ with libnice, Node.js with WebRTC, C++ with libwebrtc), but none
of them had reached production:
* Rare bugs remained that caused a high CPU load and a high ping.
* Connection problems were hard to reproduce. In May and June 2018 Geosearchef wrote an ICE test client and test
  server to test and debug connections without the game.
* The WebRTC based implementations use WebRTC data channels, which always encrypt the traffic with DTLS (and SRTP for
  media). The encryption cannot be disabled. DTLS 1.2 adds about 27 bytes to every packet, while the game sends two
  small packets per tick and player (around 15 and 25 to 70 bytes, 10 ticks per second, about 2 KB/s per peer). The
  encryption overhead therefore roughly doubles the amount of data sent for the game traffic.

## Decision Drivers

* Bandwidth: many players have slow internet connections, and relayed traffic has to go through FAF's TURN servers
* The connection logic must be debuggable and testable by the current developers
* ICE is required for further plans (e.g. the Java lobby server only supported ICE, see [ADR-0027](0027-rewrite-lobby-server-in-java.md))
* Stay compatible with the existing JSON-RPC interface between FAF client and ICE adapter

## Considered Options

* WebRTC with data channels (keep the C++ libwebrtc adapter)
* ICE with manual connection management (new adapter in Java based on ice4j)

## Decision Outcome

Chosen option: "ICE with manual connection management (new adapter in Java based on ice4j)"

Originally WebRTC with data channels was the preferred solution. However, due to its mandatory encryption it caused a
large bandwidth overhead for the small game packets. Since encryption cannot be disabled, the next closest option was
picked: plain ICE, where the adapter manages the connections itself. [ice4j](https://github.com/jitsi/ice4j) (from the
Jitsi project) is a plain ICE library without the WebRTC encryption layer. Geosearchef's test client and server were
already written in Java, and FAF's other new projects (Java client, Java API, Java server) used Java as well. Spring
Boot was considered for the adapter but not used, as it would only add overhead and startup time to such a small
application.

Geosearchef made the first commit of the Java adapter on 20.06.2018 in the
[ice-adapter](https://github.com/FAForever/ice-adapter) repository, next to the C++ implementation. On 18.09.2018 the
enforced DTLS and SRTP encryption of WebRTC postponed the planned test weekend and the deployment planned for
24.09.2018; from then on the Java adapter was used for all further tests. It kept the JSON-RPC interface of the C++
adapter. The code moved to the new [java-ice-adapter](https://github.com/FAForever/java-ice-adapter) repository on
10.10.2018, v1.0.0 was released on 11.10.2018 and the C++ repository was marked as deprecated. ICE went into
production with the Java adapter on 20.04.2019, together with the Java client.

Later rewrites: [ADR-0054](0054-rewrite-ice-adapter-in-kotlin.md) (Kotlin, rejected) and [ADR-0064](0064-rewrite-ice-adapter-in-go.md) (Go).

### Positive Consequences

* No encryption overhead on the game traffic
* Debugging and testing tools (test client and server, debug window) were built together with the adapter
* The adapter can be maintained by the Java developers of FAF

### Negative Consequences

* Manual ICE implementation is difficult and error prone
* There is only 1 real ICE only library in Java (ice4j), so FAF depends on its maintenance and bugs
* The adapter needs a Java runtime and runs as a separate process next to the game
