---
system: papier
typ: widget
gruppe: Boxen, Listen, Aufklappen
schluessel: content-accordion
label: Content – Accordion
frontend: frontend/src/widgets/ContentAccordionWidget.astro
backend: backend/modules/content-accordion-widget/index.js
client_js: true
felder: 20
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Accordion

Registry-Schlüssel `content-accordion` · Gruppe Boxen, Listen, Aufklappen

FAQ-Akkordeon, jeder Eintrag mit voller Inhalts-Area. `maxWidth` 200–1600 px (Standard 900), Eintrags-Überschriftsebene H2–H6 (Standard H3).

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentAccordionWidget.astro` |
| Backend-Modul | `backend/modules/content-accordion-widget/index.js` |
| Client-JavaScript | `frontend/src/widgets/ContentAccordionWidget.ts` (über `players.ts` geladen) |

## Felder im Schema (20)

Ausgelesen aus `backend/modules/content-accordion-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| `maxWidth` | range | Maximale Breite (px) | Standard `900`; max. 1600 |
| `ersterEintragOffen` | boolean | Ersten Eintrag beim Laden geöffnet zeigen | Standard `False` |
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
| `eintraege` | array | Einträge | Unterfelder: `dachzeile`, `dachzeileTag`, `main`, `cssId`, `cssClasses` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
