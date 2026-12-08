# Using PHP for user self service and vault

* Status: superseded
* Deciders: ZePilOt
* Date: around 2011

## Context and Problem Statement

* Users must be able to confirm their email and reset their password (the registration itself went through the
  lobby server)
* The vault must show maps, mods and replays in client and standalone.
A technology stack has to be selected.

## Decision Drivers <!-- optional -->

* The developer has skills in Python and PHP.
* PHP is very simple.
* A web based solution works in web and in the client.

## Considered Options

* PHP
* We have no knowledge about other options considered back then.

## Decision Outcome

Chosen option: "PHP", there is no further reasoning documented.

Superseded by ADR-0018 (website), ADR-0024 (API) and ADR-0046 (user service).

### Positive Consequences <!-- optional -->

* Web version was available

### Negative Consequences <!-- optional -->

* Integration into the client required some CSS/PHP tricks (conditional code)
