---
system: papier
typ: widget
gruppe: Inhalt
schluessel: content-text
label: Content – Text
frontend: frontend/src/widgets/ContentTextWidget.astro
backend: backend/modules/content-text-widget/index.js
client_js: false
felder: 8
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Text

Registry-Schlüssel `content-text` · Gruppe Inhalt

Überschriften plus Inhalts-Area, mit Hinweisbox-Variante.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentTextWidget.astro` |
| Backend-Modul | `backend/modules/content-text-widget/index.js` |

## Felder im Schema (8)

Ausgelesen aus `backend/modules/content-text-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| `darstellung` | select | Darstellung | Werte: `standard`, `hinweisbox`; Standard `standard` |
| `main` | area | Text | 22 Widget-Typen erlaubt |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
