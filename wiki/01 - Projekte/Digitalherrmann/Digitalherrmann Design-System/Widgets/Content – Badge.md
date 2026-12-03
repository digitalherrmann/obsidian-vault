---
system: papier
typ: widget
gruppe: Inhalt
schluessel: badge
label: Content – Badge
frontend: frontend/src/widgets/BadgeWidget.astro
backend: backend/modules/badge-widget/index.js
client_js: false
felder: 8
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Badge

Registry-Schlüssel `badge` · Gruppe Inhalt

Einzelne Pille, Feld `text`.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/BadgeWidget.astro` |
| Backend-Modul | `backend/modules/badge-widget/index.js` |

## Felder im Schema (8)

Ausgelesen aus `backend/modules/badge-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| `untereinander` | boolean | Untereinander anordnen | Standard `False` |
| `badges` | array | Badges | Unterfelder: `text`, `groesse`, `hoverEffekt`, `schatten`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
