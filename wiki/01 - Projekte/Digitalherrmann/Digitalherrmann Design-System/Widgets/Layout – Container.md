---
system: papier
typ: widget
gruppe: Seitenaufbau
schluessel: content-container
label: Layout – Container
frontend: frontend/src/widgets/ContentContainerWidget.astro
backend: backend/modules/content-container-widget/index.js
client_js: false
felder: 1
wurzelklasse: ce-container container
stil_reiter: width, alignment, border
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Layout – Container

Registry-Schlüssel `content-container` · Gruppe Seitenaufbau

Schlanker Rahmen ohne Überschrift und Hintergrund. Breite, Ausrichtung, Rahmen über den Stil-Reiter.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentContainerWidget.astro` |
| Backend-Modul | `backend/modules/content-container-widget/index.js` |
| Wurzelklasse | `ce-container container` |

Stil-Reiter (Apostrophe `styles`): `width`, `alignment`, `border`

## Felder im Schema (1)

Ausgelesen aus `backend/modules/content-container-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `main` | area | Hauptinhalt | 22 Widget-Typen erlaubt |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
