# Replace Mautic with mjml templating and API logic

* Status: accepted
* Deciders: Brutus5000
* Date: 07.02.2022

## Context and Problem Statement

Mautic, an open source marketing automation tool, was added to faf-stack in February 2018 together with the Postal
mail server. It was introduced because FAF was looking for a way to send its emails with nice HTML templates. That goal
was never reached: the API still sent plain account activation and password reset mails it built itself
([faf-java-api#322](https://github.com/FAForever/faf-java-api/issues/322)). Mautic was only used to:
* send new users a welcome email (with a newsletter subscription that was never used for a single newsletter)
* send mass emails about privacy policy updates

None of Mautic's core features (landing pages, campaigns, market segmentation) were used. On the other hand every
account deletion required an extra step, as Mautic kept its own copy of contacts and their email history.

While checking the installation instructions in February 2022, Brutus5000 noticed that FAF was still running Mautic
2.13, which was several years old and known to have critical security vulnerabilities. Mautic 3 had been released, but
the required upgrade path via 2.16.x was not available as Docker images, and the attempted upgrade failed.

## Decision Drivers

* Safe operation of Mautic was no longer possible without an upgrade that its maintainers did not properly package
* Every service run by FAF adds maintenance effort and risk, here for a single welcome email
* Simpler GDPR-compliant account deletion
* Paid email marketing services contradict FAF's open source philosophy and would be expensive for mass emails
* Still have properly styled HTML emails

## Considered Options

* Remove Mautic, style the emails with mjml templates and send them from the API
* Upgrade Mautic to a current version
* Use a paid email service (e.g. Mailjet, Mailgun, MailChimp)

## Decision Outcome

Chosen option: "Remove Mautic, style the emails with mjml templates and send them from the API"

Brutus5000 announced the removal in [faf-stack#199](https://github.com/FAForever/faf-stack/issues/199) and on Zulip
on 07.02.2022. Initially the welcome email was expected to be dropped, as nobody had volunteered to build HTML emails
in code. A few days later Brutus5000 found [mjml](https://mjml.io/), a markup language for responsive emails, which
makes it possible to design HTML emails without deep knowledge of email client quirks.

* [faf-java-api#561](https://github.com/FAForever/faf-java-api/pull/561) (merged 13.02.2022) added FAF styled mjml
  templates (shared header, footer and style) for account activation, password reset and a new welcome email. The
  compiled HTML templates are loaded by the API at runtime and filled with the variables.
* [faf-java-api#563](https://github.com/FAForever/faf-java-api/pull/563) (merged 18.02.2022) removed the Mautic
  integration from the API; the welcome email is now sent by the API itself after account activation.
* [faf-stack#201](https://github.com/FAForever/faf-stack/pull/201) (merged 19.02.2022) removed Mautic from faf-stack.

Emails continued to be delivered via the self-hosted Postal mail server (see [ADR-0051](0051-replace-postal-with-mailjet.md) for its later replacement).

### Positive Consequences

* One outdated and vulnerable service less to operate
* All transactional emails are now styled consistently in the FAF design
* Email templates are versioned in the source code repository
* Account deletion no longer needs to clean up a separate system

### Negative Consequences

* No tool for mass emails or newsletters anymore (e.g. for future privacy policy updates)
* Changing email texts or layout requires a code change and a release instead of editing in a web UI
* HTML emails still render differently across email clients (e.g. fonts and social icons broke in some clients at
  first)
