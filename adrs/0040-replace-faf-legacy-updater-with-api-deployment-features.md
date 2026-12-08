# Replace faf-legacy-updater with API deployment features

* Status: accepted
* Deciders: Brutus5000
* Date: 16.10.2020

## Context and Problem Statement

The [legacy-updater](https://github.com/FAForever/legacy-updater) is the patching service from the early days of FAF
(see [ADR-0011](0011-use-python-and-xdelta3-for-creating-a-patching-service.md)). It is a Python TCP server built on PySide (Qt 4) that tells the client which featured mod and game files
to download and creates binary deltas with xdelta3. It ran as `faf-legacy-updater` container in faf-stack.

Since 2017 the Java API (see [ADR-0024](0024-rewrite-python-api-with-java-api.md)) took over the deployment side: it checks out a featured mod's Git repository,
builds the files and writes them into the featured mod file tables
([faf-java-api#47](https://github.com/FAForever/faf-java-api/pull/47),
[faf-java-api#128](https://github.com/FAForever/faf-java-api/pull/128)), and it exposes the files of a featured mod
version via the `/featuredMods/{modId}/files/{version}` endpoint. The Java client already downloaded game files via the
API, so by 2019 only the Python client still talked to the legacy updater.

The legacy updater itself was unmaintained and ran on Python 3.4 and Qt 4, both end of life, on a four year old Docker
base image.

## Decision Drivers

* An outdated, unmaintained network service is a security risk (an image scan reported around 1100 vulnerabilities)
* Delta patching never delivered the promised savings: most game files are zips, so the xdelta patches were often
  bigger than the files themselves (see also [ADR-0026](0026-delta-patching-with-bireus.md)), while taking a lot of disk space on the server
* The API already provides everything needed to deploy and download featured mod files
* Every service in faf-stack costs maintenance effort of the few server admins

## Considered Options

* Update and keep the legacy updater
* Remove the legacy updater and let all clients use the API's featured mod endpoints

## Decision Outcome

Chosen option: "Remove the legacy updater and let all clients use the API's featured mod endpoints", because the API
already does the deployment and serves the Java client, and modernizing a service with no maintainer and no benefit
over plain file downloads was not worth it.

The removal was proposed in faf-stack issue #151 (25.06.2020), naming the API's featured mod endpoint (using `latest`
as version) as the replacement for the Python client. The service, its configuration and its database user were removed
in [faf-stack#157](https://github.com/FAForever/faf-stack/pull/157), merged on 16.10.2020.

### Positive Consequences

* One outdated, internet-facing service less
* One update mechanism for all clients, fed by the API's featured mod deployment
* No more disk space wasted on delta patches

### Negative Consequences

* The removal broke the update mechanism of the Python client, which got stuck at connecting to the update server. It
  was only fixed two months later by switching its game file updater to the API in
  [client#1109](https://github.com/FAForever/client/pull/1109) (merged 21.12.2020)
* Delta patching is gone entirely; clients always download complete files
