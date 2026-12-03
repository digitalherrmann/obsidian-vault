---
system: papier
typ: widget
gruppe: Inhalt
schluessel: content-button
label: Content – Button
frontend: frontend/src/widgets/ContentButtonWidget.astro
backend: backend/modules/content-button-widget/index.js
client_js: false
felder: 9
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Button

Registry-Schlüssel `content-button` · Gruppe Inhalt

Gruppe von Buttons: Ausrichtung, untereinander, je Button Stil, Farbe, Link.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentButtonWidget.astro` |
| Backend-Modul | `backend/modules/content-button-widget/index.js` |

## Felder im Schema (9)

Ausgelesen aus `backend/modules/content-button-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| `ausrichtung` | select | Ausrichtung | Werte: `left`, `center`, `right`; Standard `left` |
| `untereinander` | boolean | Untereinander anordnen | Standard `False` |
| `buttons` | array | Buttons | Unterfelder: `label`, `stil`, `farbe`, `volleBreite`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
