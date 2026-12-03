---
system: papier
typ: widget
gruppe: Boxen, Listen, Aufklappen
schluessel: content-boxen
label: Content – Boxen
frontend: frontend/src/widgets/ContentBoxenWidget.astro
backend: backend/modules/content-boxen-widget/index.js
client_js: false
felder: 20
stil_reiter: margin
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Boxen

Registry-Schlüssel `content-boxen` · Gruppe Boxen, Listen, Aufklappen

Sechs Stile: Standard, PostIt, Notiz, Chart (max. 5), Sections (max. 5), Linie (max. 6), plus Schritte. Stil, Spalten, Widget-Hintergrund, Boxen mit Hintergrund, Link, Ausrichtung.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentBoxenWidget.astro` |
| Backend-Modul | `backend/modules/content-boxen-widget/index.js` |

Stil-Reiter (Apostrophe `styles`): `margin`

## Felder im Schema (20)

Ausgelesen aus `backend/modules/content-boxen-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `stil` | select | Stil | Werte: `standard`, `postit`, `notiz`, `chart`, `sections`, `linie`, `schritte`; Standard `standard` |
| `desktopColumns` | string | Desktop-Spalten | Standard `1` |
| `tabletColumns` | string | Tablet-Spalten | Standard `1` |
| `mobileColumns` | string | Mobile-Spalten | Standard `1` |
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
| `boxen` | array | Boxen | Unterfelder: `title`, `cssId`, `cssClasses`, `main`, `vertikaleAusrichtung`, `hintergrund`, `_hintergrundbild`, `schatten`, `kiKennzeichnung`, `layerFarbe`, `layerEigeneFarbe`, `bildHelligkeit`, `textFarbe`, `layerLuminanz`, `schwerpunktObenHintergrund`, `schwerpunktUntenHintergrund`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`, `linkDarstellung`, `linkButtonLabel`, `linkButtonStil`, `linkButtonFarbe`, `linkButtonVolleBreite` |
| `boxenChart` | array | Chart-Stufen | Unterfelder: `title`, `cssId`, `cssClasses`, `main`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`, `linkDarstellung`, `linkButtonLabel`, `linkButtonStil`, `linkButtonFarbe`, `linkButtonVolleBreite`; max. 5 |
| `boxenLinie` | array | Linie-Punkte | Unterfelder: `title`, `cssId`, `cssClasses`, `nummer`, `text`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`; max. 6 |
| `schritteTitel` | string | Überschrift der Fläche |  |
| `boxenSchritte` | array | Schritte | Unterfelder: `titel`, `text`, `nummer`, `cssId`, `cssClasses`; max. 6 |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
