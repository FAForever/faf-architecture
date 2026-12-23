# Architecture Decision Records

This folder documents the architecture decisions of FAForever, from the first lobby in 2011 to today. Each record
explains the context of a decision, the options that were considered, what was chosen and what it led to.

Many of the older records were written retroactively from GitHub history, the Wayback Machine and the public
FAF Slack/Zulip history. Records are numbered in chronological order of the decision date. Dates written as
"around YYYY" are approximations.

**68 decisions:** ✅ 45 accepted · ♻️ 19 superseded · ❌ 3 rejected · 📝 1 proposed

| Status | Meaning |
|---|---|
| ✅ accepted | The decision was made and implemented (it may have changed later, see the record) |
| ♻️ superseded | A later decision replaced it |
| ❌ rejected | The decision was tried or proposed, but abandoned |
| 📝 proposed | The decision was made and is being implemented, but not rolled out yet |

## Decisions by year

[2011](#2011) · [2013](#2013) · [2014](#2014) · [2015](#2015) · [2016](#2016) · [2017](#2017) · [2018](#2018) · [2019](#2019) · [2020](#2020) · [2021](#2021) · [2022](#2022) · [2023](#2023) · [2024](#2024) · [2025](#2025) · [2026](#2026)

### 2011

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0001](0001-lobby-using-python-with-pyside.md) | [Using Python and PySide for the lobby server](0001-lobby-using-python-with-pyside.md) | around 2011 | ♻️ superseded by [0015](0015-replace-qt-with-asyncio-in-lobby-server.md) | ZePilOt |
| [0002](0002-client-using-python-with-pyqt.md) | [Using Python and PyQt for the FAF client](0002-client-using-python-with-pyqt.md) | around 2011 | ♻️ superseded by [0016](0016-introduce-new-faf-client-using-java-and-javafx.md) | ZePilOt |
| [0003](0003-using-php-for-user-self-service-and-vault.md) | [Using PHP for user self service and vault](0003-using-php-for-user-self-service-and-vault.md) | around 2011 | ♻️ superseded by [0018](0018-introduce-new-express-js-website.md), [0024](0024-rewrite-python-api-with-java-api.md), [0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md) | ZePilOt |
| [0004](0004-mysql-as-database.md) | [Using MySQL as database](0004-mysql-as-database.md) | around 2011 | ✅ accepted | ZePilOt |
| [0005](0005-use-phpbb3-as-forum.md) | [Using phpBB3 as forum software](0005-use-phpbb3-as-forum.md) | around 2011 | ♻️ superseded by [0037](0037-switch-from-phpbb3-to-nodebb.md) | ZePilOt |
| [0006](0006-use-wordpress-as-website.md) | [Using Wordpress as website](0006-use-wordpress-as-website.md) | around 2011 | ♻️ superseded by [0018](0018-introduce-new-express-js-website.md) | ZePilOt |
| [0007](0007-use-mediawiki-as-wiki.md) | [Using Mediawiki as wiki](0007-use-mediawiki-as-wiki.md) | around 2011 | ♻️ superseded by [0047](0047-switch-from-mediawiki-to-wikijs.md) | ZePilOt |

### 2013

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0008](0008-introduce-mumble-as-voice-chat.md) | [Introduce Mumble as voice chat](0008-introduce-mumble-as-voice-chat.md) | 09.03.2013 | ♻️ superseded by [0034](0034-remove-mumble-voice-chat.md) | ZePilOt, rbroekstra |
| [0009](0009-use-unrealircd-and-anope-for-lobby-chat.md) | [Using UnrealIRCd with Anope as chat server](0009-use-unrealircd-and-anope-for-lobby-chat.md) | 27.05.2013 | ♻️ superseded by [0057](0057-switch-from-unrealircd-anope-to-ergochat.md) | ZePilOt, nozon |
| [0010](0010-introduce-secondary-server.md) | [Introduce secondary server for replay vault and statistics](0010-introduce-secondary-server.md) | 11.08.2013 | ♻️ superseded by [0024](0024-rewrite-python-api-with-java-api.md) | ZePilOt |

### 2014

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0011](0011-use-python-and-xdelta3-for-creating-a-patching-service.md) | [Use Python and xdelta3 for creating a patching service](0011-use-python-and-xdelta3-for-creating-a-patching-service.md) | 24.02.2014 | ♻️ superseded by [0040](0040-replace-faf-legacy-updater-with-api-deployment-features.md) | ZePilOt |
| [0012](0012-use-python-for-qai-irc-bot.md) | [Use Python for QAI (IRC chat bot)](0012-use-python-for-qai-irc-bot.md) | 18.10.2014 | ♻️ superseded by [0041](0041-rewrite-qai-in-csharp.md) | ZePilOt |
| [0013](0013-use-slack-as-central-developer-chat.md) | [Use Slack as central developer chat](0013-use-slack-as-central-developer-chat.md) | 02.11.2014 | ♻️ superseded by [0031](0031-switch-from-slack-to-zulip.md) | Visionik, Sheeo |

### 2015

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0014](0014-use-nginx-as-reverse-proxy.md) | [Use Nginx as reverse proxy](0014-use-nginx-as-reverse-proxy.md) | 11.01.2015 | ♻️ superseded by [0032](0032-switch-from-nginx-reverse-proxy-to-traefik.md) | Sheeo |
| [0015](0015-replace-qt-with-asyncio-in-lobby-server.md) | [Replace Qt (PySide) with asyncio in Lobby server](0015-replace-qt-with-asyncio-in-lobby-server.md) | 06.02.2015 | ✅ accepted | Sheeo |
| [0016](0016-introduce-new-faf-client-using-java-and-javafx.md) | [Introduce new FAF client using Java and JavaFX](0016-introduce-new-faf-client-using-java-and-javafx.md) | 26.03.2015 | ✅ accepted | Downlord, Brutus5000 |
| [0017](0017-introduce-python-based-api.md) | [Introduce Python based API](0017-introduce-python-based-api.md) | 01.04.2015 | ♻️ superseded by [0024](0024-rewrite-python-api-with-java-api.md) | Sheeo, Eximius |
| [0018](0018-introduce-new-express-js-website.md) | [Introduce new Express/JS based Website with Wordpress as news backend](0018-introduce-new-express-js-website.md) | 12.07.2015 | ✅ accepted | Sheeo, Blodir |
| [0019](0019-use-docker-and-docker-compose.md) | [Use Docker & Docker compose](0019-use-docker-and-docker-compose.md) | 11.09.2015 | ♻️ superseded by [0053](0053-switch-from-docker-compose-to-k8s.md) | Sheeo |

### 2016

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0020](0020-introduce-ice-adapter.md) | [Introduce ice adapter](0020-introduce-ice-adapter.md) | 14.09.2016 | ♻️ superseded by [0030](0030-rewrite-ice-adapter-in-java.md) | Downlord, muellni |
| [0021](0021-use-flyway-for-database-schema-management.md) | [Use Flyway for database schema management](0021-use-flyway-for-database-schema-management.md) | 15.09.2016 | ✅ accepted | Downlord |
| [0022](0022-introduce-voting-app-using-python.md) | [Introduce voting app using Python](0022-introduce-voting-app-using-python.md) | 10.11.2016 | ♻️ superseded by [0029](0029-replace-softvote-with-voting-in-java-api.md) | Softly |
| [0023](0023-introduce-oauth-login-for-clients-with-api-as-identity-server.md) | [Introduce OAuth login for clients with API as identity server](0023-introduce-oauth-login-for-clients-with-api-as-identity-server.md) | 20.12.2016 | ♻️ superseded by [0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md) | Downlord, Brutus5000 |
| [0024](0024-rewrite-python-api-with-java-api.md) | [Rewrite Python API with Java API](0024-rewrite-python-api-with-java-api.md) | 22.12.2016 | ✅ accepted | Downlord, Brutus5000 |

### 2017

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0025](0025-rewrite-clan-website-using-react.md) | [Rewrite Clan website in React](0025-rewrite-clan-website-using-react.md) | 03.01.2017 | ♻️ superseded by [0033](0033-integrate-clan-app-into-main-website.md) | Dragonfire |
| [0026](0026-delta-patching-with-bireus.md) | [Delta patching with Bireus](0026-delta-patching-with-bireus.md) | 04.01.2017 | ❌ rejected | Brutus5000 |
| [0027](0027-rewrite-lobby-server-in-java.md) | [Rewrite lobby server in Java](0027-rewrite-lobby-server-in-java.md) | 05.01.2017 | ❌ rejected | Downlord, Brutus5000 |
| [0028](0028-introduce-faf-java-commons.md) | [Introduce faf-java-commons](0028-introduce-faf-java-commons.md) | 06.02.2017 | ✅ accepted | Downlord |

### 2018

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0029](0029-replace-softvote-with-voting-in-java-api.md) | [Replace Softvote with voting in the Java API](0029-replace-softvote-with-voting-in-java-api.md) | 30.01.2018 | ✅ accepted | axel12, Rackover, Downlord, Brutus5000 |
| [0030](0030-rewrite-ice-adapter-in-java.md) | [Rewrite ice adapter in Java](0030-rewrite-ice-adapter-in-java.md) | 20.06.2018 | ✅ accepted | Geosearchef, muellni |

### 2019

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0031](0031-switch-from-slack-to-zulip.md) | [Switch from Slack to Zulip](0031-switch-from-slack-to-zulip.md) | 10.07.2019 | ✅ accepted | Brutus5000 |
| [0032](0032-switch-from-nginx-reverse-proxy-to-traefik.md) | [Switch from Nginx reverse proxy to Traefik](0032-switch-from-nginx-reverse-proxy-to-traefik.md) | 22.07.2019 | ✅ accepted | Brutus5000 |
| [0033](0033-integrate-clan-app-into-main-website.md) | [Integrate Clan app into main website](0033-integrate-clan-app-into-main-website.md) | 20.10.2019 | ✅ accepted | Rackover, Brutus5000 |
| [0034](0034-remove-mumble-voice-chat.md) | [Remove Mumble voice chat](0034-remove-mumble-voice-chat.md) | 17.12.2019 | ✅ accepted | Brutus5000 |

### 2020

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0035](0035-switch-os-to-nixos-with-zfs.md) | [Switch OS to NixOS with ZFS](0035-switch-os-to-nixos-with-zfs.md) | 05.01.2020 | ✅ accepted | p4block |
| [0036](0036-introduce-rabbitmq-for-faf-lobby.md) | [Introduce RabbitMQ for FAF lobby](0036-introduce-rabbitmq-for-faf-lobby.md) | 20.06.2020 | ✅ accepted | Downlord, Brutus5000 |
| [0037](0037-switch-from-phpbb3-to-nodebb.md) | [Switch from phpBB3 to NodeBB](0037-switch-from-phpbb3-to-nodebb.md) | 24.06.2020 | ✅ accepted | Brutus5000 |
| [0038](0038-introduce-faf-league-server.md) | [Introduce FAF League server](0038-introduce-faf-league-server.md) | 05.07.2020 | ✅ accepted | cleborys, BlackYps |
| [0039](0039-split-up-monolithic-sql-database-schema.md) | [Split up monolithic SQL database schema](0039-split-up-monolithic-sql-database-schema.md) | 03.09.2020 | ✅ accepted | Brutus5000 |
| [0040](0040-replace-faf-legacy-updater-with-api-deployment-features.md) | [Replace faf-legacy-updater with API deployment features](0040-replace-faf-legacy-updater-with-api-deployment-features.md) | 16.10.2020 | ✅ accepted | Brutus5000 |
| [0041](0041-rewrite-qai-in-csharp.md) | [Rewrite QAI in C#](0041-rewrite-qai-in-csharp.md) | 23.10.2020 | ✅ accepted | Brutus5000 |
| [0042](0042-rewrite-replay-server-in-rust.md) | [Rewrite replay server in Rust](0042-rewrite-replay-server-in-rust.md) | 14.11.2020 | ✅ accepted | Wesmania |
| [0043](0043-migrate-from-mysql-5-7-to-mariadb.md) | [Migrate from MySQL 5.7 to MariaDB](0043-migrate-from-mysql-5-7-to-mariadb.md) | 26.12.2020 | ✅ accepted | Brutus5000 |

### 2021

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0044](0044-change-replay-compression-from-zip-to-zstd.md) | [Change replay compression from Zip to ZStd](0044-change-replay-compression-from-zip-to-zstd.md) | 20.01.2021 | ✅ accepted | Brutus5000 |
| [0045](0045-archive-phpbb3-forum-as-static-html.md) | [Archive phpBB3 forum as static HTML](0045-archive-phpbb3-forum-as-static-html.md) | 05.04.2021 | ✅ accepted | Brutus5000 |
| [0046](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md) | [Replace API as identity server with Ory Hydra and FAF User Service](0046-replace-api-as-identity-server-with-ory-hydra-and-faf-user-service.md) | 03.06.2021 | ✅ accepted | Brutus5000 |
| [0047](0047-switch-from-mediawiki-to-wikijs.md) | [Switch from Mediawiki to WikiJS](0047-switch-from-mediawiki-to-wikijs.md) | 12.12.2021 | ✅ accepted | p4block |

### 2022

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0048](0048-replace-mautic-with-mjml-templating-and-api-logic.md) | [Replace Mautic with mjml templating and API logic](0048-replace-mautic-with-mjml-templating-and-api-logic.md) | 07.02.2022 | ✅ accepted | Brutus5000 |
| [0049](0049-introduce-faf-telemetry-server.md) | [Introduce faf telemetry server](0049-introduce-faf-telemetry-server.md) | 17.09.2022 | ✅ accepted | Brutus5000 |
| [0050](0050-introduce-loki-and-promtail-for-log-management.md) | [Introduce Loki and Promtail for log management](0050-introduce-loki-and-promtail-for-log-management.md) | 20.11.2022 | ✅ accepted | Sheikah |

### 2023

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0051](0051-replace-postal-with-mailjet.md) | [Replace Postal with Mailjet](0051-replace-postal-with-mailjet.md) | 26.03.2023 | ✅ accepted | Brutus5000 |
| [0052](0052-hide-faf-servers-behind-cloudflare.md) | [Hide FAF servers behind Cloudflare to protect against DDoS attacks](0052-hide-faf-servers-behind-cloudflare.md) | 03.05.2023 | ✅ accepted | p4block, Brutus5000, Sheikah |
| [0053](0053-switch-from-docker-compose-to-k8s.md) | [Switch from Docker Compose to K8s](0053-switch-from-docker-compose-to-k8s.md) | 26.05.2023 | ✅ accepted | Brutus5000 |
| [0054](0054-rewrite-ice-adapter-in-kotlin.md) | [Rewrite ice adapter in Kotlin](0054-rewrite-ice-adapter-in-kotlin.md) | 27.08.2023 | ❌ rejected | Brutus5000 |
| [0055](0055-use-infisical-as-secret-manager.md) | [Use infisical as secret manager](0055-use-infisical-as-secret-manager.md) | 17.09.2023 | ✅ accepted | Brutus5000 |
| [0056](0056-introduce-argocd-for-gitops-management.md) | [Introduce ArgoCD for GitOps management](0056-introduce-argocd-for-gitops-management.md) | 20.09.2023 | ✅ accepted | Brutus5000 |
| [0057](0057-switch-from-unrealircd-anope-to-ergochat.md) | [Switch from UnrealIrcd/Anope to Ergochat](0057-switch-from-unrealircd-anope-to-ergochat.md) | 05.10.2023 | ✅ accepted | Brutus5000 |
| [0058](0058-tunnel-lobby-server-tcp-traffic-through-websockets.md) | [Tunnel lobby server TCP traffic through websockets](0058-tunnel-lobby-server-tcp-traffic-through-websockets.md) | 09.10.2023 | ✅ accepted | Brutus5000 |
| [0059](0059-introduce-faf-icebreaker.md) | [Introduce FAF Icebreaker](0059-introduce-faf-icebreaker.md) | 28.10.2023 | ✅ accepted | Brutus5000 |
| [0060](0060-introduce-xirsys-as-global-turn-server.md) | [Introduce Xirsys as Global TURN server](0060-introduce-xirsys-as-global-turn-server.md) | 28.10.2023 | ✅ accepted | Brutus5000 |

### 2024

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0061](0061-introduce-cloudflare-turn-as-global-turn-server.md) | [Introduce Cloudflare TURN as Global TURN server](0061-introduce-cloudflare-turn-as-global-turn-server.md) | 28.11.2024 | ✅ accepted | Brutus5000 |

### 2025

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0062](0062-use-github-sso-for-grafana.md) | [Use Github SSO for Grafana](0062-use-github-sso-for-grafana.md) | 19.01.2025 | ✅ accepted | Brutus5000 |
| [0063](0063-disable-tcp-based-irc-usage.md) | [Disable tcp based IRC usage (websocket only)](0063-disable-tcp-based-irc-usage.md) | 20.02.2025 | ✅ accepted | Brutus5000 |
| [0064](0064-rewrite-ice-adapter-in-go.md) | [Rewrite ice adapter in Go](0064-rewrite-ice-adapter-in-go.md) | 25.02.2025 | ✅ accepted | Brutus5000 |
| [0065](0065-use-tilt-for-integration-testing-of-gitops-stack.md) | [Use Tilt for integration testing of the gitops-stack](0065-use-tilt-for-integration-testing-of-gitops-stack.md) | 23.12.2025 | ✅ accepted | Sheikah, Brutus5000 |

### 2026

| # | Decision | Date | Status | Deciders |
|---|---|---|---|---|
| [0066](0066-introduce-faf-message-broker.md) | [Introduce FAF message broker as gateway between clients and backend services](0066-introduce-faf-message-broker.md) | 11.10.2026 | ✅ accepted | Sheikah, Brutus5000 |
| [0067](0067-introduce-faf-player-service.md) | [Introduce FAF player service and move player state communication out of the lobby server](0067-introduce-faf-player-service.md) | 24.10.2026 | ✅ accepted | Sheikah |
| [0068](0068-introduce-faf-game-service.md) | [Introduce FAF game service and rating service and move games out of the lobby server](0068-introduce-faf-game-service.md) | 08.11.2026 | 📝 proposed | Sheikah |

## Writing a new ADR

1. Copy an existing record and name it `NNNN-short-title-in-kebab-case.md`, using the next free number.
2. Fill in status, deciders and the decision date (`dd.mm.yyyy`), then context, decision drivers, considered options,
   decision outcome and consequences.
3. Reference other records as `[ADR-NNNN](NNNN-title.md)`. If the decision replaces an older one, set the older record
   to `superseded` and add a "Superseded by" note to it.
4. Add the record to this index.
