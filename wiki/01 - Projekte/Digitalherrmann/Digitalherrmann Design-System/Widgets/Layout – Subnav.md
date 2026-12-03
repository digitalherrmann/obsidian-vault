---
system: papier
typ: widget
gruppe: Seitenaufbau
schluessel: layout-subnav
label: Layout – Subnav
frontend: frontend/src/widgets/LayoutSubnavWidget.astro
backend: backend/modules/layout-subnav-widget/index.js
client_js: false
felder: 2
wurzelklasse: layout-subnav, subnav
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Layout – Subnav

Registry-Schlüssel `layout-subnav` · Gruppe Seitenaufbau

Bereichsnavigation aus dem Seitenbaum für die Sidebar. Einstiegsseite, Verhalten mitlaufend oder statisch.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/LayoutSubnavWidget.astro` |
| Backend-Modul | `backend/modules/layout-subnav-widget/index.js` |
| Wurzelklasse | `layout-subnav, subnav` |

## Felder im Schema (2)

Ausgelesen aus `backend/modules/layout-subnav-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `_einstieg` | relationship | Einstiegsseite | verknüpft mit `@apostrophecms/any-page-type`; max. 1 |
| `verhalten` | select | Verhalten | Werte: `mitlaufend`, `statisch`; Standard `mitlaufend` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
