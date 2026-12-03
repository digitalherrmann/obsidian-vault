---
typ: fehlerloesung
symptom: VS-Code-SFTP-Sync bricht bei Umlauten ab
bereich: LIGASANO
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# Umlaute NFC NFD SFTP

## Symptom
VS-Code-SFTP-Sync bricht bei Umlauten ab

## Ursache
Mixed Normalisierung (693 NFD, 199 NFC) auf APFS, Namen doppelt UTF-8-kodiert

## Lösung
Dateinamen auf **NFC** normalisieren, Umlaute behalten (keine ASCII-Slugs).
