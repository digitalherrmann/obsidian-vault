---
system: papier
typ: seitentyp
art: Seite
schluessel: sitemap-page
modul: sitemap-page
template: SitemapPage.astro
areas:
- main
felder: 11
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Sitemap & Suche

Registry-Schlüssel `sitemap-page` · Template `frontend/src/templates/SitemapPage.astro`

Funktionale Seite: Sitemap und Suche.

## Felder im Schema (11)

Ausgelesen aus `backend/modules/sitemap-page/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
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
