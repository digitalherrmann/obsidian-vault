---
system: papier
typ: seitentyp
art: Seite
schluessel: pillar-page
modul: pillar-page
template: PillarPage.astro
areas:
- hero
- sidebar
- main
felder: 13
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Pillar-Seite

Registry-Schlüssel `pillar-page` · Template `frontend/src/templates/PillarPage.astro`

Template `PillarPage.astro`. Unterthema (z. B. `/marketing/online-marketing/`) mit Navigation in der Sidebar. Drei Areas. Mobil (< 900 px) einspaltig, Sidebar über dem Main. Abstand Spalten 32 px, 2 rem Abstand zum Hero. Widgets in den Spalten füllen die Spaltenbreite (kein zweiter Container).

```
.pillar-page
├─ .pillar-hero-bereich      Area `hero`   volle Breite, unbegrenzt
└─ .pillar-layout.container  Grid
   ├─ aside.pillar-layout__sidebar   Area `sidebar`  (≤ 240 px, ab 900 px links)
   └─ .pillar-layout__main           Area `main`     (Rest der 1240 px)
```

| Bereich | Stil |
|---|---|
| Hero | Kompakte Sektion, Padding oben/unten 12 px, Hairline unten `rgb(11 46 76/.1)`. Dachzeile in **Source Code Pro**, 0,8rem, Azure 600, ohne Chip („// Marketing / Online-Marketing“). H1 in Größe einer H2 (Outfit 200, max. 40rem), Kernphrase 500 Azure 600. Lead (Rich-Text) max. 45 % Breite, 1rem, 300, gedämpft, Zeilenhöhe 1,65. Hintergrund `hero-pillar` oder anderer Hero-Modus. |
| Sidebar | Widget **Layout – Subnav**: blaue Tafel Azure 700, sticky `top = Header + 12 px`, aufklappbare Gruppen aus dem Seitenbaum. |
| Main | Content-Guides (Liste), Boxen, Text, Accordion, Bereiche-Zeile. |
| Felder | `title`, `navLabel`, `hero`, `sidebar`, `main`, SEO. |

## Felder im Schema (13)

Ausgelesen aus `backend/modules/pillar-page/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `hero` | area | Hero (volle Breite, über den Spalten) | 22 Widget-Typen erlaubt |
| `sidebar` | area | Sidebar (linke Spalte) | 22 Widget-Typen erlaubt |
| `main` | area | Hauptinhalt | 22 Widget-Typen erlaubt |
| `metaTitle` | string | Meta-Titel |  |
| `metaDescription` | string | Meta-Beschreibung | max. 200 |
| `canonicalUrl` | url | Canonical-URL |  |
| `_ogImage` | relationship | Social-Sharing-Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `ogImageAlt` | string | Alt-Text für Social-Bild |  |
| `schemaAbout` | string | Thema (schema.org) |  |
| `schemaMentions` | string | Erwähnte Themen (schema.org) |  |
| `noindex` | boolean | Von Suchmaschinen ausschließen (noindex) | Standard `False` |
| `datePublished` | date | Veröffentlicht am |  |
| `dateModified` | date | Zuletzt geändert am |  |

Kapitel [[09 Seitentypen]]
