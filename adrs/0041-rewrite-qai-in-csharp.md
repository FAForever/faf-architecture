# Rewrite QAI in C#

* Status: accepted
* Deciders: Brutus5000
* Date: 23.10.2020

## Context and Problem Statement

FAF runs two chat bots: [QAI](https://github.com/FAForever/QAI), the Python IRC bot in the client chat (see [ADR-0012](0012-use-python-for-qai-irc-bot.md)),
and [Dostya](https://github.com/FAForever/Dostya), a JavaScript Discord bot. Both serve similar purposes for different
audiences.

By 2020 both bots were in a bad state:

* QAI had no maintainer. Its stream detection had broken before and its YouTube/Twitch integration needed rework, its
  logs showed errors, and its configuration and repeated messages were lost whenever the container was recreated
  (faf-stack issue #109).
* Dostya was unmaintained as well, and its code quality was poor: no structure, a single 2400 line JavaScript file, SQL
  statements without prepared statements (open to SQL injection) and no documentation. Developers who looked at it
  rather offered to rewrite it.

A forum call for a chatbot developer/maintainer was posted, and in October 2020 several new developers with C#
background joined the FAF development chat.

## Decision Drivers

* Get maintained bots again, which requires developers willing to work on them
* Merge QAI and Dostya into one application with shared commands for IRC and Discord
* Get rid of a code base with known security issues (SQL injection in Dostya)

## Considered Options

* Fix and keep maintaining QAI (Python) and Dostya (JavaScript) separately
* Rewrite both bots as one application in C#

## Decision Outcome

Chosen option: "Rewrite both bots as one application in C#", because the new C# developers were willing to take over
the chat bots, and neither existing code base was worth keeping.

On 23.10.2020 Brutus5000 proposed to the new C# developers to replace QAI and Dostya, combined into a single application.
The [faf-qai](https://github.com/FAForever/faf-qai) ("QAI reloaded") repository got its initial commits the same day and
was moved into the FAForever organization on 03.11.2020. The core and the Discord side were done by end of 2020, the
commands were ported afterwards. The new bot was added to faf-stack in
[faf-stack#205](https://github.com/FAForever/faf-stack/pull/205) (25.07.2022).

### Positive Consequences

* One bot for IRC and Discord with a shared command system instead of two separate bots
* A structured code base that uses the FAF API for player, replay and map data

### Negative Consequences

* C# is yet another language in the FAF ecosystem, and the bot depends on the few contributors familiar with it: the
  server admins struggled to fix build and runtime issues on their own (e.g. after dependency updates in November 2021
  and after a server move in July 2022)
* The rewrite took a long time until it fully replaced the old bots
