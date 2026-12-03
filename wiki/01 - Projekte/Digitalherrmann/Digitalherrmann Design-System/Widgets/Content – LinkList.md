---
system: papier
typ: widget
gruppe: Boxen, Listen, Aufklappen
schluessel: content-linklist
label: Content – LinkList
frontend: frontend/src/widgets/ContentLinkListWidget.astro
backend: backend/modules/content-linklist-widget/index.js
client_js: false
felder: 15
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – LinkList

Registry-Schlüssel `content-linklist` · Gruppe Boxen, Listen, Aufklappen

Spaltige Pfeil-Link-Liste. Spalten, Kreisfarbe und -schatten, Trennlinie (Art, Farbe, Dicke).

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentLinkListWidget.astro` |
| Backend-Modul | `backend/modules/content-linklist-widget/index.js` |

## Felder im Schema (15)

Ausgelesen aus `backend/modules/content-linklist-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| `desktopColumns` | string | Desktop-Spalten | Standard `1` |
| `tabletColumns` | string | Tablet-Spalten | Standard `1` |
| `mobileColumns` | string | Mobile-Spalten | Standard `1` |
| `kreisFarbe` | color | Hintergrundfarbe (Hover-Kreis) | Standard `#FFFFFF` |
| `kreisSchatten` | boolean | Schatten am Hover-Kreis | Standard `False` |
| `trennlinieArt` | select | Trennlinie – Art | Werte: `solid`, `dotted`, `dashed`, `double`, `groove`, `ridge`, `inset`, `outset`, `none`, `hidden`; Standard `dotted` |
| `trennlinieFarbe` | color | Trennlinie – Farbe | Standard `#0B6BB0` |
| `trennlinieDicke` | range | Trennlinie – Dicke (px) | Standard `1`; max. 10 |
| `links` | array | Links | Unterfelder: `linktext`, `cssId`, `cssClasses`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
