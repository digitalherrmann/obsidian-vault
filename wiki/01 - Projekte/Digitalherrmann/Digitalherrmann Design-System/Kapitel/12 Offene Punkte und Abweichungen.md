---
system: papier
typ: kapitel
nummer: 12
thema: Offene Punkte und Abweichungen
tags:
- design-system
- papier
---

# Kapitel 12 · Offene Punkte und Abweichungen

### 12.1 Abweichungen zwischen Doku und Code

> Beim Erstellen dieser Dokumentation wurden die Token-Dateien gegen `docs/design-system-claude-design.md` geprüft. Folgende Werte weichen ab, in dieser PDF gilt der Code:

| Token | Doku-Datei | Code |
|---|---|---|
| `--text-muted` (hell) | Navysoft `#3E5D79` | Ink `#06101A` |
| `--text-muted` (Nacht) | `#A5BACB` | `#DCE8F1` |
| `--text-ink` | nicht erwähnt | neu: `#06101A` hell, `#FFFFFF` Nacht |
| `--edge-highlight` | nicht erwähnt | neu: Weiß 80 % hell, Weiß 14 % Nacht |
| `--header-hoehe` | nicht erwähnt | 6,625rem (neben `--header-height` 74 px) |
| `--col-ink` | nicht erwähnt | `#06101A`, tiefes Schwarz für gedämpften Text |

Die Schreibweise der Anschrift weicht ebenfalls ab: Das Impressum nennt „Gothering 16“, die Fußzeile der Website „Goethering 16“. Diese Dokumentation verwendet „Goethering 16“.

### 12.2 Stand der Apple-Design-Optimierung

**Erledigt (29.10.2026):** Dark Mode (Thema Nacht, Umschalter, Persistenz, No-Flash-Script), Material-Stufen thin / regular / thick in Header und Mega-Menü, Spring-Tokens bei Buttons und Karten, `prefers-contrast`, `prefers-reduced-transparency`, `forced-colors`, Altlast `_OBSOLETE/` (35 Dateien) entfernt.

| # | Offener Punkt | Beschreibung |
|---|---|---|
| 1 | Radien vereinheitlichen | Aktuell 2 / 4 / 6 / 8 / 12 px und 999 px nebeneinander. Apple-typisch wäre eine kleine Stufenleiter (z. B. 8 / 12 / 20) mit konzentrischen Radien. |
| 2 | Gewicht 200 bei kleineren Größen | H2 `fluid(36, 50,6)` in 200 und Pillar-H1 in H2-Größe liegen an der Lesbarkeitsgrenze. Prüfen: Mindestgewicht 300 unter ca. 40 px. |
| 3 | Typo-Skala und Rhythmus | Zwei Systeme (fluid-Tokens und freie rem-Werte in Guides, Bereiche, Subnav, Schritte). Zeilenabstand Body 1,72 gegen 1,5–1,6 prüfen. |
| 4 | Restliche Hartwerte | `rgb(11 107 176 / .06)` (Rasterlinien), `rgb(155 211 241 / ·)` (Subnav), Rotationswerte, 0,84rem / 0,95rem. |
| 5 | Schatten-System | Vier `--shadow-*`, vier `--elev-*` und viele Einzelwerte auf eine Skala reduzieren. |
| 6 | Feste Dauerwerte | `0.2s` / `0.25s` in einzelnen Partials auf `--dur-*` / `--ease-*` umstellen. |
| 7 | Subnav-Tafel | Noch eine volle Azure-700-Fläche. Material dort bräuchte weißen Text mit gemessenem Kontrast. |
| 8 | Dichte und Weißraum | Sektionsabstand bis 160 px, Hero-Padding im Artikel nur 14 px: eine Abstandsskala statt zweier (`--raum-*` + `--space-*`). |
| 9 | Hero-Varianten | Acht Hintergrund-Animationen mit je eigener Geometrie. Auf eine kleine Familie reduzieren. |
| 10 | Interaktionszustände | Hover, Fokus, Aktiv, Disabled, Ladezustand: Matrix je Komponente fehlt. |
| 11 | Rechtsseite | Hat noch kein eigenes Layout (Inhaltsverzeichnis fehlt). |
| 12 | Hero-Untertitel | Überlappt auf breiten Viewports die Hero-Blätter (auch im hellen Thema). |

---
Zurück: [[11 Icons, Bilder, Code]] · [[Design-System]]
