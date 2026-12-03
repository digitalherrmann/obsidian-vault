---
system: papier
typ: widget
gruppe: Hero und Animation
schluessel: content-animation
label: Content – Animationen
frontend: frontend/src/widgets/ContentAnimationWidget.astro
backend: backend/modules/content-animation-widget/index.js
client_js: false
felder: 4
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Content – Animationen

Registry-Schlüssel `content-animation` · Gruppe Hero und Animation

Hero-Animation als eigenes Element. Animation `balken` oder `hero-pillar`, Ausrichtung oben / links / unten / rechts, Größe 10–100 %, Ablauf einmal / Schleife / Endzustand.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/ContentAnimationWidget.astro` |
| Backend-Modul | `backend/modules/content-animation-widget/index.js` |

## Felder im Schema (4)

Ausgelesen aus `backend/modules/content-animation-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `animation` | select | Animation | Werte: `balken`, `hero-pillar`; Standard `balken` |
| `ausrichtung` | select | Ausrichtung im Container | Werte: `oben`, `links`, `unten`, `rechts`; Standard `rechts` |
| `groesse` | range | Größe (% des verfügbaren Platzes) | Standard `40`; max. 100 |
| `ablauf` | select | Ablauf | Werte: `einmal`, `schleife`, `ende`; Standard `einmal` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
