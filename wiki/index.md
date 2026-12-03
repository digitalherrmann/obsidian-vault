---
titel: Index
typ: referenz
status: aktiv
stand: 2026-12-03
tags:
  - uebersicht
---

# Index

Katalog des Vaults. Stand 2026-12-03: 689 Seiten in 13 Bereichen.

## Einstieg

- [[Startseite]] – Dashboard mit offenen Aufgaben und allen Bereichen.
- [[Wissensindex]] – Fachseiten nach Gebiet.
- [[Projektübersicht]] – alle Projekte.
- [[Glossar]]
- [[Offene Fragen und Konflikte]] – Widersprüche und offene Punkte, zuerst prüfen.
- [[Pflege dieses Vaults]] – Regeln für die Pflege, ergänzend zu `CLAUDE.md`.

## Bereiche

| Bereich | Seiten | Einstieg |
|---|---|---|
| 00 - Dashboard | 17 | [[Startseite]], Aufgaben, Bases |
| 01 - Projekte | 550 | [[Projektübersicht]], Entscheidungen, LIGASANO, Design-Systeme |
| 02 - IT-Infrastruktur | 24 | [[Server-Übersicht]], [[Ports-Übersicht]], [[SSH-Tunnel und Mounts]] |
| 03 - Webentwicklung | 32 | [[Astro]], [[Contao]], [[ApostropheCMS]], [[Next.js]], Fehlerlösungen |
| 04 - Marketing | 3 | [[SEO und GEO]] |
| 05 - Mediengestaltung | 4 | [[Designsysteme und Farbsysteme]] |
| 06 - Künstliche Intelligenz | 17 | [[Künstliche Intelligenz]] |
| 07 - Software und Werkzeuge | 16 | [[Software-Übersicht]] |
| 08 - Checklisten | 4 | [[Checkliste Relaunch]], [[Checkliste Webseiten-Audit]] |
| 09 - Prozessbeschreibungen | 3 | [[Pflege dieses Vaults]], [[Neues Projekt aufsetzen]] |
| 10 - Vorlagen | 12 | [[10 - Vorlagen]] |
| 90 - Chatverläufe und Quellen | 4 | [[Claude-Projekte Quellen]], [[Import-Anleitung Claude-Export]] |
| 99 - Archiv | 1 | [[Archiv-Übersicht]] |

Die Design-System-Seiten (Tokens, Komponenten, Widgets, Seitentypen) sind hier nicht einzeln aufgeführt. Der Einstieg liegt in `01 - Projekte/Digitalherrmann/Digitalherrmann Design-System` und `01 - Projekte/LIGASANO/Design-System`.

## Seiten aus dem dh-info-Wiki

Importiert am 2026-12-03, Quelle `raw/dh-wiki-2026-12-03/`.

### [[Contao]]

- [[Modal Element]] – Drei Wege zum Modal in Contao: natives `<dialog>`, GLightbox, iframe/AJAX.
- [[LM Templates]] – LIGAMED® Contao Templates.
  - [[templates|/templates]] – Gliederungsseite für den Ordner `/templates`.
  - [[templates content-elements accordion|/templates/content-elements/accordion]] – Gliederungsseite für `/templates/content-elements/accordion`.
    - [[accordion_content html twig|accordion_content.html.twig]] – Twig-Template für das Accordion mit Handorgel und eigener Klasse `acc-content`.

### [[ApostropheCMS]]

- [[Content Inhaltselemente]] – Liste der Inhaltselemente (Hub, Start, Layout- und Inhaltsbausteine) in Apostrophe.
- [[CMS-Templates und Bausteine]] – Querschnittsseite für Contao und Apostrophe.

### [[Künstliche Intelligenz]]

- [[Claude Code]] – Werkzeuge, Skills und Einstellungen rund um Claude Code und andere KI-Coding-Agenten.
  - [[Claude Code - VSC - Settings]] – `.claude/settings.json` und `settings.local.json` mit Berechtigungen im Modus `bypassPermissions`.
  - [[Claude Skills]] – Sammelseite zu Claude Skills.
  - [[Ponytail]] – GitHub-Trending-Repository für schlankeren Agenten-Code, mit den dort angegebenen Messwerten.
  - [[AgentSkills]] – Engineering-Skills in 7 Phasen: Spec, Plan, Build, Test, Review, Simplify, Ship.
- [[ChatGPT]] – Plan, Nutzung und Prompt-Codes.
  - [[Secret Codes]] – 14 Prompt-Codes, die das Antwortverhalten steuern (`/expert:`, `/critic:`, `/eli5:` …).
  - [[Design & Image]] – 14 Prompt-Codes für Logo, Poster, Mockup, Bildbearbeitung und mehr.
- [[Lokale LLMs Ollama]] – Stand auf herrmannsrv und Anleitungen.
  - [[Olama und Open Code auf SRV]] – Bash-Skript: Ollama samt Modell offline vom MacBook auf einen Ubuntu-Server übertragen.

## Zusammengeführte Seiten

Diese Themen kamen in beiden Quellen vor und stehen seit dem 2026-12-03 auf je einer Seite: [[Contao]], [[ApostropheCMS]], [[Lokale LLMs Ollama]], [[Claude Code]], [[ChatGPT]].
