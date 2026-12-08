# Integrate Clan app into main website

* Status: accepted
* Deciders: Rackover, Brutus5000
* Date: 20.10.2019

## Context and Problem Statement

Clan management (creating clans, inviting and kicking members, transferring leadership) was done in a separate React
clan app (see [ADR-0025](0025-rewrite-clan-website-using-react.md)) running on clans.faforever.com as its own container in faf-stack. By 2019 the app was in a bad
state: it was broken in several places, nobody was actively maintaining it, and even the deployed image version was
unclear (production was running a `dragonfire/clans` image instead of the `faforever/clans` one).

The main website (see [ADR-0018](0018-introduce-new-express-js-website.md)) on the other hand already had a user login and was actively developed.

## Decision Drivers

* Get rid of an unmaintained and broken application
* One less service to operate and deploy in faf-stack
* Users find all account-related functionality in one place, with one login
* Reuse the existing website stack (Express.js, API access, caching of leaderboard-like lists)

## Considered Options

* Port the clan app into the main website
* Fix and keep maintaining the separate clan app

## Decision Outcome

Chosen option: "Port the clan app into the main website", because it was the only option that someone was willing to
work on, and it removes a service instead of keeping one alive.

Rackover reimplemented the clan app within a few days in
[website#200](https://github.com/FAForever/website/pull/200), reaching feature parity with the legacy clan app (clan
creation, management, invitations, leaving) plus a clan list and clan search. After community testing on the test
server it was deployed on 23.09.2019, with clans.faforever.com being routed to the website. The legacy clan app was
removed from faf-stack in [faf-stack#112](https://github.com/FAForever/faf-stack/pull/112) on 20.10.2019, and the
`clans` repository was archived.

### Positive Consequences

* One application less to maintain, build and deploy
* Clan features benefit from the website's login, layout and further development

### Negative Consequences

* The website now periodically loads the clan list from the API, which adds load to the database (the update interval
  had to be raised from 1 to 15 minutes in October 2019)
* The website relies on clan-specific API endpoints (e.g. `/clans/create`) that the API team wanted to deprecate in
  favour of the generic JSON-API endpoints
