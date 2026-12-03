---
system: papier
typ: widget
gruppe: Inhalt
schluessel: content-guides
label: Content – Guides
frontend: frontend/src/widgets/ContentGuidesWidget.astro
backend: backend/modules/content-guides-widget/index.js
client_js: false
felder: 8
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Guides

Registry-Schlüssel `content-guides` · Gruppe Inhalt

Liste nummerierter Guides **oder** Kanal-Karten (`darstellung` liste / karten). Je Guide Titel, Rich-Text, ≤ 5 Badges, Abschnitte (Lead / Standard / Liste), Link-Text, Link.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentGuidesWidget.astro` |
| Backend-Modul | `backend/modules/content-guides-widget/index.js` |

## Felder im Schema (8)

Ausgelesen aus `backend/modules/content-guides-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| `darstellung` | select | Darstellung | Werte: `liste`, `karten`; Standard `liste` |
| `guides` | array | Guides | Unterfelder: `titel`, `text`, `badges`, `abschnitte`, `linkText`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
