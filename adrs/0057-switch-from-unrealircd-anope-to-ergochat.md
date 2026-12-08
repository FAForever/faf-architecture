# Switch from UnrealIrcd/Anope to Ergochat

* Status: accepted
* Deciders: Brutus5000
* Date: 05.10.2023

## Context and Problem Statement

The lobby chat had been running on UnrealIRCd with Anope services since around 2013 (see [ADR-0009](0009-use-unrealircd-and-anope-for-lobby-chat.md)). This setup had been
causing issues for years:
* Accounts were synchronized by the lobby server writing IRC passwords directly into the Anope database, as Anope has no
  API.
* After the networking changes to protect FAF against DDoS attacks (see [ADR-0052](0052-hide-faf-servers-behind-cloudflare.md)), all IRC connections came through a
  TCP proxy. All users showed up with the same internal IP, which Anope could not cope with. Services such as automatic
  operator rights for moderators stopped working.
* In early October 2023 bots spammed and posted phishing links in all channels. Without working ChanServ/NickServ the
  moderators could not get it under control, so Brutus5000 shut down IRC on 05.10.2023.

Brutus5000 had already looked into Ergochat in May 2023, sketching a login script that validates FAF OAuth tokens
against Ory Hydra (see [ADR-0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md)).

## Decision Drivers

* Reliable built-in account and channel services for moderation
* Log in with the FAF account instead of synchronizing IRC passwords into a separate database
* Control over which bots may connect
* Support for the PROXY protocol, to get the real client IPs behind a load balancer
* Websocket support, in case IRC becomes a DDoS target
* Modern features like chat history

## Considered Options

* Ergochat
* Fix the UnrealIRCd and Anope setup (services and proxy support)
* Lock down the existing IRC server to FAF accounts only

## Decision Outcome

Chosen option: "Ergochat", because it integrates the services into the IRC server itself and supports a pluggable
authentication script, so FAF can decide who logs in.

Brutus5000 replaced UnrealIRCd and Anope with Ergochat in
[faf-stack#225](https://github.com/FAForever/faf-stack/pull/225) (opened 13.10.2023, merged 15.10.2023). Further
changes:
* The FAF client logs in via SASL with a token from the user service, which the Ergochat auth script verifies. As OAuth
  JWTs exceed the 510 character limit of IRC messages, the user service issues an HMAC token instead
  ([faf-user-service#178](https://github.com/FAForever/faf-user-service/pull/178)).
* Sheikah adapted the client in
  [downlords-faf-client#3038](https://github.com/FAForever/downlords-faf-client/pull/3038) (merged 15.10.2023).
* The IRC password handling was removed from the lobby server
  ([server#977](https://github.com/FAForever/server/issues/977),
  [server#978](https://github.com/FAForever/server/pull/978) by Askaholic).
* Bots and other IRC clients get manually configured accounts with static passwords.

With the migration of FAF to Kubernetes on 16.05.2024 Ergochat moved from faf-stack to gitops-stack.

### Positive Consequences

* IRC login is tied to a valid FAF login; no more password synchronization into an IRC services database
* Full control over which bots can connect (e.g. the QAI IRC bridge was back in November 2023)
* Built-in history and "always-on" clients, which allow offline messages
* Native websocket support made it possible to run IRC behind Cloudflare (see [ADR-0063](0063-disable-tcp-based-irc-usage.md))

### Negative Consequences

* Data from Anope (registered nicknames, channel settings like topics) was not migrated
* Users of external IRC clients and bot developers need an account configured manually by an admin
* The short-lived login tokens cause failed logins on reconnects, which led to IRC connection failures in the client
  ([downlords-faf-client#3398](https://github.com/FAForever/downlords-faf-client/issues/3398))
