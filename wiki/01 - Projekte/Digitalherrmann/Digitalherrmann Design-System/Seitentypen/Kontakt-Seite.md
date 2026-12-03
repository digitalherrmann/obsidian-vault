---
system: papier
typ: seitentyp
art: Seite
schluessel: contact-page
modul: contact-page
template: ContactPage.astro
areas:
- main
felder: 11
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Kontakt-Seite

Registry-Schlüssel `contact-page` · Template `frontend/src/templates/ContactPage.astro`

Einspaltig `.contact-page`, Widget `form` und Kontaktwege, Ablauf (`schritte`), kurze FAQ.

## Felder im Schema (11)

Ausgelesen aus `backend/modules/contact-page/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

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
