---
system: papier
typ: komponente
abschnitt: '6.14'
kapitel: '[[06 Komponenten]]'
tags:
- design-system
- papier
---

# Fokus

Global in `base/_reset.scss`: `:focus-visible` zeichnet eine Kontur von 2 px (`--fokus-breite`) in `--border-interactive` (Azure 600) mit 3 px Abstand (`--fokus-abstand`) und 2 px Rundung (`--radius-fokus`). `:focus:not(:focus-visible)` hat keine Kontur, Mausklicks zeigen also keinen Ring. Formularfelder färben zusätzlich ihren Rahmen. Auf dunklen Flächen ist der Ring weiß, unter `prefers-contrast: more` 3 px breit, unter `forced-colors` 3 px in `Highlight`. Textauswahl: Azure 600 mit 30 % Deckkraft.

Kapitel [[06 Komponenten]]
