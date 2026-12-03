---
typ: projekt
projekt: DMS (Dokumentenmanagement)
kategorie: webentwicklung
framework: Astro
hosting: herrmannsrv (lokal)
datenbank: PostgreSQL 16 (Docker)
status: aktiv
domain: lokal
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - astro
  - projekt
---

# DMS – Astro-Projekt auf herrmannsrv

- Selbst gehostetes Dokumentenmanagement-Projekt auf [[herrmannsrv]], Entwicklung mit Claude Code über SSH (headless)
- Hauptarbeitsverzeichnis `/srv/share/dokumente/`; weitere Astro-Pfade: `/var/www/digitalherrmann.loc/`, `/srv/share/projekte/DH de/DH-de_SRC/`, `/srv/share/web-dh/`
- Konfiguration: PostgreSQL (Docker), PM2, nginx mit lokaler CA, Samba-Freigaben
- Verwandt: Paperless-ngx (Consume-Ordner per Samba), siehe [[Software-Übersicht]]
