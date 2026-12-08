# Switch OS to NixOS with ZFS

* Status: accepted
* Deciders: p4block
* Date: 05.01.2020

## Context and Problem Statement

In December 2019 FAF prepared the move of production to a new dedicated Hetzner server. The original plan was a plain
Ubuntu installation with a RAID 1 ext4 partition for the system and a mirrored, compressed ZFS pool for the FAF data.

All FAF services already ran as Docker containers managed by docker-compose (see [ADR-0019](0019-use-docker-and-docker-compose.md)), so the host operating
system only had to provide a small set of things: Docker, users and SSH keys, the file system, backups and a few
scheduled jobs. However, this host configuration was done manually on the server and was neither versioned nor
reproducible. The server also had performance problems caused by disk I/O (e.g. database queries causing several
seconds of maximum disk load), which were partly attributed to an unoptimized file system setup.

## Decision Drivers

* Keep the host system as simple as possible, as everything runs in containers anyway
* Declarative, reproducible host configuration that can be versioned on GitHub
* ZFS for the data: mirroring across both disks, compression, cheap snapshots and rollbacks
* ZFS on the root file system directly from the installer (Ubuntu would only offer this with 20.04)

## Considered Options

* NixOS with ZFS
* Ubuntu with ext4 for the system and ZFS for the data
* Ubuntu (or Debian) without ZFS

## Decision Outcome

Chosen option: "NixOS with ZFS", because it offers ZFS on the root file system out of the box and describes the whole
server in a short declarative configuration that can live in a Git repository.

When the new production server was ordered on 05.01.2020, p4block proposed to install NixOS instead of Ubuntu. Concerns
were raised that nobody else knew NixOS and that the host should stay simple, which p4block answered with the argument
that a NixOS configuration for such a host is only a few dozen lines. The production server was migrated in January
2020 running NixOS on ZFS; the test server followed in May 2020.

The configuration was first kept in a private repository
([nixos-configuration-legacy](https://github.com/FAForever/nixos-configuration-legacy), 01.05.2020). In April 2021 it
was moved to the public [nixos-configuration](https://github.com/FAForever/nixos-configuration) repository, with
sensitive parts split off into a private secrets submodule and a syntax check in GitHub Actions (05.–07.04.2021).
Scheduled jobs such as database backups are defined there as systemd timers, and every Docker container gets its own
ZFS dataset.

### Positive Consequences

* The complete host setup of all FAF servers (production, test, coturn servers) is versioned and reviewable on GitHub
* OS upgrades are atomic and can be rolled back
* ZFS snapshots are used as a safety net for risky maintenance, e.g. before updates
  ([faf-stack#167](https://github.com/FAForever/faf-stack/pull/167)) and during the MariaDB migration in September 2021
  (see [ADR-0043](0043-migrate-from-mysql-5-7-to-mariadb.md)), which had to be reverted several times
* ZFS compression (lz4, later zstd) saves space for the large replay and content data
* Rolling ZFS snapshots and restic backups became the basis of the backup strategy

### Negative Consequences

* NixOS has a steep learning curve and only few FAF contributors know it, which concentrates server knowledge on very
  few people
* ZFS uses a lot of RAM for its cache (ARC) and behaves badly when the pool runs close to full, which caused incidents
  in February and October 2021 (Docker on ZFS plus snapshots consuming all remaining disk space)
* Things that are trivial on mainstream distributions need NixOS-specific solutions, e.g. Python scripts with
  dependencies for backups or the network configuration
