---
system: papier
typ: seitentyp
art: Seite
schluessel: redirect-page
modul: redirect-page
template: RedirectPage.astro
felder: 6
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Weiterleitungsseite

Registry-Schlüssel `redirect-page` · Template `frontend/src/templates/RedirectPage.astro`

Funktionale Seite: leitet auf ein anderes Ziel weiter.

## Felder im Schema (6)

Ausgelesen aus `backend/modules/redirect-page/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `linkType` | select | Linkziel | Werte: `page`, `file`, `url`; Standard `page` |
| `_linkPage` | relationship | Seite | verknüpft mit `@apostrophecms/any-page-type`; max. 1 |
| `_linkFile` | relationship | Datei | verknüpft mit `@apostrophecms/file`; max. 1 |
| `linkUrl` | url | URL |  |
| `linkAlt` | string | Alt-Text / Linktitel |  |
| `linkTarget` | checkboxes | Verhalten | Werte: `_blank` |

Kapitel [[09 Seitentypen]]
