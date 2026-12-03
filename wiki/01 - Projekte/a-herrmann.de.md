---
typ: projekt
projekt: a-herrmann.de
kategorie: webentwicklung
framework: Astro
hosting: IONOS VPS
datenbank: keine
status: aktiv
domain: a-herrmann.de
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - astro
  - projekt
---

# a-herrmann.de (AH2026)

## Beschreibung
Persönliches Portfolio/CV als [[Astro]]-Relaunch. Stil technisch-modern, angelehnt an das Digitalherrmann-Branding.

## Technik
- Verzeichnis: `/var/www/vhosts/a-herrmann.de/ah2026` (User `webmaster-ah`)
- Live `a-herrmann.de`, Dev `dev.a-herrmann.de` (lt. [[Entscheidung 2026-08-09 dev-Subdomains entfernen]] künftig nur noch lokal per Tunnel)
- PM2: `ah2026-dev` Port 4331, `ah2026-live` Port 4332 (nginx/Apache-Proxy), Mac-Tunnel lokal 4322 → 4331
- SSH-Hosts: `ah2026-vscode`, `ah2026-4322-tunnel`; Mount `AH_de_VPS` ([[SSH-Tunnel und Mounts]])
- Entwicklung per VS Code Remote SSH

## Design
- Farbsystem: Charcoal-Skala (neutral 050–950) + Rubin-Skala (Akzent), Body `charcoal600`
- Headlines Exo 2 (400), Fließtext Jost; Schriften lokal per `@font-face`, kein CDN
- Layout-Idee: dunkle Fläche, Bilder mittig, gleiten beim Scrollen zu den Außenkanten

## Hinweis
Die Dev-Instanz wird auf den [[Coding-VPS]] umgezogen, die Live-URL bleibt auf dem [[IONOS VPS]].
