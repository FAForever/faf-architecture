# Introduce faf-java-commons

* Status: accepted
* Deciders: Downlord
* Date: 06.02.2017

## Context and Problem Statement

With the Java API (see [ADR-0024](0024-rewrite-python-api-with-java-api.md)) FAF now has a second Java project next to the Java client (downlords-faf-client).
In January 2017 map upload was implemented in the API, and the API was about to take over the deployment of featured
mod files, which so far was a manual process on the server.

Both features need code that already existed in the client only:
* Reading map and mod metadata from Lua files (`scenario.lua`, `mod_info.lua`)
* Generating map previews
* Zipping and unzipping map, mod and game files
* Patching the version number into the Forged Alliance exe
* Comparing version strings

Copying this code into the API would mean maintaining the same logic, e.g. map validation, twice, and the client and the
API could drift apart in how they interpret maps and mods.

## Decision Drivers

* The client and the API must agree on how maps and mods are read, validated and packaged
* Upcoming Java projects (e.g. a Java lobby server, see faf-java-server) would need the same code
* Little effort available: the shared code should be easy to publish and consume

## Considered Options

* Extract the shared code into a separate library repository
* Copy the required code from the client into the API

## Decision Outcome

Chosen option: "Extract the shared code into a separate library repository", because it is the only option that keeps
one implementation for client and API.

The repository [faf-java-commons](https://github.com/FAForever/faf-java-commons) was created on 06.02.2017
("Shared code for FAF Java projects") and initially contained the code moved over from the client: `ModReader`,
`PreviewGenerator`, `LuaLoader` (including `faf.lua`), `Zipper`/`Unzipper`, `ForgedAllianceExePatcher` and
`ComparableVersion`. It was built on Travis CI and consumed via JitPack (`com.github.FAForever:faf-java-commons`).

The API started using it on 07.02.2017 for the legacy featured mod deployment,
and the client switched to it in the same days.

### Positive Consequences <!-- optional -->

* Map/mod parsing and packaging logic exists only once and behaves identically in client and API
* New Java projects can reuse existing functionality from the start

### Negative Consequences <!-- optional -->

* Changes to shared code require a release of the library and a dependency bump in every consuming project
* Breaking changes in the library can affect multiple projects at once
