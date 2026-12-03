---
typ: projekt
projekt: digitalherrmann.de
kategorie: webentwicklung
framework: Astro
hosting: IONOS VPS
datenbank: PostgreSQL (Prisma)
status: aktiv
domain: digitalherrmann.de
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - astro
  - projekt
---

# digitalherrmann.de

## Beschreibung
Persönliche, nicht-kommerzielle Wissens- und Portfolio-Plattform (deutsch, Du-Form) zu Marketing, KI, Design, Webentwicklung und Weboptimierung. Zeigt Fachwissen von André Herrmann (Digital-Stratege/Marketing Manager, Raum Nürnberg). 80+ Artikel in 5 Themenbereichen, Struktur: Pillar → Cluster → Artikel.

## Technologie
- [[Astro]] 5.x/6.x (SSG bzw. SSR mit Node-Adapter), MDX Content Collections mit Zod, `astro:assets` (AVIF/WebP/srcset)
- TypeScript, React 18 Islands
- [[SCSS]] mit `@use/@forward`, Token-Architektur (siehe [[SCSS-Konventionen]])
- [[PostgreSQL]] + [[Prisma]] (nur in Produktion)
- [[PM2]] (`ecosystem.config.cjs`), nginx/Apache-Proxy, [[Plesk]] auf dem [[IONOS VPS]]
- Tracking: Matomo (cookielos)

## Umgebungen und Ports (Quellen widersprechen sich, siehe [[Offene Fragen und Konflikte]])
- Stand Migration 08/2026: live 3010, dev 3011 (Projekt `dh2026`, User `webmaster-dh`)
- Ältere Angabe: `dh-dev` 4321, `dh-live` 4323
- Lokaler Dev-Zugriff nur per SSH-Tunnel mit HMR, Mac-Port 3002 (siehe [[SSH-Tunnel und Mounts]])
- Alle `dev.*`-Subdomains wurden entfernt ([[Entscheidung 2026-08-09 dev-Subdomains entfernen]])

## Design
- Aktuelles Design-System: „DH 27 – craft“ (Claude-Design-Artefakt); Redesign-Richtung 09/2026: Tinte `#0D2440`, Blau `#1B4FD8`, Messing `#C29B40`; Hauptmenü nur fünf Säulen: marketing, ki, design, develop, optimize
- Schriften: Exo 2 (200) Headlines, Jost (300) Fließtext
- Siehe [[Designsysteme und Farbsysteme]]

## Inhalt / SEO
- Marketing-Cluster (Online-Marketing, Strategie, Tools, Management, Content, E-Mail, Social, Performance) fertig; Analyse-Cluster fertig; Customer Journey: Hub fertig, 4 Unterseiten als Scaffold
- GEO-Cluster gut entwickelt, viele Artikel noch Stubs
- Richtlinien: [[SEO und GEO]]

## Workflow
- Planung/Inhalte in claude.ai, Code/Deployment per Claude Code über SSH: [[Claude-Workflow claude.ai und Claude Code]]
- Quellen der Wahrheit im Repo: `CLAUDE.md`, `docs/status.md`, `docs/content-plan.md`, `SEITENSTRUKTUR.md`
- Repo: github.com/digitalherrmann/dh2026

## Offen
- MDX-Dateiname und Slug angleichen (`ki-sichtbarkeit-massnahmen.mdx`)
- Restliche Homepage-Fixes aus Audit: Badge-System, Link-Unterstreichung, Pillar-Grid, ARIA/Klickziele
- Customer-Journey-Unterseiten, `ki-im-marketing`-Pillar

## Verwandt
[[herrmann-andre.de]] (Nachfolger der Seitenstruktur), [[digitalherrmann.net]], [[DH LinkedIn]], [[DH2026 Bildsprache]]
