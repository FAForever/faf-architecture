# Migrate from MySQL 5.7 to MariaDB

* Status: accepted
* Deciders: Brutus5000
* Date: 26.12.2020

## Context and Problem Statement

FAF has used MySQL since its beginning (see [ADR-0004](0004-mysql-as-database.md)). By 2020 all services in faf-stack still ran on MySQL 5.7, which
was approaching end of life (its premier support ended in October 2020). Staying on 5.7 was therefore not an option.

Besides end of life, FAF repeatedly ran into performance problems with large joins. The Java API (see [ADR-0024](0024-rewrite-python-api-with-java-api.md))
generates its SQL queries automatically, so queries cannot simply be rewritten by hand. On 26.12.2020 one such query on
`game_stats` with two left outer joins caused an outage of FAF.

## Decision Drivers

* MySQL 5.7 going end of life
* Performance of the auto-generated API queries
* Effort of the migration with a small number of volunteers
* Compatibility with all applications using the database (lobby server, API, WordPress, MediaWiki, Ory Hydra, ...)
* Preference for a community-driven open source project over an Oracle product

## Considered Options

* Upgrade to MySQL 8
* Migrate to MariaDB
* Migrate faf-db to PostgreSQL (keeping other services on MySQL)

## Decision Outcome

Chosen option: "Migrate to MariaDB"

Brutus5000 asked for opinions on the three options in the Zulip topic "What to do with MySQL 5.7" on 23.01.2020.
PostgreSQL was favoured by some, but would have required rewriting queries in several projects, and Postgres with
mounted volumes did not work on Docker for Windows back then. The discussion about MySQL 8 vs. MariaDB stayed
inconclusive: arguments for MariaDB were its open source governance, that most original MySQL developers work on it and
that it is the default in Linux distributions; it was also noted that once on MySQL 8, binary compatibility with
MariaDB would be lost.

The decision was finally made on 26.12.2020 based on the outage query: it took ~25 s on MySQL 5.7 and ~20 s on MySQL
8, but only a few milliseconds on MariaDB 10.5, thanks to MariaDB's better query planning for this kind of join.

The migration was prepared in [db#258](https://github.com/FAForever/db/pull/258) and tested on the test server. A plain
image swap did not work: virtual columns had to be dropped, the data upgraded via MariaDB 10.2 to 10.6, and the
virtual columns re-added. Production was migrated to MariaDB 10.6 during a server update on 04.09.2021, which needed
several ZFS rollbacks (see [ADR-0035](0035-switch-os-to-nixos-with-zfs.md)) before it succeeded. On 08.09.2021 the change was committed to faf-stack
([e93bd59](https://github.com/FAForever/faf-stack/commit/e93bd59f59b75228fe2599571f5bbc1ce43080a7), including the
migration steps) and announced to all developers, advising them to recreate their local databases.

### Positive Consequences

* FAF runs on a supported database version again
* Significantly faster execution of the problematic auto-generated join queries

### Negative Consequences

* Local developer databases could not be migrated automatically and had to be recreated
* Follow-up work in other projects: the API switched its driver and tests to MariaDB
  ([faf-java-api#503](https://github.com/FAForever/faf-java-api/pull/503)), the lobby server CI was moved to MariaDB
  only in 2022 ([server#929](https://github.com/FAForever/server/pull/929)), and Flyway (see [ADR-0021](0021-use-flyway-for-database-schema-management.md)) had to be
  upgraded to support newer MariaDB versions ([db#307](https://github.com/FAForever/db/pull/307))
* Query plans differ from MySQL, so individual queries may become slower and need to be checked in the slow query log
