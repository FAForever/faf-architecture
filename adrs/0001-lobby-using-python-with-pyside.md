# Using Python and PySide for the lobby server

* Status: superseded
* Deciders: ZePilOt
* Date: around 2011

## Context and Problem Statement

To emulate the GPGnet Lobby an application has to be written that allowed long-running TCP sockets.

A technology stack has to be selected.

## Decision Drivers <!-- optional -->

* The developer has skills in Python and PHP.
* Python is very popular
* PHP can not handle long running connections

## Considered Options

* Python with PySide
* C++ / Qt (probably)
* We have no knowledge about other options considered back then.

## Decision Outcome

Chosen option: "Python", there is no further reasoning documented.
The server was built on the Qt networking classes (e.g. QTcpServer) via the PySide bindings.

Superseded by [ADR-0015](0015-replace-qt-with-asyncio-in-lobby-server.md).

### Positive Consequences <!-- optional -->

* Python has a low entry barrier as a programming language
* Python has a garbage collector making development easier
* Qt is a well-known stable set of networking classes
* PySide is a bridge technology.

### Negative Consequences <!-- optional -->

* Python can only run single threaded. Should the server load ever exceed one core, other solutions must be looked at.
* Python has a weak type system (in 2011)
* PySide is badly documented and the further development unclear
* Setting up the stack across different OS architectures is difficult
