---
typ: fehlerloesung
symptom: PDF auf 106 Seiten aufgebläht, Tabellen einspaltig
bereich: pandoc
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# pandoc Tabellen im PDF

## Symptom
PDF auf 106 Seiten aufgebläht, Tabellen einspaltig

## Ursache
`---` direkt vor Überschrift ohne Leerzeile

## Lösung
Leerzeile nach Trennlinien, `table-layout: auto`, `colgroup col { width: auto !important; }`, `overflow-wrap: break-word`.
