---
system: papier
typ: seitentyp
art: Piece
modul: article
areas:
- main
felder: 12
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Artikel (Piece)

Inhaltstyp der Artikel. Die Einzelansicht rendert `ArticlePage.astro` aus dem Piece (siehe [[Artikel-Seite]]).

## Felder im Schema (12)

Ausgelesen aus `backend/modules/article/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `main` | area | Hauptinhalt | 22 Widget-Typen erlaubt |
| `_author` | relationship | Autor | verknüpft mit `person`; max. 1 |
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
