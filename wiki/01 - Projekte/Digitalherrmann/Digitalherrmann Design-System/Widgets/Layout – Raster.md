---
system: papier
typ: widget
gruppe: Seitenaufbau
schluessel: raster
label: Layout – Raster
frontend: frontend/src/widgets/RasterWidget.astro
backend: backend/modules/raster-widget/index.js
client_js: false
felder: 7
wurzelklasse: ce-raster--{typ}
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Layout – Raster

Registry-Schlüssel `raster` · Gruppe Seitenaufbau

Zeilen (Prozentbreite), Masonry, Bento (Spalten-/Zeilen-Span). `rasterTyp`, Box-Hover-Schatten.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/RasterWidget.astro` |
| Backend-Modul | `backend/modules/raster-widget/index.js` |
| Wurzelklasse | `ce-raster--{typ}` |

## Felder im Schema (7)

Ausgelesen aus `backend/modules/raster-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `rasterTyp` | select | Rasterart | Werte: `zeilen`, `masonry`, `bento`; Standard `zeilen` |
| `masonrySpaltenDesktop` | range | Masonry-Spalten (Desktop) | Standard `3`; max. 6 |
| `masonrySpaltenTablet` | range | Masonry-Spalten (Tablet) | Standard `2`; max. 6 |
| `masonrySpaltenMobile` | range | Masonry-Spalten (Mobile) | Standard `1`; max. 6 |
| `boxenZeilen` | array | Boxen | Unterfelder: `title`, `main`, `hintergrund`, `_hintergrundbild`, `schatten`, `kiKennzeichnung`, `layerFarbe`, `layerEigeneFarbe`, `bildHelligkeit`, `textFarbe`, `layerLuminanz`, `schwerpunktObenHintergrund`, `schwerpunktUntenHintergrund`, `boxHover`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`, `linkDarstellung`, `linkButtonLabel`, `linkButtonStil`, `linkButtonFarbe`, `linkButtonVolleBreite`, `breite` |
| `boxenMasonry` | array | Boxen | Unterfelder: `title`, `main`, `hintergrund`, `_hintergrundbild`, `schatten`, `kiKennzeichnung`, `layerFarbe`, `layerEigeneFarbe`, `bildHelligkeit`, `textFarbe`, `layerLuminanz`, `schwerpunktObenHintergrund`, `schwerpunktUntenHintergrund`, `boxHover`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`, `linkDarstellung`, `linkButtonLabel`, `linkButtonStil`, `linkButtonFarbe`, `linkButtonVolleBreite` |
| `boxenBento` | array | Boxen | Unterfelder: `title`, `main`, `hintergrund`, `_hintergrundbild`, `schatten`, `kiKennzeichnung`, `layerFarbe`, `layerEigeneFarbe`, `bildHelligkeit`, `textFarbe`, `layerLuminanz`, `schwerpunktObenHintergrund`, `schwerpunktUntenHintergrund`, `boxHover`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`, `linkDarstellung`, `linkButtonLabel`, `linkButtonStil`, `linkButtonFarbe`, `linkButtonVolleBreite`, `bentoSpalten`, `bentoZeilen` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
