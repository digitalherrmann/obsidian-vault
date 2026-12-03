---
system: papier
typ: widget
gruppe: Inhalt
schluessel: button
label: Inhalt – Button
frontend: frontend/src/widgets/ButtonWidget.astro
backend: backend/modules/button-widget/index.js
client_js: false
felder: 8
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Inhalt – Button

Registry-Schlüssel `button` · Gruppe Inhalt

Einzelner Button: `label`, Variante primär / sekundär, Link.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ButtonWidget.astro` |
| Backend-Modul | `backend/modules/button-widget/index.js` |

## Felder im Schema (8)

Ausgelesen aus `backend/modules/button-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `label` | string | Beschriftung | Pflicht |
| `variant` | select | Darstellung | Werte: `primary`, `secondary`; Standard `primary` |
| `linkType` | select | Linkziel | Werte: `page`, `file`, `url`; Standard `page` |
| `_linkPage` | relationship | Seite | verknüpft mit `@apostrophecms/any-page-type`; max. 1 |
| `_linkFile` | relationship | Datei | verknüpft mit `@apostrophecms/file`; max. 1 |
| `linkUrl` | url | URL |  |
| `linkAlt` | string | Alt-Text / Linktitel |  |
| `linkTarget` | checkboxes | Verhalten | Werte: `_blank` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
