# Introduce Mumble as voice chat

* Status: superseded
* Deciders: ZePilOt, rbroekstra
* Date: 09.03.2013

## Context and Problem Statement

* FAF is a competitive game
* People want to play together as a team in voice chat
* FAF used a TeamSpeak 3 server so far

## Decision Drivers <!-- optional -->

* The solution must not introduce costs
* Putting people of the same game/team in the same channel automatically

## Considered Options

* TeamSpeak
* Mumble

## Decision Outcome

Chosen option: "Mumble". While TeamSpeak is technically superior, its licensing makes it a no-go.

Superseded by [ADR-0034](0034-remove-mumble-voice-chat.md).

### Positive Consequences <!-- optional -->

* No licensing costs
* The client places players in the matching channel via the Mumble Link plugin (positional audio interface), no
  server API needed

### Negative Consequences <!-- optional -->

* Players have to install and run Mumble as an additional application
* One more service to host and maintain (the client integration was removed on 24.03.2017, see [ADR-0034](0034-remove-mumble-voice-chat.md))
