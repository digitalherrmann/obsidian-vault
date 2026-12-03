---
system: papier
typ: kapitel
nummer: 4
thema: Abstände, Raster, Form
tags:
- design-system
- papier
---

# Kapitel 4 · Abstände, Raster, Form

### 4.1 Abstandsskala --space-*

Die Papier-Skala reicht von 4 bis 64 px, dazu der fluide Sektionsabstand. Sie steht neben der älteren Skala `--raum-*` (4.2); eine projektweite Umstellung ist offen (Kapitel 12, Punkt 8).

| Token | Wert |
|---|---|
| `--space-1` | 4 px |
| `--space-2` | 8 px |
| `--space-3` | 12 px |
| `--space-4` | 16 px |
| `--space-5` | 24 px |
| `--space-6` | 32 px |
| `--space-7` | 48 px |
| `--space-8` | 64 px |
| `--space-section` | clamp(4rem, 9vw, 10rem), also 64 bis 160 px |

### 4.2 Ältere Skala und Layout-Tokens

| Token | Wert | Verwendung |
|---|---|---|
| `--raum-1` bis `--raum-5` | 0,5 / 1 / 2 / 3,5 / 6 rem | ältere Abstandsskala |
| `--space-section` | clamp(4rem, 9vw, 10rem) | padding-block einer Sektion (64 bis 160 px) |
| `--raum-sektion` | clamp(3,5rem, 8vw, 6rem) | padding-block einer `<section>` |
| `--raum-abschnitt` | clamp(0,5rem, 1,25vw, 0,875rem) | Abschnittskopf zu Inhalt |
| `--raum-rand` | clamp(1rem, 3,5vw, 2,5rem) | Seitenrand im Container |
| `--raum-spalten` | clamp(1,5rem, 4vw, 3rem) | Rasterlücke mehrspaltig |
| `--content-width-standard` | 1240 px | Standard-Inhaltsbreite (auch `--breite-inhalt`, `--content-max-width`) |
| `--container` | min(1240px, 100% − 2 × --raum-rand) | Container |
| `--breite-lesen` | 44rem | Lesetexte (Ausnahme Hero: 100 %) |
| `--header-height` | 74 px | Start, schrumpft beim Scrollen auf 58 px |
| `--header-hoehe` | 6,625rem | älterer Wert, Scroll-Offset |
| `--karte-min` | 17rem | minmax() der Kartenreihe |
| `--ziel-min` | 24 px | WCAG 2.2 AA Mindest-Klickgröße |

Breakpoints im Code: 560, 640, 700, 860, 900 und 1000 px. Mobil zuerst, Mehrspaltigkeit ab 900 px.

### 4.3 Form, Elevation, Fokus

| Token | Wert |
|---|---|
| `--radius` | 4 px |
| `--radius-fokus` | 2 px |
| `--fokus-breite` / `--fokus-abstand` | 2 px / 3 px, Farbe Azure 600 (auf Dunkel weiß) |
| `--hover-hebung` | −3 px (Karten heben beim Hover) |
| Radien im Einsatz | 2 (Fokus), 4 (Karten, Blätter), 6 (Hero-/CTA-Blatt, Chips), 8, 12 (Buttons), 999 (Pillen) |

#### Schatten --shadow-1…4

Die Farbe kommt immer über `rgb(var(--shadow-rgb) / ·)`: im hellen Thema `10 65 115` (blau getönt), im dunklen `0 0 0`.

| Token | Papier (hell) | Nacht (Deckkraft) |
|---|---|---|
| `--shadow-1` | 0 1px 2px, 8 % | 40 % |
| `--shadow-2` | 0 4px 12px −2px, 14 % | 50 % |
| `--shadow-3` | 0 12px 32px −8px, 20 % | 55 % |
| `--shadow-4` | 0 28px 64px −16px, 28 % | 60 % |

#### Elevation --elev-*

| Token | Wert | Einsatz |
|---|---|---|
| `--elev-card` | 0 14px 30px −18px, 35 % | Karten, Blätter, Ghost-Button |
| `--elev-card-hover` | 0 34px 60px −28px, 45 % | Hover, Schalter „Schatten“ |
| `--elev-raised` | 0 24px 48px −24px, 35 % plus 0 4px 10px −4px, 12 % | schwebende Flächen |
| `--elev-feature` | 0 36px 64px −30px, 55 % | InfoBox / CTA, Sections-Hover |

Dunkles Thema: Schatten 0 0 0 mit höherer Deckkraft (.40 / .50 / .55 / .60).


---
Zurück: [[03 Typografie]] · [[Design-System]] · Weiter: [[05 Bewegung, Material, Linien]]
