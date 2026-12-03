---
typ: referenz
kategorie: it-infrastruktur
status: aktiv
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - it-infrastruktur
  - sicherheit
  - referenz
---

# Absicherung und Härtung

## IONOS VPS
- `PasswordAuthentication no`, `PermitRootLogin prohibit-password`, `MaxStartups 30:50:100` (vor dem ersten `Match`-Block)
- Eigene fail2ban-Jail `sshd` (`/etc/fail2ban/jail.d/sshd-custom.conf`); die Plesk-Jails bannen nur manuell. Mac-IP in `ignoreip`
- Dauerhafter SSH-Brute-Force-Beschuss durch Bots ist normal
- Secrets nie in `ecosystem.config.js` im Klartext: `.env.pm2.*` (chmod 600) + `.gitignore`

## Coding-VPS
Siehe [[Coding-VPS]] (Härtung 21.11.2026).

## Regeln
- Zugangsdaten und Tokens gehören **nicht in diesen Vault** (Passwortmanager, [[Passwortmanager Anforderungen]])
- Was im Chat sichtbar war, rotieren (z. B. DB-Zugang und `APP_SECRET` bei [[ls-we]])
