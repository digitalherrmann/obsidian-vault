---
system: papier
typ: widget
gruppe: Seitenaufbau
schluessel: content-article
label: Layout – Artikel
frontend: frontend/src/widgets/ContentArticleWidget.astro
backend: backend/modules/content-article-widget/index.js
client_js: false
felder: 93
wurzelklasse: ce-article ce-article--columns
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Layout – Artikel

Registry-Schlüssel `content-article` · Gruppe Seitenaufbau

Bis zu 6 Spalten, je eigene Area, Ausrichtung und Hintergrund, plus Gesamt-Hintergrund.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentArticleWidget.astro` |
| Backend-Modul | `backend/modules/content-article-widget/index.js` |
| Wurzelklasse | `ce-article ce-article--columns` |

## Felder im Schema (93)

Ausgelesen aus `backend/modules/content-article-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `desktopColumns` | string | Desktop-Spalten | Standard `1` |
| `tabletColumns` | string | Tablet-Spalten | Standard `1` |
| `mobileColumns` | string | Mobile-Spalten | Standard `1` |
| `desktopSpaltenanzahl` | integer | Erkannte Spaltenzahl (Desktop) | Standard `1` |
| `gesamtHintergrund` | select | Gesamt-Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_gesamtHintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `gesamtSchatten` | boolean | Schatten | Standard `False` |
| `gesamtKiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `gesamtLayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `gesamtLayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `gesamtBildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `gesamtTextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `gesamtLayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `gesamtSchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `gesamtSchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `main` | area | Inhalt einfügen | 22 Widget-Typen erlaubt |
| `vertikaleAusrichtung` | select | Inhalt – Vertikale Ausrichtung | Werte: `oben`, `mittig`, `unten`; Standard `oben` |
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
| `spalte2Main` | area | Inhalt einfügen | 22 Widget-Typen erlaubt |
| `spalte2VertikaleAusrichtung` | select | Inhalt – Vertikale Ausrichtung | Werte: `oben`, `mittig`, `unten`; Standard `oben` |
| `spalte2Hintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_spalte2Hintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `spalte2Schatten` | boolean | Schatten | Standard `False` |
| `spalte2KiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `spalte2LayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `spalte2LayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `spalte2BildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `spalte2TextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `spalte2LayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `spalte2SchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte2SchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte3Main` | area | Inhalt einfügen | 22 Widget-Typen erlaubt |
| `spalte3VertikaleAusrichtung` | select | Inhalt – Vertikale Ausrichtung | Werte: `oben`, `mittig`, `unten`; Standard `oben` |
| `spalte3Hintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_spalte3Hintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `spalte3Schatten` | boolean | Schatten | Standard `False` |
| `spalte3KiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `spalte3LayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `spalte3LayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `spalte3BildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `spalte3TextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `spalte3LayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `spalte3SchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte3SchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte4Main` | area | Inhalt einfügen | 22 Widget-Typen erlaubt |
| `spalte4VertikaleAusrichtung` | select | Inhalt – Vertikale Ausrichtung | Werte: `oben`, `mittig`, `unten`; Standard `oben` |
| `spalte4Hintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_spalte4Hintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `spalte4Schatten` | boolean | Schatten | Standard `False` |
| `spalte4KiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `spalte4LayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `spalte4LayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `spalte4BildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `spalte4TextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `spalte4LayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `spalte4SchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte4SchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte5Main` | area | Inhalt einfügen | 22 Widget-Typen erlaubt |
| `spalte5VertikaleAusrichtung` | select | Inhalt – Vertikale Ausrichtung | Werte: `oben`, `mittig`, `unten`; Standard `oben` |
| `spalte5Hintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_spalte5Hintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `spalte5Schatten` | boolean | Schatten | Standard `False` |
| `spalte5KiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `spalte5LayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `spalte5LayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `spalte5BildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `spalte5TextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `spalte5LayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `spalte5SchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte5SchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte6Main` | area | Inhalt einfügen | 22 Widget-Typen erlaubt |
| `spalte6VertikaleAusrichtung` | select | Inhalt – Vertikale Ausrichtung | Werte: `oben`, `mittig`, `unten`; Standard `oben` |
| `spalte6Hintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_spalte6Hintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `spalte6Schatten` | boolean | Schatten | Standard `False` |
| `spalte6KiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `spalte6LayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `spalte6LayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `spalte6BildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `spalte6TextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `spalte6LayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `spalte6SchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `spalte6SchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
