---
system: papier
typ: seitentyp
art: Seite
schluessel: legal-page
modul: legal-page
template: LegalPage.astro
areas:
- main
felder: 11
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Rechtsseite

Registry-Schlüssel `legal-page` · Template `frontend/src/templates/LegalPage.astro`

Template `LegalPage.astro`. Datenschutz **und** Impressum: ein Seitentyp, unterschiedlicher Inhalt. `<section class="legal-page container cms-page--sections">` mit Area `main`, einspaltige Lesespalte. Aufbau: Sektion mit Titel (H1 Outfit 200) → Rich-Text-Kapitel (H2 Outfit 200, H3 500) → Listen (Marker Azure 600), Links unterstrichen → optional Accordion. Ruhig, kein Hero-Effekt, Hintergrund `body` oder `weiss`, Lesebreite 44rem, Tabellen max. 100 %.

**Geplant (im Code vorbereitet, nicht verdrahtet):** mitlaufendes Inhaltsverzeichnis, Layout `.mit-sidebar` (Inhalt `1fr` + Sidebar 300 px ab 1000 px, sticky; darunter Sidebar **unter** dem Inhalt).

## Felder im Schema (11)

Ausgelesen aus `backend/modules/legal-page/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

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
