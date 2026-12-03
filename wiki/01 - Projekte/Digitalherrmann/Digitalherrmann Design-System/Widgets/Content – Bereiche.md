---
system: papier
typ: widget
gruppe: Inhalt
schluessel: content-bereiche
label: Content – Bereiche
frontend: frontend/src/widgets/ContentBereicheWidget.astro
backend: backend/modules/content-bereiche-widget/index.js
client_js: false
felder: 2
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Bereiche

Registry-Schlüssel `content-bereiche` · Gruppe Inhalt

Zeile „Verwandte Bereiche“ mit Pfeil-Links. Überschrift (Standard „Verwandte Bereiche“), Links.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentBereicheWidget.astro` |
| Backend-Modul | `backend/modules/content-bereiche-widget/index.js` |

## Felder im Schema (2)

Ausgelesen aus `backend/modules/content-bereiche-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `titel` | string | Überschrift | Standard `Verwandte Bereiche` |
| `bereiche` | array | Bereiche | Unterfelder: `label`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
