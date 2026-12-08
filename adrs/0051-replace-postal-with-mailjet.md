# Replace Postal with Mailjet

* Status: accepted
* Deciders: Brutus5000
* Date: 26.03.2023

## Context and Problem Statement

Since February 2018 FAF sent its emails (account activation, password reset, welcome mails, see [ADR-0048](0048-replace-mautic-with-mjml-templating-and-api-logic.md)) through a
self-hosted [Postal](https://github.com/postalserver/postal) mail server running in faf-stack. Operating an own mail
server caused recurring problems:
* Microsoft (Outlook, Hotmail, Live) repeatedly classified FAF mails as spam. SPF and DKIM checks failed for Outlook
  even after the DNS records were reworked in March 2022, and a removal from their blocklist only lasted a few days.
* In autumn 2022 Gmail blocked FAF mails. Affected recipients ended up on Postal's suppression list for 30 days, which
  could only be cleaned up directly in the database. The website had to show warnings for Gmail and Hotmail users
  during registration, and the problem came back in November 2022.
* The Postal version in use was outdated; upgrading to Postal v2 would have been a bigger change in faf-stack.
* Postal was hard to set up from scratch (e.g. on the test server or for local setups) and caused trouble in production,
  e.g. failing migrations after an outage in December 2022 which also kept the API from starting.

When the topic came up in 2020 and 2022, paid email services had been rejected because of their costs for FAF's mail
volume and FAF's open source philosophy.

## Decision Drivers

* Reliable delivery of account related emails to all major email providers
* Less operational effort and risk on the FAF server
* Costs that FAF can afford

## Considered Options

* Mailjet as hosted email delivery service
* Upgrade and keep operating Postal
* Use an external SMTP relay only for problematic providers

## Decision Outcome

Chosen option: "Mailjet as hosted email delivery service", because delivery reputation is handled by the provider and
it removes a hard to operate service from the FAF infrastructure.

Brutus5000 migrated the services step by step starting on 26.03.2023: Vaultwarden and Grafana first, then forum and
API on 05.04.2023. On 07.04.2023 all services were sending mails via Mailjet, including to Hotmail addresses, so the
warnings on the website could be removed. Postal was removed from faf-stack on 28.05.2023
([faf-stack@5a3a5dc](https://github.com/FAForever/faf-stack/commit/5a3a5dcdd47e4be3eb0c73ebc46904839931f8bd)), as part
of the move to a new production server. Since then also manually triggered mails (e.g. for GDPR account deletions) use
Mailjet templates.

### Positive Consequences

* Mails are delivered to Gmail and Microsoft addresses again
* One complex service less to operate, upgrade and back up (Postal required RabbitMQ and several databases)
* Delivery status of sent mails is visible in the Mailjet dashboard

### Negative Consequences

* FAF depends on an external commercial provider and has to pay for it
* Email contents and recipient addresses are processed by a third party
