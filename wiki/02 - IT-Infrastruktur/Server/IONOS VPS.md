---
typ: server
hostname: IONOS VPS
os: Ubuntu 24.04
rolle: Produktion
panel: Plesk Obsidian
ip: 85.215.154.222
status: aktiv
standort: IONOS
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - it-infrastruktur
  - vps
  - server
---

# IONOS VPS (Produktion)

- Plesk-Zugriff immer über `https://85.215.154.222:8443` (nicht über den Hostnamen)
- Webserver: nginx + Apache (Plesk), Proxy direkt auf PM2-Prozesse ([[Entscheidung 2026-08 nginx statt Apache-Proxy]])
- Dienste: Odoo (`crm.aherrmann.org`), Kimai (`time.aherrmann.org`), KaraKeep, BookStack, Paperless-ngx; Favoriten (`fav.aherrmann.org`)
- Node 24.18.0 (NodeSource), PM2, Docker (MongoDB für ha2026)
- Plesk-Systembenutzer je Projekt: siehe [[Benutzer und Rechte VPS]]
- Zertifikate: Let's Encrypt über Plesk
- E-Mail läuft derzeit über IONOS-Mail, nicht über den VPS (Verlagerung wird erwogen)
- Monitoring: Uptime Kuma (selbst gehostet) vs. Plesk 360 wird geprüft
- Basis-Hardening: [[Absicherung und Härtung]]
- Projekte: [[digitalherrmann.de]], [[a-herrmann.de]], [[herrmann-andre.de]], [[digitalherrmann.net]], [[active-lan.de]]
