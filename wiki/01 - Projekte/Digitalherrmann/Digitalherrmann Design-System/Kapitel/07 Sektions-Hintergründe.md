---
system: papier
typ: kapitel
nummer: 7
thema: Sektions-Hintergründe
tags:
- design-system
- papier
---

# Kapitel 7 · Sektions-Hintergründe

Das Feld `hintergrund` jedes Widgets mit Hintergrund-Feldern bestimmt die Papier-Metapher der Sektion. Das ist das eigentliche Stil-Vokabular des Systems.

| Wert | Name | Beschreibung |
|---|---|---|
| `transparent` | Transparent | Kein Hintergrund (bei Boxen: weiße Karte). |
| `hell` | Hell | `--surface-sunken` (Canvas 2). |
| `weiss` | Weiß | Reines Weiß. |
| `body` | Seitengrund | `--surface-base` (Canvas). |
| `dunkel` | Dunkel | Dunkel-Verlauf, weißer Text. |
| `hero` | Hero – Start | Weiß, Fächer-Animation (Startseite). |
| `streifen` | Hero – Marketing | Drei diagonale Verlaufsbänder rechts (Breiten 56 / 32 / 14 %), schwenken beim Laden wie ein Scheinwerfer von −55° auf 0°. Sheet 50 → Sheet 400. |
| `hero-ki` | Hero – KI | Drei gestaffelte, diagonal geschnittene Verlaufsflächen oben rechts, fliegen von rechts ein, untere Hairline. |
| `hero-design` | Hero – Design | Drei frei stehende, gedrehte Quadrate oben rechts. |
| `hero-develop` | Hero – Develop | Fünf liegende Balken, wachsen gestaffelt von links (scaleX). Rich-Text max. 60 %. |
| `hero-optimize` | Hero – Optimize | Fünf stehende Chart-Balken klein/hell → groß/dunkel, wachsen von unten (scaleY). Rich-Text max. 60 %. |
| `hero-pillar` | Hero – Pillar | Raster plus zwei einschwingende Quadrate. Padding fix oben 0, unten 0,5rem. |
| `schwerpunkt` | Dunkles Band | Schräges, vollbreites Band im Dunkel-Verlauf, oben und unten diagonal geschnitten `polygon(0 clamp(24px,4vw,56px),100% 0,100% calc(100% - clamp(24px,4vw,56px)),0 100%)`. Eckflächen frei wählbar. Padding verdoppelt sich auf 96 px. |
| `zettel` | Zettel dunkel | Weißes Blatt −0,8° gedreht, Radius 4 px, `--elev-card`, dahinter ein zweites Blatt (+1,8°, Versatz 10 / 12 px, Verlauf Sheet 200 → 300). |
| `zettel-hell` | Zettel hell | Weißes Blatt −0,7° auf blauem Blatt (Sheet 400, +1,6°). |
| `infobox` | InfoBox / CTA | Verlauf Sheet 500 → Azure 600, Radius 6 px, `--elev-feature`, aufgerollte Ecke 64 px, Text immer weiß, weißer Button. |
| `bild`, `bild-parallax`, `bild-layer` | Bild | Hintergrundbild, optional Parallax oder Farbebene (Tinte / Blau / Weiß / Eigen, Luminanz 0–100 %, Helligkeit 0–200 %), Textfarbe hell oder dunkel. |

Weitere Schalter: `schatten` (dauerhaft `--elev-card-hover`), `kiKennzeichnung` (keine / nur Symbol / generiert / bearbeitet).

> **Dark-Anchor-Regel:** Jeder dunkle Modus setzt `[data-surface='anchor']`. Überschriften, Trennlinien und Fließtext kehren sich dort auf Weiß um. Verschachtelte helle Karten erhalten ihre normale Textfarbe zurück.

### Beispiel: Zettel hell und Zettel dunkel

Die Abbildung beider Zettel-Varianten steht in der PDF. Die Werte stehen in der Tabelle oben.


---
Zurück: [[06 Komponenten]] · [[Design-System]] · Weiter: [[08 Widget-Katalog]]
