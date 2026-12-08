# Archive phpBB3 forum as static HTML

* Status: accepted
* Deciders: Brutus5000
* Date: 05.04.2021

## Context and Problem Statement

With the switch to NodeBB (see [ADR-0037](0037-switch-from-phpbb3-to-nodebb.md)) the new forum went live in August 2020. The content of the old phpBB3 forum
was deliberately not migrated: the old category structure, the unverified forum accounts (no link to FAF accounts) and
outdated content were not wanted in the new forum. Still, the old forum contains years of community knowledge (guides,
mod and map threads, development history) that is referenced from many places.

The old forum kept running as before: a phpBB 3.0 installation on PHP 5 with a MySQL database, which was one of the
main reasons for the switch in the first place. Attempts to make it read-only failed. A big red "do not post here"
banner was added instead, but people still posted in it in 2021.

## Decision Drivers

* Keep the old content publicly readable
* Get rid of an outdated, insecure PHP 5 application and its database
* Stop people from posting in a forum that nobody watches anymore
* Minimal maintenance effort

## Considered Options

* Keep running phpBB3 in read-only mode
* Migrate the old content into NodeBB
* Replace phpBB3 with a static HTML copy
* Shut it down without archive

## Decision Outcome

Chosen option: "Replace phpBB3 with a static HTML copy", because it preserves public content while removing the
application entirely. Making phpBB3 read-only did not work, and a migration had already been ruled out for [ADR-0037](0037-switch-from-phpbb3-to-nodebb.md).

Before the shutdown the moderation team was given a last call (31.03.2021) to back up reports from the hidden
moderation areas. The forum was then crawled into static HTML files, and in
[faf-stack#165](https://github.com/FAForever/faf-stack/pull/165), merged on 05.04.2021, the `faf-phpbb3` container
(PHP 5) was replaced by a plain nginx container `faf-phpbb3-archive` serving these files on forums.faforever.com.

### Positive Consequences

* One outdated PHP application less to run and secure
* No more posts in the old forum
* Old public content stays available under the same domain

### Negative Consequences

* All hidden content (moderation areas, reports) is gone
* Existing links (bookmarks, links in the new forum) broke, because the crawler replaced the `.php?...` URLs with
  file names containing random suffixes
* Search and all other dynamic features don't work anymore; searching requires an external search engine
