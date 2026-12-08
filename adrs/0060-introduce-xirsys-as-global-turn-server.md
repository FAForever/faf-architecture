# Introduce Xirsys as Global TURN server

* Status: accepted
* Deciders: Brutus5000
* Date: 28.10.2023

## Context and Problem Statement

Players that cannot connect directly to each other need a TURN server that relays their game traffic (see [ADR-0020](0020-introduce-ice-adapter.md)).
FAF operated its own coturn servers for that. In October 2023 these servers became a target of DDoS attacks, so many
games, especially those with more players, could not be started. Defending self-hosted servers against DDoS was not
possible with the means FAF had at its hosting provider.

## Decision Drivers

* TURN must stay reachable even when FAF is under attack
* Players all over the world should have a TURN server nearby
* Affordable for a community project financed by donations
* Statistics about STUN and TURN usage and traffic

## Considered Options

* Xirsys as managed global TURN provider
* Keep operating only self-hosted coturn servers

## Decision Outcome

Chosen option: "Xirsys as managed global TURN provider"

On 27.10.2023 Brutus5000 proposed [Xirsys](https://www.xirsys.com/) in the Zulip topic "Managed Coturn": about 40€ per
month for 50 GB of relayed TURN traffic, STUN for free, servers in eleven regions (including Australia, South America,
Asia and South Africa) and a dashboard with usage statistics. A provider earns its money by being reachable, so it was
expected to handle attacks better than FAF could.

Xirsys requires credentials per channel, which led to the FAF icebreaker (see [ADR-0059](0059-introduce-faf-icebreaker.md)). Xirsys support was part of the
first icebreaker version that was deployed in the night to 28.10.2023 and tested with Sheikah on the same night.
After the FAF client release 2023.11.0, the other new-style coturns were disabled on 05.11.2023 to route players
through Xirsys. The free developer tier was used up on 11.11.2023, after which FAF switched to a paid plan.

### Positive Consequences

* A DDoS-resistant TURN option with worldwide servers; since July 2024 the icebreaker selects the closest Xirsys region
  based on the users geolocation
* Usage statistics showed for the first time how STUN and TURN were actually used

### Negative Consequences

* Traffic based pricing (0.50 USD per GB above the plan) makes costs unpredictable. In February and March 2026 traffic
  rose to more than 500 GB per month with hundreds of USD in overage charges without a clear cause, and Xirsys was
  disabled on 13.03.2026 ([gitops-stack@dd08407](https://github.com/FAForever/gitops-stack/commit/dd08407a6f)).
  Since then FAF relies on self-hosted TURN servers again, protected by dynamic firewall whitelisting
  ([faf-icebreaker#147](https://github.com/FAForever/faf-icebreaker/pull/147)).
* The Xirsys API was unreliable at times (error responses without JSON content type or with invalid JSON), and in July
  2025 the account was suspended for a day without explanation
* Only a tiny share of sessions (below 1%) used TURN, far below the 10-15% that is typical according to Xirsys. This
  pointed to problems in the ice4j-based ICE adapter (see [ADR-0054](0054-rewrite-ice-adapter-in-kotlin.md) and [ADR-0064](0064-rewrite-ice-adapter-in-go.md)).
* Xirsys was disabled and re-enabled several times: from 25.11.2023 to 07.01.2024, and after the planned switch to
  Cloudflare (see [ADR-0061](0061-introduce-cloudflare-turn-as-global-turn-server.md)) from 29.11.2024 until it was re-enabled for STUN on 21.02.2025 and for TURN on 06.03.2025
