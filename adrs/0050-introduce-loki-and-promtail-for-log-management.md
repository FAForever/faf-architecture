# Introduce Loki and Promtail for log management

* Status: accepted
* Deciders: Sheikah
* Date: 20.11.2022

## Context and Problem Statement

All FAF services in faf-stack (see [ADR-0019](0019-use-docker-and-docker-compose.md)) wrote their logs via the Docker `json-file` logging driver, with some
services limiting the log file size. Logs could only be read by administrators with shell access to the server, e.g. via
`docker logs` and piping them into `less`. There was no way to search across services, correlate logs with the metrics
already collected in Prometheus and Grafana, or keep logs of important services for a defined time. Some services, like
the API, produced so much output that following the logs on the console was hardly possible.

Using Grafana Loki had been suggested by community members several times since 2019, e.g. to correlate server issues
with performance statistics.

## Decision Drivers

* Search and filter logs of all services in one place
* Correlate logs with metrics in the existing Grafana
* Defined log retention per service instead of unbounded or size-limited local log files
* Low resource usage and little operational effort

## Considered Options

* Grafana Loki with Promtail
* ELK stack (Elasticsearch, Logstash, Kibana)
* Keep Docker's local log files

## Decision Outcome

Chosen option: "Grafana Loki with Promtail", because it integrates directly with the Grafana that FAF was already
running and only indexes labels instead of the full log content, which keeps resource usage low.

Sheikah implemented it in [faf-stack#211](https://github.com/FAForever/faf-stack/pull/211), merged on 20.11.2022:
* Loki was added to the monitoring stack and Grafana was updated
* Promtail discovers all containers via the Docker socket and ships their logs to Loki, labelled with the compose
  service name
* Retention is 24 hours by default. Services labelled with `loki_retention=long` (e.g. lobby server, API, user
  service) keep their logs for 30 days.

Loki was kept when FAF moved to Kubernetes (see [ADR-0053](0053-switch-from-docker-compose-to-k8s.md)): the monitoring stack in
[gitops-stack](https://github.com/FAForever/gitops-stack) also contains Grafana, Prometheus-compatible metrics and Loki.

### Positive Consequences

* Developers with Grafana access can search the logs of all services without shell access to the server
* Logs and metrics are available side by side in Grafana
* Log retention is configured centrally per service

### Negative Consequences

* Two more services to operate on the production server
* Log storage requires disk space: in July 2024 Promtail and Loki were disabled on the Docker host until the disk usage
  was under control
* Log access is coupled to Grafana user management
