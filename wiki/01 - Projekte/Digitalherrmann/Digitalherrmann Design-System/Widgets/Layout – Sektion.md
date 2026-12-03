---
system: papier
typ: widget
gruppe: Seitenaufbau
schluessel: section
label: Layout – Sektion
frontend: frontend/src/widgets/SectionWidget.astro
backend: backend/modules/section-widget/index.js
client_js: false
felder: 21
wurzelklasse: ce-section ce-section--{modus}
stil_reiter: padding
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Layout – Sektion

Registry-Schlüssel `section` · Gruppe Seitenaufbau

Strukturabschnitt mit Überschrift, Hintergrund und Inhalts-Area. `contentWidth` (Full / Standard / Small 70 %), `contentMaxWidth` 10–100 %, `marginBottom` 0–8.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/SectionWidget.astro` |
| Backend-Modul | `backend/modules/section-widget/index.js` |
| Wurzelklasse | `ce-section ce-section--{modus}` |

Stil-Reiter (Apostrophe `styles`): `padding`

## Felder im Schema (21)

Ausgelesen aus `backend/modules/section-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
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
| `contentWidth` | select | Inhaltsbreite | Werte: `full`, `standard`, `small`; Standard `standard` |
| `contentMaxWidth` | range | Maximale Inhaltsbreite (%) | Standard `100`; max. 100 |
| `marginBottom` | range | Abstand nach unten | Standard `3`; max. 8 |
| `main` | area | Hauptinhalt | 22 Widget-Typen erlaubt |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
