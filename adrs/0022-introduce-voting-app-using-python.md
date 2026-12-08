# Introduce voting app using Python

* Status: superseded
* Deciders: Softly
* Date: 10.11.2016

## Context and Problem Statement

In order to enable community voting e.g. on council members or map pool feedback, a UI is needed to have users cast
their votes. Users should log in with their FAF account, which the Python API offered via OAuth.

## Decision Drivers <!-- optional -->

* Softly volunteered for the project
* Softly only knows Python
* Python is a standard language in FAF

## Considered Options

* Use Python

No other options were available at that point.

## Decision Outcome

Chosen option: "Use Python"

Softly wrote the voting app (Softvote) in November 2016. It used the API only for the OAuth login; the votes themselves
were stored in Softvote's own database.

Superseded by [ADR-0029](0029-replace-softvote-with-voting-in-java-api.md).
