---
typ: projekt
projekt: active-lan.de (al_de)
kategorie: webentwicklung
framework: Next.js
hosting: IONOS VPS
datenbank: PostgreSQL (al_de_db)
status: aktiv
domain: active-lan.de
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - nextjs
  - projekt
---

# active-lan.de (al_de)

## Beschreibung
Großes Next.js-Projekt als Kopie von [[digitalherrmann.net]] inklusive Datenbank; große Teile von digitalherrmann.net werden hier umgesetzt.

## Technik
- Verzeichnis `/var/www/vhosts/active-lan.de/nextjs` (kein `al_de`-Zwischenordner), `nextjs/live` und `nextjs/dev`
- PostgreSQL-DB `al_de_db`, PM2 `al-de-live` (Port 4341) und `al-de-dev` (Port 4342, HMR) unter `webmaster-al`
- nginx-only per Regex-Location, Proxymodus aus; Dev per Mac-Tunnel `localhost:4342` (Host-Alias `al-de`), Mount `AL_de_VPS`
- Bekannter Fehler: falsche Rechte auf `.ssh/authorized_keys` von `webmaster-al` verhindern Key-Login

## Geplant
Projektmanagement-Modul (MindManager-artig) mit Zeitplanung, Ressourcenplanung, Checklistengenerierung und Zustandsberichten, iterativ per Claude-Code-Prompts.
