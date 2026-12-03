---
typ: server
hostname: Coding-VPS (dominus/devuser)
os: Ubuntu
rolle: Entwicklung, Sandbox
panel: keines
status: aktiv
standort: IONOS
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - it-infrastruktur
  - vps
  - server
---

# Coding-VPS (Sandbox zum Vibe-Coding)

- Separater, vom Produktiv-VPS getrennter Server ohne Plesk, ohne öffentliche Relevanz, keine Live-Umgebung
- Domain `digitalherrmann.org`, code-server unter `code.digitalherrmann.org`, HTTPS per Certbot
- Projekte unter `/var/www/<projekt>`: `ah-de`, `dh-de`, `ha-de`, `lm-de`, `al-de`, `dh-net`, `ls-we`; je Projekt eigene Dev-Subdomain, geschützt durch Basic Auth
- Benutzer: `dominus` (SSH-Host auf dem Mac), `devuser` (Besitzer von `/var/www`, sudo, Claude Code, code-server)
- Git: pro Repository eigener SSH-Deploy-Key (z. B. Host-Alias `github-ha-de`); Code teils per SFTP statt Git
- **Härtung 21.11.2026:** nur SSH-Key-Login, NOPASSWD-sudo entfernt, `sftpuser` auf nologin, ufw + fail2ban aktiv, Tailscale installiert
- Deployment auf den Produktiv-VPS erfolgt separat
