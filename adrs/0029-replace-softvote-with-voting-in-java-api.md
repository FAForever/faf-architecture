# Replace Softvote with voting in the Java API

* Status: accepted
* Deciders: axel12, Rackover, Downlord, Brutus5000
* Date: 30.01.2018

## Context and Problem Statement

Softvote (see [ADR-0022](0022-introduce-voting-app-using-python.md), [softvote](https://github.com/FAForever/softvote)) was written within two days in 11.2016 to run
a single community vote. It used the API only for the OAuth login and stored the votes in its own database. The vote
questions were hardcoded, and even its author called it a hack. It was not developed further after 11.2016, and Downlord
removed it from faf-stack on 03.10.2017.

In 2018 FAF wanted to run votes regularly: the council planned public elections of councilor positions, and further
use cases came up (ladder map pool feedback, surveys, competitions). These votes required features Softvote never had:
* Votes, questions and answers managed by moderators without code changes
* Multiple questions per vote and different voting systems, especially alternative vote (ranked choice), which the
  council required for the election of the Promotion Councilor
* Eligibility rules, e.g. a minimum number of played games per vote
* Publishing results after the vote has ended

## Decision Drivers

* Reusable voting infrastructure for elections, surveys and map votes
* Manageable by moderators instead of developers
* Use the Java API (see [ADR-0024](0024-rewrite-python-api-with-java-api.md)) as central backend with its existing OAuth login (see [ADR-0023](0023-introduce-oauth-login-for-clients-with-api-as-identity-server.md)) and permission model
* Developers available for the work

## Considered Options

* Implement voting in the Java API, administered via the moderator client, with a separate voting web front end
* Revive and extend Softvote

## Decision Outcome

Chosen option: "Implement voting in the Java API, administered via the moderator client, with a separate voting web
front end", because it turns voting into a generic, data-driven feature of the central backend instead of another
single-purpose app with its own database.

Voting in the Java API was discussed in the developer conference on 30.01.2018. Afterwards axel12 opened
[faf-java-api#200](https://github.com/FAForever/faf-java-api/issues/200) on 03.02.2018 and implemented voting subjects,
questions, choices, alternative vote and eligibility checks in
[faf-java-api#210](https://github.com/FAForever/faf-java-api/pull/210) (reviewed by Brutus5000 and bukajsytlos, merged
05.06.2018). The administration UI was added to the moderator client in
[faf-moderator-client#49](https://github.com/FAForever/faf-moderator-client/pull/49) (merged 22.06.2018).

As the Promotion Councilor election was already announced and no front end existed, Rackover wrote the
[faf-voting](https://github.com/FAForever/faf-voting) web app with Express.js within a weekend (03.06.2018). It logs
in via OAuth and reads and submits votes through the Java API. Downlord added it to faf-stack and deployed it on
08.06.2018, and the election ran on voting.faforever.com in 06.2018 with several hundred votes. axel12 maintained the
app afterwards (overview of past votes and results, deployed 15.09.2018). In 2021 Brutus5000 migrated it to the new
OpenID Connect login (see [ADR-0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md)).

### Positive Consequences

* Votes are created and evaluated by moderators in the moderator client without deployments
* Votes are stored in the main database and use the same accounts, permissions and game statistics as the rest of FAF
* The same infrastructure can be reused by any client or web app

### Negative Consequences

* The front end is yet another separately deployed web app outside the main website (similar to the clan app, see
  [ADR-0033](0033-integrate-clan-app-into-main-website.md)), with few maintainers
* The first election was delayed because the voting system was not ready on the announced date
* Votes are not anonymous towards server admins, as the API stores which player voted for which answer
