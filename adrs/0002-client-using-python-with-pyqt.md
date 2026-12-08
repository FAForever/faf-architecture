# Using Python and PyQt for the FAF client 

* Status: superseded
* Deciders: ZePilOt
* Date: around 2011

## Context and Problem Statement

The GPGnet client needs to be rewritten and must be a matching implementation of the FAF lobby server.
A technology stack has to be decided.

## Decision Drivers <!-- optional -->

* The developer has skills in Python and PHP.
* Python is very popular

## Considered Options

* Python with PyQt
* C++ / Qt (probably)
* We have no knowledge about other options considered back then.

## Decision Outcome

Chosen option: "Python", there is no further reasoning documented.

Superseded by [ADR-0016](0016-introduce-new-faf-client-using-java-and-javafx.md) (Java client).

### Positive Consequences <!-- optional -->

* Python has a low entry barrier as a programming language
* Python has a garbage collector making development easier
* Qt is a well-known stable set of networking classes
* PyQt is a bridge technology.

### Negative Consequences <!-- optional -->

* Python has a weak type system (in 2011)
* PyQt is badly documented and the further development unclear
* Setting up the stack across different OS architectures is difficult
