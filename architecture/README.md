# FAF system landscape

_Draft, derived from the [gitops-stack](https://github.com/FAForever/gitops-stack) and the [ADRs](../adrs/README.md). Last update: 08.12.2026_

This document describes FAF from several views. Each view answers one question, so no single diagram
has to show everything:

1. [Landscape](#1-landscape): what exists?
2. [Dependency matrix](#2-dependency-matrix): who uses which shared infrastructure?
3. [Scenarios](#3-scenarios): how do the parts work together?
4. [Deployment](#4-deployment): where does it run?

Shared infrastructure (MariaDB, RabbitMQ, Hydra, Infisical, ...) is shown as a layer and in the matrix,
**not** as arrows. Arrows only appear in the scenarios, where few services are involved.

## 1. Landscape

```mermaid
block-beta
  columns 4

  block:clients:4
    columns 6
    c_h["👤 Player & browser"]:6
    client["FAF client"] ice["ICE adapter"] game["Forged Alliance"] web["Website · forum · wiki"] webclient["Webclient"] gw["Galactic War client"]
  end

  block:edge:4
    columns 3
    e_h["🌐 Edge"]:3
    cf["Cloudflare (proxy, TURN)"] traefik["Traefik"] broker["Message broker"]
  end

  block:gameplay:1
    columns 1
    g_h["🎮 Gameplay"]
    lobby["Lobby server"] player["Player service"] league["League service"] icebreaker["Icebreaker"] replay["Replay server"] telemetry["Telemetry server"] policy["Policy server"]
  end
  block:data:1
    columns 1
    d_h["📦 Content & data"]
    api["FAF API"] content["Content server"] legacy["Legacy deployment"] dbmig["DB migrations"]
  end
  block:identity:1
    columns 1
    i_h["🔑 Identity"]
    hydra["Ory Hydra"] usersrv["User service"]
  end
  block:community:1
    columns 1
    co_h["💬 Community"]
    website["Website + Wordpress"] nodebb["NodeBB"] wikijs["Wiki.js"] ergochat["Ergochat"] qai["QAI"] voting["Voting"] tournaments["Tournaments"] daily["FAF Daily"]
  end

  block:platform:4
    columns 5
    p_h["🗄️ Platform"]:5
    mariadb[("MariaDB")] postgres[("PostgreSQL")] mongodb[("MongoDB")] rabbitmq{{"RabbitMQ"}} geoip["GeoIP"]
  end

  block:ops:4
    columns 5
    o_h["⚙️ Operations"]:5
    k8s["Kubernetes + ArgoCD"] infisical["Infisical"] keel["Keel · Renovate"] mon["Loki · Grafana"] mailjet["Mailjet"]
  end

  classDef header fill:none,stroke:none,font-weight:bold
  class c_h,e_h,g_h,d_h,i_h,co_h,p_h,o_h header
```

### Service catalog

Type: 🛠️ self-developed · 🔌 3rd-party app with FAF-developed plugins or scripts · 🧩 3rd-party app without FAF-developed code (configuration and 3rd-party plugins only)

Public endpoints are subdomains of `faforever.com` (prod) and `faforever.xyz` (test).

| Service | Type | Purpose | Tech | Public endpoint | Repo |
|---|---|---|---|---|---|
| **Gameplay** | ---------- | ---------- | ---------- | ---------- | ---------- |
| Lobby server | 🛠️ Self-developed | Game hosting, matchmaking, ratings | Python | none (via message broker) | [server](https://github.com/FAForever/server) |
| Message broker | 🛠️ Self-developed | Websocket gateway between clients and backend services | Java, Quarkus | `ws`, `lobby` | [faf-message-broker](https://github.com/FAForever/faf-message-broker) |
| Player service | 🛠️ Self-developed | First attempt to split features out of the lobby server | Java | – | [faf-player-service](https://github.com/FAForever/faf-player-service) |
| League service | 🛠️ Self-developed | League scores and divisions | Python | – | [faf-league-service](https://github.com/FAForever/faf-league-service) |
| Policy server | 🛠️ Self-developed | Anti-smurfing checks at login | Python | – | [faf-policy-server](https://github.com/FAForever/faf-policy-server) |
| Icebreaker | 🛠️ Self-developed | ICE/TURN server broker for the ICE adapter | Kotlin | `api` (`/ice`) | [faf-icebreaker](https://github.com/FAForever/faf-icebreaker) |
| Telemetry server | 🛠️ Self-developed | ICE connectivity telemetry | Kotlin | `ice-telemetry` | [faf-telemetry-server](https://github.com/FAForever/faf-telemetry-server) |
| Replay server | 🛠️ Self-developed | Receives and stores live replays | Rust | `replay-ws` | [faf-rust-replayserver](https://github.com/FAForever/faf-rust-replayserver) |
| **Content & data** | ---------- | ---------- | ---------- | ---------- | ---------- |
| FAF API | 🛠️ Self-developed | REST/JSON:API for all FAF data, uploads, deployments | Java, Spring | `api` | [faf-java-api](https://github.com/FAForever/faf-java-api) |
| Content server | 🧩 3rd party | Serves maps, mods, replays, game files | nginx | `content`, `replay` | – |
| Legacy deployment | 🛠️ Self-developed | Deploys coop missions and maps | Kotlin scripts (k8s jobs) | – | – |
| DB migrations | 🛠️ Self-developed | MariaDB schema (Flyway) | SQL | – | [db](https://github.com/FAForever/db) |
| **Identity** | ---------- | ---------- | ---------- | ---------- | ---------- |
| Ory Hydra | 🧩 3rd party | OAuth2/OIDC server (login UI is the user service) | Go | `hydra` | – |
| User service | 🛠️ Self-developed | Login, consent, registration, account self service | Kotlin | `user` | [faf-user-service](https://github.com/FAForever/faf-user-service) |
| **Community** | ---------- | ---------- | ---------- | ---------- | ---------- |
| Website | 🛠️ Self-developed | Main website, clans | JavaScript, Express | `www`, `clans` | [website](https://github.com/FAForever/website) |
| Wordpress | 🧩 3rd party | News backend for the website, with 3rd-party plugins | PHP | `direct` | – |
| NodeBB | 🔌 3rd party + FAF plugin | Forum, SSO plugin for FAF login | Node.js | `forum` | [nodebb-plugin-sso-oauth-faforever](https://github.com/FAForever/nodebb-plugin-sso-oauth-faforever) |
| phpBB3 archive | 🧩 3rd party | Static archive of the old forum | static HTML | `forums` | – |
| Wiki.js | 🧩 3rd party | Wiki (OIDC login via Hydra) | Node.js | `wiki` | – |
| Ergochat | 🔌 3rd party + FAF plugin | IRC chat, auth script checks logins against the user service | Go | `chat` | auth script in [gitops-stack](https://github.com/FAForever/gitops-stack/tree/main/apps/ergochat) |
| QAI | 🛠️ Self-developed | IRC bot | C# | – | [faf-qai](https://github.com/FAForever/faf-qai) |
| Voting | 🛠️ Self-developed | Voting frontend | HTML/JS | `voting` | [faf-voting](https://github.com/FAForever/faf-voting) |
| Webclient | 🛠️ Self-developed | Browser client | TypeScript | `webclient` | [faf-webclient](https://github.com/FAForever/faf-webclient) |
| Tournaments | 🛠️ Self-developed | Tournament management | JavaScript | `tournaments` | [faf-tournaments](https://github.com/FAForever/faf-tournaments) |
| FAF Daily | 🛠️ Self-developed | Community fun project: daily "guess the unit" game | TypeScript | `daily` | [daily](https://github.com/FAForever/daily) |
| **Clients** | ---------- | ---------- | ---------- | ---------- | ---------- |
| FAF client | 🛠️ Self-developed | Desktop client | Java, JavaFX | – | [downlords-faf-client](https://github.com/FAForever/downlords-faf-client) |
| ICE adapter | 🛠️ Self-developed | P2P connection proxy for the game | Java | – | [java-ice-adapter](https://github.com/FAForever/java-ice-adapter) |
| Galactic War client | 🛠️ Self-developed | Galactic War (in development) | Godot, Go ICE adapter | – | [faf-gw-client](https://github.com/FAForever/faf-gw-client) |

> ❓ To verify: is the Galactic War backend deployed yet (it's not in the gitops-stack)?

## 2. Dependency matrix

Who uses which shared component, derived from the Helm values in the gitops-stack. Database columns name the
database (schema) a service connects to.
A matrix scales where a graph turns into a hairball.

| Service | MariaDB | PostgreSQL | MongoDB | RabbitMQ | Hydra | Other |
|---|---|---|---|:-:|:-:|---|
| faf-api | `faf_lobby`, `faf-league` | | | ● | ● | content storage, Mailjet, Cloudflare, NodeBB |
| faf-lobby-server | `faf_lobby` | | | ● | ● | policy server |
| faf-message-broker | | `faf-messages` | | ● | ● | policy server |
| faf-user-service | `faf_lobby` | | | ● | ● | NodeBB, Wiki.js, Mailjet |
| faf-icebreaker | `faf-icebreaker` | | | ● | ● | GeoIP, Cloudflare TURN, Xirsys, Loki |
| faf-league-service | `faf-league` | | | ● | | |
| faf-player-service | `faf_lobby` | | | ● | | GeoIP |
| faf-replay-server | `faf_lobby` | | | | | replay storage |
| faf-policy-server | `faf_lobby` | | | | | |
| faf-db-migrations | `faf_lobby` | | | | | owns the `faf_lobby` schema (Flyway) |
| faf-legacy-deployment | `faf_lobby` | | | | | |
| ory-hydra | | `ory-hydra` | | | – | |
| ergochat | `ergochat` (chat history) | | | | ● | |
| nodebb | | | `nodebb` | | ● | FAF API |
| wikijs | | `wikijs` | | | ● | |
| wordpress | `fafwordpress` | | | | | |
| faf-website | | | | | | Wordpress, FAF API ❓ |
| faf-webclient | | | | | ● | tournaments |
| faf-tournaments | | | | | ● | |
| faf-voting | | | | | ● | FAF API ❓ |
| faf-qai | | | | | | Ergochat ❓ |
| faf-telemetry-server | | | | | | |

> `faf_lobby` is the shared main database, used by 8 services. Next step: split it into **W**rite/**R**ead per table group, to check the manifesto rule
> "1 writer, many readers per table".

## 3. Scenarios

### 3.1 Login (OAuth2)

```mermaid
sequenceDiagram
    autonumber
    actor P as Player
    participant C as FAF client
    participant H as Ory Hydra
    participant U as User service
    participant DB as MariaDB

    C->>H: Authorization request (PKCE)
    H->>U: Redirect to login
    P->>U: Username + password
    U->>DB: Verify credentials, bans
    U->>H: Accept login + consent
    H-->>C: Authorization code
    C->>H: Exchange code
    H-->>C: Access token (JWT) + refresh token
```

### 3.2 Connecting to the lobby

Since [ADR-0066](../adrs/0066-introduce-faf-message-broker.md), clients no longer talk to the lobby server directly.

```mermaid
sequenceDiagram
    autonumber
    participant C as FAF client
    participant CF as Cloudflare / Traefik
    participant B as Message broker
    participant H as Ory Hydra
    participant MQ as RabbitMQ
    participant L as Lobby services

    C->>CF: Websocket (ws.faforever.com)
    CF->>B: forward
    B->>H: Verify JWT (scope "lobby")
    C->>B: Client message
    B->>B: Validate against JSON schema
    B->>MQ: Publish
    MQ->>L: Consume
    L->>MQ: Reply / push event
    MQ->>B: Deliver to session / player / all
    B-->>C: Message
```

### 3.3 Playing a game

```mermaid
sequenceDiagram
    autonumber
    participant C as FAF client
    participant L as Lobby server
    participant I as ICE adapter (Java)
    participant IB as Icebreaker
    participant T as Cloudflare TURN
    participant P as Other players' ICE adapters
    participant G as Forged Alliance
    participant R as Replay server
    participant TS as Telemetry server

    C->>L: Host / join / matchmaker (via broker)
    L-->>C: Game launch info
    C->>I: Start ICE adapter
    I->>IB: Get ICE servers + TURN credentials
    C->>G: Launch game (connects to local ICE adapter)
    I<<->>P: P2P connection (direct)
    I<<->>T: P2P connection (relayed)
    T<<->>P: Relay
    I->>TS: Connection telemetry
    G->>R: Stream replay
    G->>I: Game results
    I->>C: Game results
    C->>L: Game results (via broker)
```

### 3.4 After the game

```mermaid
sequenceDiagram
    autonumber
    participant L as Lobby server
    participant DB as MariaDB
    participant MQ as RabbitMQ
    participant LS as League service
    participant R as Replay server
    participant API as FAF API
    participant W as Clients & website

    L->>DB: Store game, players, rating changes
    L->>MQ: Publish game result
    MQ->>LS: Consume, update league scores
    LS->>DB: Store league scores
    R->>DB: Store replay metadata
    W->>API: Request stats, replays, ratings
    API->>DB: Query
    API-->>W: Stats, replays, ratings
```


## 4. Deployment

```mermaid
flowchart LR
    gh["GitHub<br/>gitops-stack"] -->|develop| argotest["ArgoCD (test)"]
    gh -->|main| argoprod["ArgoCD (prod)"]
    inf["Infisical"] -.secrets.-> test & prod
    argotest --> test
    argoprod --> prod

    subgraph test["Test cluster · faforever.xyz"]
        direction TB
        t1["faf-apps"] ~~~ t2["faf-infra"] ~~~ t3["faf-ops"]
    end

    subgraph prod["Prod cluster · faforever.com"]
        direction TB
        p1["faf-apps"] ~~~ p2["faf-infra"] ~~~ p3["faf-ops"]
    end

    cf["Cloudflare"] --> test & prod
```

| Namespace | Contents |
|---|---|
| `faf-apps` | FAF services and the 3rd-party apps they rely on |
| `faf-infra` | MariaDB, PostgreSQL, MongoDB |
| `faf-ops` | Infisical operator, Keel, monitoring |
| `argocd`, `traefik`, `storage`, ... | cluster-wide services |
