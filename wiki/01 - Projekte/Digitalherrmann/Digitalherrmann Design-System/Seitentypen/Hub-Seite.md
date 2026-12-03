---
system: papier
typ: seitentyp
art: Seite
schluessel: hub-page
modul: hub-page
template: HubPage.astro
areas:
- main
felder: 12
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Hub-Seite

Registry-Schlüssel `hub-page` · Template `frontend/src/templates/HubPage.astro`

Template `HubPage.astro`. Themenbereich mit Unterbereichen und FAQ (z. B. `/marketing/`). `<section class="hub-page container cms-page--sections">` mit einer Area `main`, keine Sidebar. Felder: `title`, `navLabel` (Hauptnavigation zeigt kurze englische Wörter, Seitentitel bleibt deutsch), `main`, SEO.

| # | Typischer Aufbau (Area-Reihenfolge) |
|---|---|
| 1 | `page-hero` (Papier-Fächer mit Themenleiste) oder Sektion mit Hero-Hintergrund des Bereichs (`streifen` = Marketing, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`). |
| 2 | Unterbereiche als Boxen (Standard-Karten oder `chart`-Treppe), Content-Guides (Liste). |
| 3 | Hervorhebung als „Dunkles Band“ oder `infobox`. |
| 4 | FAQ (`content-accordion`). |
| 5 | Verwandte Bereiche (`content-bereiche`), CTA. |

Stilregel: Navigation und Hero tragen die Bereichsidentität. Die Akzentfarbe ist für alle Bereiche gleich.

## Felder im Schema (12)

Ausgelesen aus `backend/modules/hub-page/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `copyContent` | copyContentButton | Inhalt aus anderer Seite übernehmen |  |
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
