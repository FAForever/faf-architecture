# Introduce new Express/JS based Website with Wordpress as news backend

* Status: accepted
* Deciders: Sheeo, Blodir
* Date: 12.07.2015

## Context and Problem Statement

* The current website uses Wordpress and is very limited for our interactions
* Downloading the latest client, registration, recovering password etc. do not natively integrate

## Decision Drivers <!-- optional -->

* Wordpress allows additional features only via plugins
* The Wordpress ecosystem especially with lots of plugins has issues with updates and stability
* News still should be able to be edited by multiple users

## Considered Options

* Write a new website in Express/JS (using Wordpress as a backend for news articles)
* Keep existing Wordpress

## Decision Outcome

Chosen option: "Write a new website in Express/JS (using Wordpress as a backend for news articles)", there is no further reasoning documented.

The new website went through several stages before it reached this state:
* Blodir started the new website on 12.07.2015 as static HTML/JS.
* In February 2016 it was moved to KeystoneJS, which required MongoDB.
* End of June / early July 2016 Sheeo suggested dropping KeystoneJS (and with it MongoDB) in favour of plain Express.
  revekius removed KeystoneJS and integrated the Wordpress REST API for news
  ([website#34](https://github.com/FAForever/website/pull/34),
  [website#33](https://github.com/FAForever/website/pull/33), merged in August 2016). Visionik had pushed for Wordpress.

See also [ADR-0006](0006-use-wordpress-as-website.md) (Wordpress website) and [ADR-0033](0033-integrate-clan-app-into-main-website.md) (clan app integrated into this website).

### Positive Consequences <!-- optional -->

* more modern website

### Negative Consequences <!-- optional -->

* additional architectural complexity (wordpress remains + new app introduced)
