---
system: papier
typ: kapitel
nummer: 1
thema: Prinzipien und Architektur
tags:
- design-system
- papier
---

# Kapitel 1 · Prinzipien und Architektur

Das Design-System „Papier“ beschreibt ein Blatt auf dem Tisch: eine ruhige, blau getönte Fläche, Tiefe nur durch weiche Schatten, wenige Farben und viel Hierarchie über das Schriftgewicht.

### Architektur in drei Sätzen

ApostropheCMS (Backend, Port 3000) besitzt Schemas, Widgets, Seitentypen und die Redaktions-Oberfläche. Astro (Frontend, Port 4321) rendert die Inhalte per REST und ermöglicht In-Context-Editing. Jede Seite besteht aus **Areas**, in die Redakteure Widgets legen. Das Design lebt deshalb in den Widgets und ihren Hintergrund-Modi, nicht in fest verdrahteten Seitenvorlagen.

### Die neun Prinzipien

| # | Prinzip | Inhalt |
|---|---|---|
| 1 | **Blatt auf dem Tisch** | Blau getönte Fläche. Tiefe nur durch weiche, blau getönte Schlagschatten, nie durch neutrales Grau, Glow oder Lichtkante. |
| 2 | **Hierarchie über Gewicht** | Display, H1, H2 sehr leicht (200). H3 und Titel kräftiger (500). Fließtext leicht (300). UI, Buttons, Chips kräftig (600). |
| 3 | **Zwei Schriften** | Outfit für Überschriften, Manrope für Fließtext und UI. Source Code Pro nur für die Dachzeile der Pillar- und Artikel-Hero. |
| 4 | **Eine Metapher pro Sektion** | Fächer, lose Blätter, Stufen-Fächer, dunkles Band mit Notizzetteln, Blatt auf dem Tisch, leuchtendes Blatt mit aufgerollter Ecke. Ein Element-Stil wird nicht in zwei Sektionen wiederholt. |
| 5 | **Diagonale Kanten, leichte Drehung** | ±0,6 bis 1,8 Grad sind das Formprinzip. Die Rotation läuft über `--tilt`, nicht hart pro Karte. |
| 6 | **Kleine Radien** | Karten und Blätter 4 px, Hero- und CTA-Blatt 6 px, Buttons 12 px, Chips 6 px, Pillen 999 px. |
| 7 | **Zwei Lade-Momente** | Hero-Animation und Streifen-Eindrehen. Sonst keine Entrance- oder Scroll-Reveal-Animation. Interaktions-Motion 120 bis 320 ms. |
| 8 | **Barrierefreiheit als Randbedingung** | WCAG 2.2 AA: Kontrast ab 4,5:1, Klickziele ab 44 px (Minimum 24 px), sichtbarer Fokus, `prefers-reduced-motion`, ein H1, Skip-Link. |
| 9 | **Journey pro Seite** | Versprechen, Beweis, Vertiefung, Person oder Vertrauen, Handlung. Primäres Ziel: „Projekt anfragen“. |

### Sprache und Ton

Deutsch, Satzschreibung. Keine Versal-Labels, kein „→“ als Textzeichen (Pfeile sind Icons), keine „A · B · C“-Metazeilen.

### Verboten

> ALL-CAPS-Eyebrows · „A · B · C“-Metazeilen · „→“ als Textzeichen · Scroll-Reveal · identische Kartenstile in mehreren Sektionen · neutrale graue Schatten · warmes Creme oder Terracotta · Gradient-Washes als bloße Dekoration · Monospace ohne Grund (Ausnahme: Pillar- und Artikel-Dachzeile) · „große Zahl + kleines Label“ als Standardkachel.

### Zwei Themen: Papier und Nacht

Dieselben Rollen, zwei Wertesätze. `data-theme="light|dark"` am `<html>` gewinnt, gesetzt von einem Inline-Script im `<head>` vor dem ersten Paint (gespeicherte Wahl in `localStorage`, sonst `prefers-color-scheme`). Ohne JavaScript greift die Media Query. Im Bearbeitungsmodus ist das Thema immer hell. Der Umschalter sitzt im Header (Mond im hellen, Sonne im dunklen Thema).


---
[[Design-System]] · Weiter: [[02 Farbe]]
