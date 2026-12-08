# Use Python and xdelta3 for creating a patching service

* Status: superseded
* Deciders: ZePilOt
* Date: 24.02.2014

## Context and Problem Statement

* It's 2014 and many users still have very low bandwidth (56k).
* Game patches should be as small as possible.
* Since only a few files per patch are changed, a delta between two patches would save lots of bandwidth.

## Decision Drivers <!-- optional -->

* Python is well established in FAForever
* Xdelta3 is a well known algorithm and implementation for binary delta patching.

## Considered Options

* Python and Xdelta3
* bsdiff (used by the client for delta patches before, since at least 08.2012)
* We have no knowledge about other options considered back then.

## Decision Outcome

Chosen option: "Python and Xdelta3", there is no further reasoning documented. It replaced bsdiff.

Superseded by [ADR-0040](0040-replace-faf-legacy-updater-with-api-deployment-features.md). See also [ADR-0026](0026-delta-patching-with-bireus.md) (BiReUS).

### Positive Consequences <!-- optional -->

* (in theory) smaller downloads

### Negative Consequences <!-- optional -->

* more disk space on the server needed for the delta
* (reality) due to the flaw that almost all files were zipped, delta-patching made most patches actually bigger than a fresh download
