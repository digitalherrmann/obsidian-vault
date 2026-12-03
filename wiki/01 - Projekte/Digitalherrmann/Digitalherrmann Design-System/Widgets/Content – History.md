---
system: papier
typ: widget
gruppe: Inhalt
schluessel: history
label: Content – History
frontend: frontend/src/widgets/HistoryWidget.astro
backend: backend/modules/history-widget/index.js
client_js: false
felder: 1
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – History

Registry-Schlüssel `history` · Gruppe Inhalt

Zeitleiste: Jahr, Titel, Text.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/HistoryWidget.astro` |
| Backend-Modul | `backend/modules/history-widget/index.js` |

## Felder im Schema (1)

Ausgelesen aus `backend/modules/history-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `eintraege` | array | Einträge | Unterfelder: `jahr`, `titel`, `text` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
