# Introduce Cloudflare TURN as Global TURN server

* Status: accepted
* Deciders: Brutus5000
* Date: 28.11.2024

## Context and Problem Statement

Since November 2023 FAF used Xirsys as managed global TURN provider (see [ADR-0060](0060-introduce-xirsys-as-global-turn-server.md)), brokered by the FAF icebreaker (see
[ADR-0059](0059-introduce-faf-icebreaker.md)). The Xirsys plan cost about 40-45 USD per month for 50 GB of relayed traffic and 0.50 USD per additional GB.

In 2024 Cloudflare released a TURN service as part of Cloudflare Calls (in beta at that time). It runs on Cloudflare's
anycast network and costs 0.05 USD per GB of egress, with the first 1,000 GB per month free and ingress always free,
i.e. a tenth of the Xirsys price. FAF already used Cloudflare for its websites and its DDoS protection (see [ADR-0052](0052-hide-faf-servers-behind-cloudflare.md)).

## Decision Drivers

* Cost of relayed TURN traffic
* Reachability and resilience against DDoS attacks
* Worldwide presence without having to select a region

## Considered Options

* Cloudflare TURN
* Keep Xirsys

## Decision Outcome

Chosen option: "Cloudflare TURN", replacing Xirsys

Brutus5000 brought up the pricing on 20.11.2024 in the Zulip topic "Cloudflare Turn". A known limitation was that
Cloudflare TURN does not support TCP relaying. Brutus5000 added Cloudflare as TURN provider to the icebreaker on
27.11.2024, deployed it on 28.11.2024 with icebreaker 1.0.11 as replacement for Xirsys
([gitops-stack@95e3183](https://github.com/FAForever/gitops-stack/commit/95e31831d3)) and cancelled the Xirsys
subscription.

Within less than a day the Cloudflare dashboard showed about 300 GB of traffic (about 230 GB ingress and 75 GB egress),
during the time of the day with the fewest players. Extrapolated to peak hours, this would have exceeded the free tier
within days. Cloudflare was disabled again on 29.11.2024
([gitops-stack@7658274](https://github.com/FAForever/gitops-stack/commit/7658274ba1)). The traffic could not be
explained; a possible cause was the ICE adapter sending far more STUN requests than needed. On 21.02.2025, during
another DDoS wave against the coturn servers, Cloudflare was enabled again, produced about 350 MB of egress within one
minute and was replaced by Xirsys for STUN on the same day. Since then the Cloudflare integration stays disabled in the
production configuration.

### Positive Consequences

* The icebreaker can hand out Cloudflare TURN servers with per-session credentials and can switch to them by
  configuration when the self-hosted servers are under attack

### Negative Consequences

* The traffic produced with the ice4j-based ICE adapter was not sustainable on Cloudflare, so it could not be used in
  production. Making third-party TURN providers like Cloudflare usable was one of the reasons for the new ICE adapter
  (see [ADR-0064](0064-rewrite-ice-adapter-in-go.md)).
* Cancelling Xirsys before Cloudflare proved itself left FAF without a managed TURN provider until Xirsys was enabled
  again in February and March 2025
* No TCP relaying for players whose networks block UDP
