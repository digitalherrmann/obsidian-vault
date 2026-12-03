---
typ: checkliste
bereich: deployment
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - checkliste
  - checkliste
---

# Checkliste: neues Astro-/Next.js-Projekt auf dem VPS
- [ ] Plesk-Subscription, Systembenutzer `webmaster-xx` (Gruppen `psacln` + `sudo`)
- [ ] SSH-Key in `authorized_keys`, Rechte prüfen
- [ ] Gruppe `liveuser` + ACL für `/var/www` ([[Benutzer und Rechte VPS]])
- [ ] Node-Version prüfen (Astro ≥ 22.12, dh2026 ≥ 24)
- [ ] PM2 dev/live mit freien Ports ([[Ports-Übersicht]]), Secrets in `.env.pm2.*` (chmod 600, `.gitignore`)
- [ ] nginx-Proxy direkt auf PM2, ACME-Ausnahme-Location
- [ ] SSH-Host + LaunchAgent-Tunnel auf dem Mac, Eintrag in `mount-all.sh` ([[SSH-Tunnel und Mounts]])
- [ ] `CLAUDE.md`, `docs/status.md`, Repo + Deploy-Key
- [ ] Domain-Notiz und Projektnotiz im Vault anlegen
