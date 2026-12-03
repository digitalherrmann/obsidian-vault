---
system: papier
typ: widget
gruppe: Hero und Animation
schluessel: page-hero
label: Hero – Papier-Fächer
frontend: frontend/src/widgets/PageHeroWidget.astro
backend: backend/modules/page-hero-widget/index.js
client_js: false
felder: 6
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Hero – Papier-Fächer

Registry-Schlüssel `page-hero` · Gruppe Hero und Animation

Hero der Hub-Seiten: Dachzeile, Titel mit Kernphrase, Lead, bis zu 2 Aktionen (gefüllt / Quiet), Themenleiste unten. Felder `eyebrow`, `title` (Pflicht), `titleStrong`, `lead`, `actions` (max. 2), `themenbereiche` (Titel, Anzahl, Link).

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/PageHeroWidget.astro` |
| Backend-Modul | `backend/modules/page-hero-widget/index.js` |

## Felder im Schema (6)

Ausgelesen aus `backend/modules/page-hero-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `eyebrow` | string | Chip (kurzes Label) |  |
| `title` | string | Titel | Pflicht |
| `titleStrong` | string | Kernphrase (hervorgehoben) |  |
| `lead` | string | Einleitungstext |  |
| `actions` | array | Buttons | Unterfelder: `label`, `stil`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`; max. 2 |
| `themenbereiche` | array | Themen-Leiste unten | Unterfelder: `titel`, `anzahl`, `linkType`, `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget` |

## Spezifikation

Weiß (`--surface-card`), Inhalt auf `--container`, `padding-block: --space-section`. Inhalt max. 60 % der Breite (ab 900 px). Titel Display (Outfit 200), Kernphrase 500 Azure. Lead `--fs-lead`, 300, gedämpft, max. 36rem. Aktionen mit 16 px Abstand, 48 px unter dem Lead. **Balken** (5 Stück in den rechten 40 %, mobil 10 % Deckkraft): Höhe 11,25 %, Radius 4 px, `--elev-card`, Farben Sheet 100 / 400 / Azure 600 / Sheet 200 / 300, wachsen nacheinander (90 ms Versatz, 560 ms). **Themenleiste** `.pillar-hero__themen`: Grid mit Zellen auf weißem Grund, Titel Outfit 500 H3, Anzahl Caption gedämpft, Hover `--surface-sunken`, mobil 2 Spalten. Titel, Lead und Aktionen steigen versetzt ein (`hero-enter`, 120 / 220 / 300 ms).

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
