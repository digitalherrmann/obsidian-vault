---
typ: referenz
kategorie: it-infrastruktur
status: teilweise ungeprüft
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - it-infrastruktur
  - referenz
---

# Ports-Übersicht (PM2, Tunnel)

| Projekt | Dienst | VPS-Port | Mac-Tunnel lokal | Quelle/Hinweis |
|---|---|---|---|---|
| a-herrmann.de | ah2026-dev | 4331 | 4322 | bestätigt (Proxy, 08/2026) |
| a-herrmann.de | ah2026-live | 4332 | – | bestätigt |
| digitalherrmann.de | dh2026 live / dev | 3010 / 3011 | 3002 | Migration 08/2026; ältere Angabe 4321/4323 |
| digitalherrmann.net | net2026 | 3004 (Tunnel) | 3004 | WebDoku früher 3002/3003 – prüfen |
| active-lan.de | al-de-live / al-de-dev | 4341 / 4342 | 4342 | bestätigt 08/2026 |
| herrmann-andre.de | Apostrophe-Backend | 4210 | 4210 | |
| herrmann-andre.de | Astro live (SSR) | 4211 | 4211 | Proxy herrmann-andre.de |
| herrmann-andre.de | Astro dev | 4212 | 4341 | VPS-4341 ist von al-de-live belegt |
| herrmannsrv | Cockpit / Nginx UI / File Browser | 9090 / 9091 / 8082 | – | lokal |
| herrmannsrv | fin-db | 5434 | – | Docker |

Konflikte siehe [[Offene Fragen und Konflikte]]. Tunnel-Details: [[SSH-Tunnel und Mounts]].
