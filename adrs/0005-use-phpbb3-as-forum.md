# Using phpBB3 as forum software

* Status: superseded
* Deciders: ZePilOt
* Date: around 2011

## Context and Problem Statement

* For community exchange outside of IRC a forum is required.

## Decision Drivers <!-- optional -->

* phpBB3 is the most popular free software, basically the de facto standard.

## Considered Options

* phpBB3
* We have no knowledge about other options considered back then.

## Decision Outcome

Chosen option: "phpBB3", there is no further reasoning documented.

Superseded by [ADR-0037](0037-switch-from-phpbb3-to-nodebb.md) (NodeBB). See also [ADR-0045](0045-archive-phpbb3-forum-as-static-html.md) (static archive).

### Positive Consequences <!-- optional -->

* Works with already selected MySQL database.

### Negative Consequences <!-- optional -->

* Additional features are manually added to the code base (no versioning, no plugin system)
* Users have to register a secondary account. There is no single sign on with the existing FAF account.
