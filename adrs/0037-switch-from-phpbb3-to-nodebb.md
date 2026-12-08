# Switch from phpBB3 to NodeBB

* Status: accepted
* Deciders: Brutus5000
* Date: 24.06.2020

## Context and Problem Statement

FAF has been running a phpBB3 forum on forums.faforever.com since [ADR-0005](0005-use-phpbb3-as-forum.md). By 2020 the installation was a phpBB 3.0.9
from around 2011 that had never been updated. Features such as the like-system and the "solved" marker in the help
forum had been added by manually editing the PHP code and running SQL against the database, without version control
or documentation. Former admins had also fiddled with the database directly. As a result an upgrade to phpBB 3.1/3.2
was considered high-risk with an unknown outcome.

The forum caused ongoing operational trouble:

* It only ran on PHP 5 (the `richarvey/nginx-php-fpm:php5` image), while the other PHP services were moved to PHP 7 in
  December 2019. An outdated PHP version is a security threat to the server.
* In February/March 2020 the forum suffered repeated downtimes (nginx timeouts under load) for which no root cause
  could be found, and the phpBB code had to be patched in production to mitigate it.
* It was hit hard by spam bots; captchas could only partially help (newer captcha plugins were not available for the
  old version).
* Administration and moderation tools were a usability nightmare, e.g. the group/permission model made it hard to
  even grant admin rights.
* Forum accounts were separate from FAF accounts (no single sign on, no verified link between the two).

Replacing the forum had been discussed since 2018 (NodeBB was brought up by sheeo, Discourse was mentioned as well),
but nobody did the work until Brutus5000 picked it up in late 2019.

## Decision Drivers

Requirements defined before evaluating products:

* Actively maintained (the forum is selected for the next ~10 years)
* Open source and free of charge
* Battle proven by large installations
* Large community, ideally a company offering paid support as a fallback
* Official Docker images by the core team
* Possibility to integrate FAF's own single sign on (OAuth2), so users log in with their FAF account and spam bots are
  kept out by the FAF registration
* A web API for reading (integration in clients/website) and writing (synchronising FAF username changes to the forum)
* Mobile friendly

## Considered Options

* Upgrade to the latest phpBB version
* NodeBB
* Other forum software (e.g. Discourse)

## Decision Outcome

Chosen option: "NodeBB", because it was the only product found that matched all requirements. Upgrading phpBB was
rejected because of the undocumented manual modifications, and phpBB 3.2 did not match the requirements either. Most
other alternatives failed on the custom single sign on and username synchronisation requirements.

Implementation:

* A custom NodeBB plugin [nodebb-plugin-sso-oauth-faforever](https://github.com/FAForever/nodebb-plugin-sso-oauth-faforever)
  (based on the official OAuth skeleton) provides the FAF login and a user lookup endpoint.
* The Java API forwards username changes to NodeBB
  ([faf-java-api#366](https://github.com/FAForever/faf-java-api/pull/366), released in v2.8.1).
* NodeBB with its own MongoDB was added to faf-stack in [faf-stack#121](https://github.com/FAForever/faf-stack/pull/121),
  merged on 24.06.2020. The same day the new forum was opened for volunteers on forum.test.faforever.com to work on
  category structure, theme and plugins.
* The new forum went live on forum.faforever.com on 11.08.2020 with a reduced category structure. The old content was
  not migrated (old structure, unverified accounts and outdated content were not wanted); the phpBB forum was to be
  made read-only and archived (see [ADR-0045](0045-archive-phpbb3-forum-as-static-html.md)).

### Positive Consequences

* Single sign on with the FAF account; username changes are synchronised automatically
* Automated spam registrations are effectively prevented, since bots would have to register a FAF account first
* Actively maintained software with official Docker images, no more PHP 5 on the server
* Easier moderation (groups, permissions, per-category moderators)
* Read API allows integrating forum content into website and clients

### Negative Consequences

* An additional database technology (MongoDB) in the stack
* Users who cannot access their FAF account can't ask for help in the forum anymore
* Bugs or misconfiguration in the synchronisation left some accounts out of sync, requiring a manual resync feature
  ([faf-java-api#417](https://github.com/FAForever/faf-java-api/pull/417))
* NodeBB updates regularly break plugins and the custom SSO plugin, making upgrades laborious
* Only one theme can be rolled out for all users, and the default design was not well received at launch
* Old forum posts and accounts are not available in the new forum
