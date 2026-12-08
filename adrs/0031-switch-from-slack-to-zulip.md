# Switch from Slack to Zulip

* Status: accepted
* Deciders: Brutus5000
* Date: 10.07.2019

## Context and Problem Statement

Slack was the central developer chat of FAF since 2014 (see [ADR-0013](0013-use-slack-as-central-developer-chat.md)). Its paid plan was sponsored by Visionik, who
downgraded the workspace to the free plan on 22.10.2017 because of the running costs (around 350 USD per month).

With the free plan only the most recent 10,000 messages of the whole workspace remained visible. Since FAF had a very
active workspace, discussions disappeared within days or weeks. Moderators had to tell every newcomer that channels
might look empty, developers lost technical information they needed, and decisions could not be looked up anymore.

From 10.2017 on, a move to a self-hosted Mattermost was planned. Sheeo set up a Mattermost instance and even imported
the Slack archive, but the migration never happened. The instance was not hosted on FAF infrastructure, had unstable
mobile apps and required its own PostgreSQL database. By 06.2019 people were still asking when the switch would happen.

## Decision Drivers

* Full, searchable message history, including the history of the Slack years
* No or low running costs
* No additional hosting and operations effort for the small DevOps team; the chat must survive an outage of the FAF
  server
* Moderation features: restricting who can create or archive channels
* Usable desktop and mobile apps
* Open source software is preferred

## Considered Options

* Zulip Cloud (free Standard plan for open source projects)
* Self-hosted Mattermost (open source edition)
* Stay on Slack (free plan, or pay for a Slack plan again)

## Decision Outcome

Chosen option: "Zulip Cloud", because it offered unlimited history and the paid feature set for free to open source
projects, can import the Slack history, and requires no hosting by FAF.

The open source edition of Mattermost was rejected because it does not allow to restrict channel creation and archiving
to admins, which was considered unacceptable given previous trolling. A Mattermost cloud offer for non-profits and a
paid Slack plan were seen as possible, but would have reintroduced costs. Self-hosting either Mattermost or Zulip would
have added work and would have taken the chat down together with the FAF server.

Katharsas suggested Zulip in Slack on 29.06.2019, and Brutus5000 pointed out that Zulip Cloud Standard is free for open
source projects. Brutus5000 set up [faforever.zulipchat.com](https://faforever.zulipchat.com), imported the Slack
export (back to 02.11.2014, except for a gap of three days caused by import issues) and opened it on 10.07.2019. The
Zulip support had to enable the open source plan afterwards, until then the imported history was hidden behind the free
plan limit.

### Positive Consequences

* The complete chat history since the beginning of Slack is available and searchable again
* Topics within streams allow following or muting single discussions and keep parallel conversations apart
* No hosting effort and no costs for FAF
* Integrations (GitHub, RSS feeds of the forum) could be re-created as Zulip bots

### Negative Consequences

* The topic-based model has a steep learning curve; many contributors (including long-time developers) disliked the
  UI and the mobile app at the beginning, and some refused to use it
* The free cloud plan depends on Zulip's open source sponsorship, and Zulip accounts are not linked to FAF accounts
* Private Slack channels and avatars were not migrated and had to be re-created by hand
