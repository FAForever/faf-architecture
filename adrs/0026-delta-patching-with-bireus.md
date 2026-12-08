# Delta patching with Bireus

* Status: rejected
* Deciders: Brutus5000
* Date: 04.01.2017

## Context and Problem Statement

The current way of providing game patches is massively inefficient. Despite the usage of Xdelta3 the delta files are actually bigger than downloading the files directly. 

Bireus is a new approach to patching:
* It uses the more efficient bsdiff4 over xdelta3
* It unpacks zip files and patches the content recursively
* It saves delta patches forward and backward on major, minor and patch level

## Decision Drivers <!-- optional -->

* Download bandwidth on both user side and server side is scarce
* Game patches get bigger and bigger in total size
* Game patch deltas most of the time contain only a few text files

## Considered Options

* Use Bireus
* Disable delta patching entirely

## Decision Outcome

Chosen option: "Disable delta patching entirely"

Brutus5000 wrote [BiReUS](https://github.com/Brutus5000/BiReUS) between December 2016 (server component,
09.12.2016) and January 2017 (client component, 06.01.2017) and proposed it for FAF. It was considered ready for
integration in August 2017, the integration into the deployment was proposed in
[faf-java-api#148](https://github.com/FAForever/faf-java-api/issues/148) (October 2017) and it was tested with the Java
client in October 2017.

### Rejection

On 13.07.2019 Brutus5000 closed [faf-java-api#148](https://github.com/FAForever/faf-java-api/issues/148), which
effectively rejected BiReUS. The BiReUS implementation was dropped from the Java client on 05.01.2020
([downlords-faf-client#1543](https://github.com/FAForever/downlords-faf-client/pull/1543)). Game patch deployment was
later moved to the deployment features of the API (see [ADR-0040](0040-replace-faf-legacy-updater-with-api-deployment-features.md)).

Reasons:

* The recursive patching of Zip files (extract, patch, repack) caused massive IO and CPU load and especially on slower machines was much slower than most peoples internet speed
* The new patches (forward backward with also major and minor) took much more disk space on server while server disk space is scarce.
* BiReUS does not solve the distribution of copyrighted game files (documented in faf-java-api#148)
