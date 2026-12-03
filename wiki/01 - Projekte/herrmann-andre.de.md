---
typ: projekt
projekt: herrmann-andre.de
kategorie: webentwicklung
framework: Astro + ApostropheCMS
hosting: IONOS VPS
datenbank: MongoDB
status: aktiv
domain: herrmann-andre.de
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - astro
  - apostrophecms
  - projekt
---

# herrmann-andre.de (ha2026 / HA-de) – Wissensplattform

## Beschreibung
Wissensplattform „Herrmann-Andre“ mit Portfolio-Charakter. Fünf Themen: Marketing, KI, Design (Screen/Print), Webentwicklung (CMS/Headless), Weboptimierung. Seitenstruktur entspricht [[digitalherrmann.de]] und soll diese später ersetzen; nur das Styling wird neu entwickelt. Strikt getrennt von LIGASANO (keine Inhalte, Claims oder Stilübernahme).

## Technik
- Seit 28.08.2026: [[Astro]] + [[ApostropheCMS]] (starter-kit-astro-essentials, `backend/` + `frontend/`)
- Vorgänger „icd“ (Payload/Next.js/Docker) entfernt: [[icd Payload Docker]]
- MongoDB als Docker-Container `ha2026_mongo` (127.0.0.1:27017, DB `ha2026`)
- Ports: Apostrophe-Backend 4210, Astro live (SSR) 4211, Astro dev 4212 (PM2 `ha2026-dev`); Mac-lokal 4341 → 4212
- PM2: `ha2026-backend`, `ha2026-live`; Proxy herrmann-andre.de → 127.0.0.1:4211
- Backend im Production-Modus braucht `backend/release-id`; bei Backend-Änderungen neue ID schreiben und `NODE_ENV=production node app @apostrophecms/asset:build`
- Stand 30.09.2026: Live-Auftritt läuft aus `/var/www/HA-de`; Repo `github.com/digitalherrmann/ha-de` (Branches `main`, `astro-upgrade`, Graphify-Hook)
- Zugang: SSH-Hosts `ha2026-vscode`, `ha2026-4341-tunnel`, User `webmaster-ha`, Mount `HA_de_VPS`
- MCP `chrome-devtools` (Chromium for Testing, headless) für Claude Code registriert, siehe [[MCP-Server]]

## Design-System (04.09.2026)
Tinte `#0D2440` / Blau `#1B4FD8` / Messing `#C29B40`, Exo 2 (200) + Jost (300), Knotenlinien-Motiv aus dem Logo. Spezifikation: `docs/design-system-brief.md`. Hauptnavigation: marketing, ki, design, develop, optimize (kleingeschrieben).

## Inhaltselemente
ApostropheCMS-Widgets nach Vorbild der Contao-5-Standardelemente und RockSolid-TAO-Varianten (Spalten, Centered Wrapper, Hochzählleiste, Boxen). Spec: `contao5-inhaltselemente-fuer-apostrophe3.md`.

## Bildgenerierung
Vorerst ohne Higgsfield (Kosten). Fotos über ChatGPT mit Stilblock aus dem Design-System, Illustrationen/Icons als SVG per Claude Code.

## Offen
- Umzug/Aufräumen: Mongo-Container bindet noch `ha2026/data/mongo` im vhosts-Verzeichnis ein
- Auth-Sperre „wie bisher“ nach Umzug nach `/var/www/HA-de` (Details offen)
- Seitentemplates in Claude Design, dann Umsetzung per Claude Code
