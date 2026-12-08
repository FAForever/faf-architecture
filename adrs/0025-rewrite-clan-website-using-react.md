# Rewrite Clan website in React

* Status: superseded
* Deciders: Dragonfire
* Date: 03.01.2017

## Context and Problem Statement

The current clan website uses PHP and is outdated in style, data accessing (direct db access instead of API) and authentication (not using OAuth).

## Decision Drivers <!-- optional -->

* React is one of the most popular UI frameworks available

## Considered Options

* Migrate to React
* Stay on PHP

## Decision Outcome

Chosen option: "Migrate to React"

Superseded by [ADR-0033](0033-integrate-clan-app-into-main-website.md).

### Positive Consequences <!-- optional -->

* The clan app used the Java API and logged users in via OAuth instead of accessing the database directly
* It could be developed and deployed separately from the client

### Negative Consequences <!-- optional -->

* One more separately deployed app, which later became unmaintained (see [ADR-0033](0033-integrate-clan-app-into-main-website.md))