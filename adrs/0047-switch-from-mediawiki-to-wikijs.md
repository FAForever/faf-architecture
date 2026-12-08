# Switch from Mediawiki to WikiJS

* Status: accepted
* Deciders: p4block
* Date: 12.12.2021

## Context and Problem Statement

FAF had been running MediaWiki since around 2013 (see [ADR-0007](0007-use-mediawiki-as-wiki.md)). It ran as a PHP container in faf-stack and was
switched to the upstream MediaWiki LTS image in [faf-stack#127](https://github.com/FAForever/faf-stack/pull/127) in
January 2020. Several problems remained:
* Editors needed a separate wiki account, there was no login with the FAF account.
* The wiki looked outdated and lacked features wiki editors asked for, e.g. embedding videos.
* Admin time was very limited. In June 2020 Rowey asked for a MediaWiki upgrade and a list of extensions. Brutus5000
  declined, because the wiki had to stay on the plain LTS image with as little maintenance effort as possible. Even
  that was not free: an update of the LTS tag in October 2020 broke the wiki until a schema update was run manually.

In May 2020 Rowey, who had started to update the outdated wiki content, proposed moving the wiki to Gamepedia (a hosted
MediaWiki). p4block and Brutus5000 had already discussed switching to a different wiki software, as MediaWiki had
barely changed in years. p4block made it a requirement that any new wiki must support logging in with the FAF account
(external OAuth2).

## Decision Drivers

* Low operational and maintenance effort
* A modern editor and look that attracts contributors
* Possibility to log in with the FAF account via OAuth2 (see [ADR-0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md))
* Self-hosted, so FAF keeps control over content and login

## Considered Options

* Self-hosted WikiJS
* Keep MediaWiki and modernize it with skins and extensions
* Move to a hosted Gamepedia wiki

## Decision Outcome

Chosen option: "Self-hosted WikiJS"

p4block set up WikiJS. On 28.08.2021 the pages of the old wiki were
imported into the [wiki-pages](https://github.com/FAForever/wiki-pages) repository, which WikiJS uses as git storage
backend. On 04.09.2021 p4block opened [faf-stack#179](https://github.com/FAForever/faf-stack/pull/179), adding WikiJS
with its own PostgreSQL database, with the plan to remove the old wiki after a short transition period. The new wiki
ran on wikijs.faforever.com in parallel, while Rowey migrated and reworked the content (finished in early December
2021) and updated the links on the website in [website#304](https://github.com/FAForever/website/pull/304).

On 12.12.2021 faf-stack#179 was merged with WikiJS moved to wiki.faforever.com, and MediaWiki was removed in
[faf-stack#196](https://github.com/FAForever/faf-stack/pull/196) on the same day.

### Positive Consequences

* The wiki content is versioned in a git repository
* Since 11.05.2022 users log in with their FAF account: Sheikah connected WikiJS to the FAF OAuth provider (see
  [wikijs-oauth-module-faforever](https://github.com/FAForever/wikijs-oauth-module-faforever)). WikiJS updates the user
  on each login, so no custom username synchronization was needed.
* One PHP application less to operate

### Negative Consequences

* Old MediaWiki links (`index.php?title=...`) stopped working. Search engines and links on the website, forum and client
  still pointed to the old URLs and had to be fixed and reindexed.
* Until the OAuth login was added in May 2022 editors needed local accounts created by a wiki admin
* WikiJS adds a PostgreSQL database to the stack in addition to MariaDB
