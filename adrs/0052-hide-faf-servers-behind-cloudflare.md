# Hide FAF servers behind Cloudflare to protect against DDoS attacks

* Status: accepted
* Deciders: p4block, Brutus5000, Sheikah
* Date: 03.05.2023

## Context and Problem Statement

FAF ran almost all services on a single dedicated server at Hetzner with a public IP address. The domain had used
Cloudflare for DNS since the Slack days (set up by Visionik). Until 2023 its proxy was only enabled for a few HTTP
hosts: the forum, the main website and, from March 2022, `content.faforever.com` as a CDN to speed up patch, map and
mod downloads.

Since 2021 FAF was repeatedly hit by denial of service attacks (e.g. ICMP fragment floods in August 2021, which were
mitigated by dropping ICMP at the Hetzner firewall). From April 2023 the attacks came back nearly every evening at
prime time: players were disconnected from the lobby, games dropped, and the API was flooded. The server only had a
gigabit uplink, which a single attacker could saturate. Once the line is saturated, dropping packets on the server
no longer helps. Filtering had to happen before the traffic reached the server.

At the same time FAF had to move to a new server (fafprod3) because of failing disks. This was a one-time chance to
start with an IP address that no attacker knew.

## Decision Drivers

* Keep FAF playable during attacks
* The attacks only need little bandwidth, so a bigger server or uplink does not help
* Use a provider that can absorb attacks at its edge, and keep the cost low (free or Pro plan)
* The real IP of the new server must never become public, because once it leaks it cannot be hidden again
* Keep the original client IP available to services (geo-IP flags, rate limiting, bans, logging)

## Considered Options

* Hide the new server behind Cloudflare (HTTP) and TCP proxies (non-HTTP), never exposing its IP
* Keep exposing the server directly and harden it (firewall rules, kernel tuning, dropping fragmented packets)
* Cloudflare Spectrum or Enterprise to proxy arbitrary TCP traffic
* Move to a bigger server or uplink

## Decision Outcome

Chosen option: "Hide the new server behind Cloudflare (HTTP) and TCP proxies (non-HTTP), never exposing its IP",
because it was the only option that keeps attack traffic away from the server without enterprise pricing.

On 03.05.2023 p4block proposed using the new server to never let attackers learn its IP. Brutus5000 agreed and
suggested using the coturn servers as TCP proxies until the lobby moves to websockets. The plan of 11.05.2023 was:

* All HTTP(S) services (website, API, user service, content, forum, wiki, …) are proxied by Cloudflare
* The few TCP services (lobby server ports 8001/8002, IRC, replay server) go through a separate proxy (first a Traefik
  TCP proxy and socat on a small VM, then a Hetzner cloud load balancer), so the real server is never addressed
  directly
* No reverse DNS records, and the network configuration of the server is kept out of public repositories
* The self-hosted coturn servers stay on separate machines and stay exposed, because TURN cannot be proxied this way

To keep the client IP, Askaholic added PROXY protocol support to the lobby server
([server#964](https://github.com/FAForever/server/pull/964), merged 15.05.2023). The user service started reading the
`Cf-Connecting-Ip` header ([faf-user-service#122](https://github.com/FAForever/faf-user-service/issues/122)).
Production moved to the hidden server at the end of May 2023. By 09.06.2023 the main server IP was no longer exposed
anywhere, and the attacks shifted to the coturn servers.

Later steps built on this decision:

* October 2023: the largest attack so far flooded the TCP load balancer. Cloudflare only proxies TCP with an enterprise
  plan, so the lobby connection was tunneled through websockets (see [ADR-0058](0058-tunnel-lobby-server-tcp-traffic-through-websockets.md)). Cloudflare rate limiting, managed
  challenges and threat score rules were enabled for the API. Attacks on the coturn servers led to the icebreaker and
  managed TURN providers (see [ADR-0059](0059-introduce-faf-icebreaker.md), [ADR-0060](0060-introduce-xirsys-as-global-turn-server.md) and [ADR-0061](0061-introduce-cloudflare-turn-as-global-turn-server.md)).
* The test server moved to faforever.xyz and was also proxied by Cloudflare, to match production (November 2023).
* February 2025: the remaining TCP ports of IRC were closed, so all chat runs over websockets through Cloudflare (see
  [ADR-0063](0063-disable-tcp-based-irc-usage.md)).
* The firewall of the servers only allows connections from Cloudflare and the load balancer (October 2024).

### Positive Consequences

* The main server is no longer a direct target: attacks are absorbed by Cloudflare, and attackers moved to other
  targets (coturn servers, the TCP load balancer)
* Free caching, better routing for players far from Germany, and traffic analytics for all HTTP services
* Cloudflare's WAF, rate limiting and bot protection can be switched on during attacks ("under attack mode")

### Negative Consequences

The change affected nearly every service, and many things broke along the way:

* All proxied connections arrived from the proxy's IP. Every lobby player got a German flag until the PROXY protocol
  was added. IRC throttled and Z-lined users because everyone came from the same IP, which contributed to the switch
  to Ergochat (see [ADR-0057](0057-switch-from-unrealircd-anope-to-ergochat.md)).
* Login rate limiting used the wrong header (Traefik instead of Cloudflare), so many players were locked out at the
  end of May 2023.
* Wrong flags came back in November 2023 behind the websocket bridge: the lobby server got the IP from
  `X-Forwarded-For`, which did not always contain the real client IP, instead of the Cloudflare header
* Cloudflare bot protection and challenges block non-browser clients. The FAF client, the API, uptime monitoring and
  some community tools received 403 responses or challenge pages during attacks.
* Cloudflare-specific errors (e.g. 524 and 525) and cached 404 responses caused confusing outages that do not show up
  in FAF's own logs
* Every non-HTTP protocol had to be reworked or put behind an extra proxy (lobby, IRC, replay server). The self-hosted
  TURN servers stay exposed.
* FAF now depends on a single external provider: Cloudflare outages and policy decisions (e.g. TCP only with an
  enterprise plan) directly affect it
* Infrastructure became more complex: Cloudflare settings live outside the git repositories, and test environments
  need their own Cloudflare setup to behave like production
