# Introduce ice adapter

* Status: superseded
* Deciders: Downlord, muellni
* Date: 14.09.2016

## Context and Problem Statement

* The internet is changing and getting more complicated. The old approach of port-forwarding the Forged Alliance UDP Port 6112 is no longer sufficient to establish connectivity for games across local NATs, carrier grade NATs, ipv6-ipv4 tunnels, mobile connections, ip sharing etc.
* The rate of failed connections in FAF game is rising. A better networking solution for FAF was voted the #1 priority topic.
* ICE (Interactive Connectivity Establishment, RFC 5245) is an IETF standard for establishing peer to peer connections
  through NATs using STUN and TURN servers. It is the connectivity layer of WebRTC, which is used for web based audio-
  and video-telephony.

## Decision Drivers <!-- optional -->

* Direct peer to peer connections are always lowest-latency compared to relay server relayed connections
* Server relay connections are the only way to guarantee success on connections.

## Considered Options

* ICE in a separate adapter process between game and network
* VPN based solutions

## Decision Outcome

Chosen option: "ICE in a separate adapter process between game and network"

VPN solutions were not convincing due to connection isolation of users and session based connection overhead.

Downlord put "Going ICE" on the agenda of the developer conference on 14.09.2016 and created the
[ice-adapter](https://github.com/FAForever/ice-adapter) repository on 19.09.2016. Downlord asked muellni to implement
it. The ICE adapter runs next to the game: it acts as the GPGNet server for the game, is controlled by the FAF client
via JSON-RPC and sends the game traffic to the other players over ICE connections. The lobby server only forwards the
ICE messages (candidates) between the players.

The implementation went through several technology stacks, all by muellni:
* October 2016: C++ with libnice. The first versions suffered from crashes in tests.
* January 2017 (together with duk3luk3): Node.js with WebRTC data channels (node-webrtc), first test releases in
  February 2017.
* October 2017 to 2018: C++ again, using libwebrtc (WebRTC data channels) directly.

WebRTC data channels always encrypt the traffic with DTLS. For the small and frequent game packets this caused a
significant bandwidth overhead, which was the last open issue of the C++ adapter in autumn 2018. The adapter never
went into production use.

Superseded by [ADR-0030](0030-rewrite-ice-adapter-in-java.md).

### Positive Consequences <!-- optional -->

* There are open source relays like Coturn available
* The game does not need to be changed, the adapter is transparent to it

### Negative Consequences <!-- optional -->

* ICE implementation is difficult and error prone
* The ICE adapter needs to run as a separate process next to the game and the client
* Server support for exchanging ICE messages is required
