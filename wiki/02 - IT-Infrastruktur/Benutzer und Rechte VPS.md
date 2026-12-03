---
typ: referenz
kategorie: it-infrastruktur
status: aktiv
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - it-infrastruktur
  - referenz
---

# Benutzer und Rechte (IONOS VPS)

- Plesk-Systembenutzer je Subscription: `webmaster-ah`, `webmaster-dh`, `webmaster-net`, `webmaster-al`, `webmaster-ha` (Gruppen `psacln` + `sudo`, gleicher SSH-Key)
- Plesk erlaubt keinen geteilten Systembenutzer über mehrere Subscriptions → neuer Login-User `liveuser` (uid/gid 10010), alle Projektbenutzer zusätzlich in Gruppe `liveuser`, Rechte auf `/var/www` per ACL (`setfacl -R`, inkl. Default-ACL) statt `chown/chgrp` ([[Entscheidung 2026-09-27 liveuser und ACL]])
- Claude Code nativ unter `root` (nur dh2026), `webmaster-ha` (ha2026) und `liveuser`
- Offener Fehler: Rechte `authorized_keys` bei `webmaster-al`
Siehe [[Absicherung und Härtung]].
