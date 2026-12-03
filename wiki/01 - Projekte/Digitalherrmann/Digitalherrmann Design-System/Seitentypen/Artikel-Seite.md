---
system: papier
typ: seitentyp
art: Piece-Seite
schluessel:
- article-page:index
- article-page:show
modul: article-page
template: ArticleIndexPage.astro, ArticlePage.astro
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

# Artikel-Seite

Registry-Schlüssel `article-page:index`, `article-page:show` · Template `frontend/src/templates/ArticleIndexPage.astro, ArticlePage.astro`

#### a) Indexansicht ArticleIndexPage.astro (Registry-Key article-page:index, Wurzel .article-index-page)

Struktur wie die Pillar-Seite: Hero (volle Breite) + Sidebar (≤ 240 px) + Main. Die Artikelliste kommt als Widget (Karten oder Guides), Apostrophe liefert `aposData.pieces`. H2 in der Indexansicht in H3-Größe mit Gewicht 500.

#### b) Einzelansicht ArticlePage.astro (Registry-Key article-page:show, Wurzel .article-page, Daten aus piece)

`<article class="article-page container cms-page--sections">` mit Area `piece.main`. Einspaltig, keine Sidebar. Piece-Felder: `title`, `main`, `_author` (Relationship `person`, ohne Auswahl greift die Standard-Autorin oder der Standard-Autor), SEO. `SchemaOrg.astro` erzeugt Article-Markup.

| Anpassung | Wert |
|---|---|
| Hero-Animationen | `hero-pillar`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `fan` auf 50 % skaliert, 2 rem vom rechten Rand. |
| `streifen` | Bänder auf 28 / 16 / 7 % Breite, 2 rem Abstand rechts. |
| Hero-Text | H1 in H2-Größe, Hero-Padding 30 % des Standards (ca. 14 px). |
| Lesetext | Outfit-H2 200, Fließtext Manrope 300, Zeilenhöhe 1,72, max. 44rem. |
| Typischer Aufbau | Hero-Sektion → Lead → Rich-Text (Lesebreite) → Kanal-Karten / Guides → Zitat → Bild/Video → Autorenbox → „Verwandte Bereiche“ → CTA. |

## Felder im Schema (13)

Ausgelesen aus `backend/modules/article-page/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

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
