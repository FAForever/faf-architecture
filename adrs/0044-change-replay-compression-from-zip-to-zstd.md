# Change replay compression from Zip to ZStd

* Status: accepted
* Deciders: Brutus5000
* Date: 20.01.2021

## Context and Problem Statement

A FAF replay file (`.fafreplay`) consists of a JSON header, a line break and the replay stream. The replay stream was
compressed with zlib (Qt's `qCompress` format: 4 byte length prefix plus zlib data) and then base64 encoded. Base64 alone
inflates the data by a third, and zlib is not a particularly strong compression algorithm.

Replays are written once and kept forever, so the replay vault keeps growing. In July 2019 it used about 280 GB on
production, by early 2021 almost 680 GB. At the end of February 2021 the production server ran out of disk space, which
caused an outage.

In July 2019 Wesmania benchmarked alternatives in
[faf-aio-replayserver#13](https://github.com/FAForever/faf-aio-replayserver/issues/13): zstd produced about 18% smaller
replays than zlib at the same speed, dropping base64 saves another 25%. LZMA compressed better but much slower. Wesmania
prepared a transitional replay format ([faf-aio-replayserver#17](https://github.com/FAForever/faf-aio-replayserver/pull/17),
[faf-aio-replayserver#14](https://github.com/FAForever/faf-aio-replayserver/issues/14)) and requested client support
([downlords-faf-client#1374](https://github.com/FAForever/downlords-faf-client/issues/1374)), but it was not picked up
until January 2021.

## Decision Drivers

* Reduce the disk space used by the replay vault (existing and new replays)
* No noticeable additional CPU load on the replay server
* Libraries available for Python (replay server, Python client) and Java (Java client, Apache Commons Compress)
* Old replays must remain playable

## Considered Options

* Zstandard (zstd) without base64 encoding
* LZMA without base64 encoding
* Keep zlib, only drop base64 encoding
* Keep the current format

## Decision Outcome

Chosen option: "Zstandard (zstd) without base64 encoding", because it gives a significantly better compression ratio than
zlib at comparable speed, while LZMA was considered too slow for the benefit.

The new format (version 2) adds the keys `"version": 2` and `"compression": "zstd"` to the JSON header; after the line
break follows the raw zstd compressed replay stream. Clients use these keys to distinguish it from the legacy format.

On 20.01.2021 Brutus5000 merged the Java client support in
[downlords-faf-client#2124](https://github.com/FAForever/downlords-faf-client/pull/2124) (released with client 1.4.1) and
released [faf-aio-replayserver 1.1.0](https://github.com/FAForever/faf-aio-replayserver/releases/tag/1.1.0), which writes
new replays in the zstd format. Release 1.1.1 raised the compression level from 10 to the maximum of 19, since replays are
written only once and this improves the ratio by more than 15%. The Python client added support in March 2021. The new
format went live on production with faf-aio-replayserver 1.1.2 on 29.03.2021. The Rust replay server (see [ADR-0042](0042-rewrite-replay-server-in-rust.md))
writes the same format.

In March 2021 all existing replays (about 14 million) were converted to the new format, freeing about 280 GB on
production. About 2700 ancient replays that could not be decompressed anymore were deleted.

### Positive Consequences

* The replay vault shrank by more than 40% and grows slower
* The replay format is versioned, so future format changes can be introduced in the same way

### Negative Consequences

* Every application reading replays (clients, replay parsers, other tools) has to support both formats
* Clients that were not updated can no longer play replays from the vault
* Native zstd libraries (JNI in Java) are required instead of zlib from the standard library
