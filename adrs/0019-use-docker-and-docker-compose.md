# Use Docker & Docker compose

* Status: superseded
* Deciders: Sheeo
* Date: 11.09.2015

## Context and Problem Statement

* Docker containers are a simple way to deploy multiple applications to the same server even if they require different (potentially conflicting) system packages
* Docker containers also isolate applications and file system access from each others and thus improve server security
* Docker compose allows specifying a whole stack of applications
* FAF uses many different applications on the same server
* The server still ran Ubuntu 12; the move to Docker was used to upgrade to Ubuntu 14, which is supported longer

## Considered Options

* Migrate all applications to Docker & Docker Compose
* Run apps as before

## Decision Outcome

Chosen option: "Migrate all applications to Docker & Docker Compose", there is no further reasoning documented.

Sheeo announced on 11.09.2015 that everything would be moved to Docker containers. The cutover of the production server
(together with the upgrade to Ubuntu 14) happened at the end of January 2016.

Superseded by [ADR-0053](0053-switch-from-docker-compose-to-k8s.md).

### Positive Consequences <!-- optional -->

* Simplifies setup of FAF infrastructure on local developer machines

### Negative Consequences <!-- optional -->

* All applications must be containerised, adding additional developer effort
