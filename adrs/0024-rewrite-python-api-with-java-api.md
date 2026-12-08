# Rewrite Python API with Java API

* Status: accepted
* Deciders: Downlord, Brutus5000
* Date: 22.12.2016

## Context and Problem Statement

The FAF client wants to add a lot of features for which it needs to access data from the database. 
Moderator tools also need access to data, but parts of them are private and must not be publicly accessible.
Writing dedicated code for each data request along with permissions, test etc. in the existing (Python) api (see [ADR-0017](0017-introduce-python-based-api.md)) is a very time consuming and error-prone process.

The Java API builds on top of a library called Elide which allows to expose the existing database model to the open for read and write, while fine grained access control and validations can be hooked in where necessary.
As Elide was the only library found capable of doing this, we plan to migrate all remaining API features from the Python API to the Java API as well and entirely replace the Python API.

## Decision Drivers <!-- optional -->

* FAF developer time is the scarcest resource
* CPU or RAM usage can be solved by throwing money at it. (It's not that bad anyway.)

## Considered Options

* Move to Java API
* Stick with existing Python API

## Decision Outcome

Chosen option: "Move to Java API"

Downlord started [faf-java-api](https://github.com/FAForever/faf-java-api) on 22.12.2016. The Python API was
phased out afterwards; its repository was archived in 2018.

### Positive Consequences <!-- optional -->

* Unified access to queries with standardized parameter language, pagination options etc.
* API gets auto-exposed to Swagger (for the Elide routes since 01.05.2017)
* Unified audit log for changes
* Every table can be simply exposed by adding a few annotations to a Hibernate model of the table.

### Negative Consequences <!-- optional -->

* The query language of Elide is so powerful that it is possible to create very slow queries which can overwhelm the database.
* Generally queries are less optimized than hand-crafted queries.
* The database model gets tightly coupled with our API. But since we consider the database as a shared API anyway, this is conform with the existing strategy.
* The Swagger API is hard to understand for new developers.
