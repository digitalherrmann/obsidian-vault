---
system: papier
typ: seitentyp
art: Piece
modul: person
felder: 7
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Person (Piece)

Autorinnen und Autoren. Wird im Artikel über die Beziehung `_author` verknüpft; ohne Auswahl greift die Standard-Person.

## Felder im Schema (7)

Ausgelesen aus `backend/modules/person/index.js` (eigene Felder des Moduls, ohne die geerbten Apostrophe-Standardfelder).

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `role` | string | Rolle |  |
| `_portrait` | relationship | Porträt | verknüpft mit `@apostrophecms/image`; max. 1 |
| `bio` | string | Kurzbiografie |  |
| `email` | string | E-Mail |  |
| `profileUrl` | url | Profil-URL |  |
| `socialLinks` | array | Profile | Unterfelder: `url` |
| `isDefaultAuthor` | boolean | Standard-Autor | Standard `False` |

Kapitel [[09 Seitentypen]]
