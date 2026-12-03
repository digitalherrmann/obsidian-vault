---
system: papier
typ: widget
gruppe: Boxen, Listen, Aufklappen
schluessel: content-box-list
label: Content – BoxList
frontend: frontend/src/widgets/ContentBoxListWidget.astro
backend: backend/modules/content-box-list-widget/index.js
client_js: false
felder: 17
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – BoxList

Registry-Schlüssel `content-box-list` · Gruppe Boxen, Listen, Aufklappen

Stapel von Karten **oder** schlichte Link-Liste mit Punkt, Überschrift, Text. `art`, `maxWidth` 200–1600 px, Hover-Hintergrund.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentBoxListWidget.astro` |
| Backend-Modul | `backend/modules/content-box-list-widget/index.js` |

## Felder im Schema (17)

Ausgelesen aus `backend/modules/content-box-list-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `art` | select | Art | Werte: `inhalt`, `links`; Standard `inhalt` |
| `maxWidth` | range | Maximale Breite (px) | Standard `1600`; max. 1600 |
| `hintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_hintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `schatten` | boolean | Schatten | Standard `False` |
| `kiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `layerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `layerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `bildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `textFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `layerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `schwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `schwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `boxenInhalt` | array | Boxen | Unterfelder: `title`, `cssId`, `cssClasses`, `main`, `vertikaleAusrichtung`, `hintergrund`, `_hintergrundbild`, `schatten`, `kiKennzeichnung`, `layerFarbe`, `layerEigeneFarbe`, `bildHelligkeit`, `textFarbe`, `layerLuminanz`, `schwerpunktObenHintergrund`, `schwerpunktUntenHintergrund`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |
| `linksHintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`; Standard `transparent` |
| `linksHintergrundHover` | select | Hintergrund bei Hover | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`; Standard `hell` |
| `boxenLinks` | array | Links | Unterfelder: `cssId`, `cssClasses`, `titel`, `titelTag`, `main`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
