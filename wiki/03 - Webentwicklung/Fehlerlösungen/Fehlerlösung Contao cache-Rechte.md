---
typ: fehlerloesung
symptom: "`contao-setup` scheitert in `var/cache`"
bereich: Contao
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# Contao cache-Rechte

## Symptom
`contao-setup` scheitert in `var/cache`

## Ursache
Rechte/Besitzer

## Lösung
`var/cache` neu anlegen, `chown devuser`, ACL für `www-data`.
