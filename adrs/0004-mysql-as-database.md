# Using MySQL as database

* Status: accepted
* Deciders: ZePilOt
* Date: around 2011

## Context and Problem Statement

* Lot of data must be persisted and accessed from both PHP and Python applications.

## Decision Drivers <!-- optional -->

* MySQL is the default database for PHP applications (in 2011)
* MySQL is free and open source

## Considered Options

* MySQL
* We have no knowledge about other options considered back then.

## Decision Outcome

Chosen option: "MySQL", there is no further reasoning documented.

See also [ADR-0021](0021-use-flyway-for-database-schema-management.md) (Flyway), [ADR-0039](0039-split-up-monolithic-sql-database-schema.md) (schema split) and [ADR-0043](0043-migrate-from-mysql-5-7-to-mariadb.md) (MariaDB).

### Positive Consequences <!-- optional -->

* MySQL works stable and reliable

### Negative Consequences <!-- optional -->

* None
