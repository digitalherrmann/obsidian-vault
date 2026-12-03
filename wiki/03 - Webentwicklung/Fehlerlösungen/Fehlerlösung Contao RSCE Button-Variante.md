---
typ: fehlerloesung
symptom: "Im Frontend kommt nur `button` an"
bereich: Contao
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# Contao RSCE Button-Variante

## Symptom
Im Frontend kommt nur `button` an

## Ursache
Template greift auf `$box->linkClass`/`linkTarget` statt `linkVariation`/`newWindow`

## Lösung
Template auf die tatsächlichen Config-Felder umstellen.
