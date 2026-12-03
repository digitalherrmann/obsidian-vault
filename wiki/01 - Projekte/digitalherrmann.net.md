---
typ: projekt
projekt: digitalherrmann.net (DH-WebDoku)
kategorie: webentwicklung
framework: Next.js 15
hosting: IONOS VPS
datenbank: PostgreSQL 16 (Prisma 7)
status: aktiv
domain: digitalherrmann.net
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - nextjs
  - projekt
---

# digitalherrmann.net – DH-WebDoku und interne Tools

## Beschreibung
Selbst gehostete Plattform mit dem Modul **DH-WebDoku** (Webprojekt-Dokumentation unter `/webdoku`) sowie Astro-Tools (Webaudit, Bildrechner, Dati-to-MD-Generator).

## Technik
- Next.js 15, TypeScript, Tailwind (Dark Theme, Indigo-Akzent), Auth.js (Credentials, JWT)
- [[PostgreSQL]] 16 + [[Prisma]] 7.8 mit `@prisma/adapter-pg`
- Verzeichnis `/var/www/vhosts/digitalherrmann.net/nextjs` (Projekt `net2026`, User `webmaster-net`), Mac-Tunnel 3004
- Secrets in `.env.pm2.local` / `.env.pm2.production` (chmod 600, in `.gitignore`)
- Technische Stolpersteine: [[Fehlerlösung Next.js Prisma Plesk Stolpersteine]]

## Roadmap (10 Phasen, Quelle `DH-WebDoku-Entwicklung.md`)
1 DB-Schema · 2 Projektliste · 3 Projektdetail/Seitenbaum · 4 Seiteneditor (Markdown) · 5 Review-Checklisten (24 Punkte, 6 Kategorien) · 6 Ticketsystem · 7 Versionierung/Audit · 8 Rechte (ADMIN/EDITOR/BETRACHTER) · 9 Dashboard (Recharts) · 10 Production Hardening

## Verwandt
[[active-lan.de]] (Kopie als Basis), [[Agentursystem]], [[Relaunch-Checklistenwerkzeug]]
