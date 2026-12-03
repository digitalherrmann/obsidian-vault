---
typ: wissen
kategorie: webentwicklung
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - deployment
  - wissen
---

# Deployment-Konzept
Entwicklung auf dem [[Coding-VPS]] oder per Remote SSH, Live auf dem [[IONOS VPS]]. Live-Deploy = Build + `pm2 restart <projekt>-live`. Dev-Versionen nur lokal per SSH-Tunnel mit HMR ([[Entscheidung 2026-08-09 dev-Subdomains entfernen]]). Proxy: nginx direkt auf PM2. Checkliste: [[Checkliste Neues Projekt auf dem VPS]].
