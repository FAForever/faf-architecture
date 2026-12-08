# Split up monolithic SQL database schema

* Status: accepted
* Deciders: Brutus5000
* Date: 03.09.2020

## Context and Problem Statement

All FAF applications (lobby server, Java API, website, replay server, moderator client and others) share a single
MySQL schema `faf` (see [ADR-0004](0004-mysql-as-database.md)), managed in the central `db` repository with Flyway (see [ADR-0021](0021-use-flyway-for-database-schema-management.md)). Every service
depending on this schema makes changes to it harder: a migration has to be coordinated with all consumers, tables are
added without cleaning up unused ones (e.g. the `league_*` and `ladder_division_*` leftovers), and the `db` repository
only exists as a separate repository because the schema is shared by multiple applications.

Third-party applications (WordPress, phpBB, Mautic, Postal) already had their own databases on the MySQL instance, but
FAF's own services did not.

With the new league service (see [ADR-0038](0038-introduce-faf-league-server.md)) another service was about to add its tables to the core schema.

## Decision Drivers

* Do not let even more services depend on the core database schema
* Allow services to migrate their schema independently of the core schema and its release cycle
* Keep the migrations of a small service together with its application code
* Avoid additional operational effort for a new database server

## Considered Options

* Separate database (schema) per service on the existing MySQL instance
* Add the new tables to the core `faf` schema
* Separate MySQL instance per service

## Decision Outcome

Chosen option: "Separate database (schema) per service on the existing MySQL instance"

When cleborys proposed to add the league tables to the core database on 03.09.2020, Brutus5000 asked to keep them out
of the core database, to avoid more services depending on the core schema. Consistency was raised as a
concern; since the league service only references players and leaderboards, which are never deleted, and only
listens to messages, it was considered not to be an issue. In
[faf-stack#152](https://github.com/FAForever/faf-stack/pull/152) it was clarified that this means a new database in
the existing MySQL instance rather than an additional MySQL container. The league service ships its own migrations
(yoyo, applied on startup, [faf-league-service#9](https://github.com/FAForever/faf-league-service/pull/9)) instead of
a separate migration repository. The `faf-league` database was added to faf-stack's `init-db.sh` with its own user,
merged on 02.12.2020.

The Java API accesses the league database via a second data store
([faf-java-api#439](https://github.com/FAForever/faf-java-api/issues/439),
[faf-java-api#442](https://github.com/FAForever/faf-java-api/pull/442)), and the old league tables were dropped from
the core schema ([db#274](https://github.com/FAForever/db/issues/274)).

### Positive Consequences

* Services own their schema and can evolve it without touching the core `db` repository
* The core schema does not grow further with service-specific tables
* No additional database server to operate

### Negative Consequences

* No foreign keys across databases: references to e.g. `login` ids are not enforced, and some data (e.g. the
  `leaderboard` table) is duplicated in the service database
* Consumers that need data from multiple databases (API, website) have to join it on the application side or maintain
  multiple connections
* Each service needs its own migration tooling and database user setup in faf-stack
