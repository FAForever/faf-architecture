# Remove Mumble voice chat

* Status: accepted
* Deciders: Brutus5000
* Date: 17.12.2019

## Context and Problem Statement

FAF has been running a Mumble (murmur) voice server since [ADR-0008](0008-introduce-mumble-as-voice-chat.md). The Python client once had a Mumble integration
that moved team members into the same channel, but that integration was gone and the Mumble server wasn't used much.
In the meantime the community moved its voice communication to Discord.

The murmur version deployed in faf-stack was outdated. Keeping it would require updating and maintaining a service
exposed to the internet.

## Decision Drivers

* Server logs showed no activity on the Mumble server
* A community poll on the forum ("Do you use our mumble server?", October 2019) confirmed that nobody is using it
* An outdated, unused, internet-facing service is a potential security vulnerability
* Every service in faf-stack costs maintenance effort of the few server admins

## Considered Options

* Update and keep the Mumble server
* Remove the Mumble server

## Decision Outcome

Chosen option: "Remove the Mumble server", because updating a service nobody uses does not make sense.

The murmur service was removed from faf-stack in [faf-stack#123](https://github.com/FAForever/faf-stack/pull/123) and the
Mumble links were removed from the website in [website#212](https://github.com/FAForever/website/pull/212).

### Positive Consequences

* One potentially vulnerable service less
* One service less to maintain and update

### Negative Consequences

* FAF no longer offers a self-hosted voice chat; players rely on third party services such as Discord
