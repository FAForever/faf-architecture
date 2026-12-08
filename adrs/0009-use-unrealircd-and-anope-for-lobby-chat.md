# Using UnrealIRCd with Anope as chat server

* Status: superseded
* Deciders: ZePilOt, nozon
* Date: 27.05.2013

## Context and Problem Statement

* The lobby needs a chat solution
* An IRC based lobby chat existed already in 2012. There is no evidence which IRC server software was used back then.
* On 27.05.2013 nozon added authentication via Anope (NickServ), so that chat nicknames are tied to FAF accounts.

## Decision Drivers <!-- optional -->

* UnrealIRCd and Anope is free software

## Considered Options

* UnrealIRCd with Anope
* We have no knowledge about other options considered back then.

## Decision Outcome

Chosen option: "UnrealIRCd with Anope", there is no further reasoning documented.

Superseded by [ADR-0057](0057-switch-from-unrealircd-anope-to-ergochat.md). See also [ADR-0063](0063-disable-tcp-based-irc-usage.md).

### Positive Consequences <!-- optional -->

* Chat works from inside the client
* IRC can be accessed from other / 3rd party clients too
* Moderation tools and bots are well established

### Negative Consequences <!-- optional -->

* Syncing user accounts requires overwriting data in the Anope database. No API available.
