---
typ: fehlerloesung
symptom: "`Undefined mixin frame` beim Kompilieren"
bereich: SCSS
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# SCSS Undefined mixin frame

## Symptom
`Undefined mixin frame` beim Kompilieren

## Ursache
`_page-footer.scss` wird vor dem Frame-Mixin importiert

## Lösung
Import-Reihenfolge in `LM-0V2.scss` ändern: Mixin vor Layout.
