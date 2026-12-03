# Digitalherrmann Design-System „Papier“ – Dokumentation

**Stand:** 28.11.2026 (Erstfassung 15.11.2026, gegen den Code neu geprüft) · **Quelle:** Code im Repository (`frontend/src/styles/`, `frontend/src/widgets/`) und `docs/design-system-claude-design.md`

Alle Werte, Regeln und Beispiele von digitalherrmann.de: Tokens, Typografie, Komponenten, Widgets und Seitentypen in den Themen Papier und Nacht. Dies ist die Textfassung der PDF `docs/design-system-dokumentation.pdf`; die visuellen Beispiele (Farbfelder, Komponenten-Nachbauten, Federkurven) stehen nur in der PDF. Die Obsidian-Fassung mit Datenbank-Ansichten liegt unter `docs/obsidian/Digitalherrmann Design-System/`.

---

## Überblick · Inhaltsverzeichnis

- 1. Prinzipien und Architektur – Haltung, Verbote, Journey
- 2. Farbe – Palette, Status, Themen, Kontraste
- 3. Typografie – Schriften, Skala, Gewichte
- 4. Abstände, Raster, Form – Spacing, Elevation, Fokus
- 5. Bewegung, Material, Linien – Dauern, Federn, Glas
- 6. Komponenten – mit Beispielen in Hell und Nacht
- 7. Sektions-Hintergründe – das Stil-Vokabular
- 8. Widget-Katalog – alle Bausteine der Redaktion
- 9. Seitentypen – Aufbau, Areas, Dramaturgie
- 10. Barrierefreiheit und Qualität – WCAG 2.2 AA, Systemeinstellungen
- 11. Icons, Bilder, Code-Konventionen – 71 Icons, Bildhelfer, Registries
- 12. Offene Punkte und Abweichungen – Stand der Optimierung

> **Hinweis zur Quelle:** Die Werte in dieser Dokumentation stammen aus den Token-Dateien im Code (`tokens/_primitives.scss`, `_semantic.scss`, `_type.scss`, `_space.scss`, `_elevation.scss`, `_motion.scss`, `_material.scss`). Wo die Beschreibung in `docs/design-system-claude-design.md` davon abweicht, gilt der Code. Abweichungen stehen in Kapitel 12.

---

## Kapitel 1 · Prinzipien und Architektur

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

## Kapitel 2 · Farbe

Die Palette hat eine Primärfarbe (Azure 600), eine Textfarbe (Navy 900, kein Schwarz) und eine Skala von Blatt-Tönen. Komponenten nutzen Rollen, nie die Primitive.

### 2.1 Papier-Palette (Primitive)

| Token | Hex | Rolle | Bester Textkontrast (Navy oder Weiß) |
|---|---|---|---|
| `--col-canvas` | #EDF1F5 | Seitengrund | 12.3:1 |
| `--col-canvas2` | #E4EAF0 | Footer, vertiefte Fläche | 11.5:1 |
| `--col-sheet50` | #F3F9FD | hellstes Blatt, Hover | 13.1:1 |
| `--col-sheet100` | #DCEFFA | Badges, Icon-Kreise, Hinweisbox | 11.8:1 |
| `--col-sheet200` | #C4E4F6 |  | 10.5:1 |
| `--col-sheet300` | #9BD3F1 | Linien, Akzente auf Dunkel | 8.6:1 |
| `--col-sheet400` | #5FBBEB | Logo-Blau, Verlaufsstart | 6.5:1 |
| `--col-sheet500` | #2FA8E8 | leuchtender Verlauf | 5.2:1 |
| `--col-azure600` | #0B6BB0 | Primärfarbe: Aktionen, Links | 5.6:1 |
| `--col-azure700` | #084F85 | Hover, Subnav-Tafel | 8.5:1 |
| `--col-deep800` | #0A4173 | Dunkel-Verlauf Ende | 10.4:1 |
| `--col-deep900` | #083253 | Text auf Verläufen | 13.2:1 |
| `--col-navy900` | #0B2E4C | Textfarbe (kein Schwarz) | 13.9:1 |
| `--col-navysoft` | #3E5D79 | gedämpfter Text (Altwert) | 6.9:1 |
| `--col-ink` | #06101A | tiefes Schwarz, gedämpfter Text | 19.1:1 |
| `--col-white` | #FFFFFF |  | 13.9:1 |
| `--col-black` | #000000 |  | 21.0:1 |

### 2.2 Statusfarben

Nur für Infobox und Explain-Box. Je Familie 13 Stufen (050 bis 975). Semantische Zuordnung: `--state-success` = mint700 (Fläche mint500), `--state-warning` = amber700 (amber500), `--state-info` = cyan700 (cyan500), `--state-critical` = crimson700 (crimson500).

| Familie | 050 | 500 | 700 | 975 |
|---|---|---|---|---|
| amber | #FFF5E9 | #C58000 | #865600 | #100400 |
| cyan | #E9FAFF | #00A2BD | #006E81 | #00090E |
| mint | #E2FFEF | #00AB75 | #00744E | #000B04 |
| crimson | #FFF4F3 | #E85C58 | #AA2F30 | #190000 |

Alle 13 Stufen aus `tokens/_primitives.scss` (Token-Name `--col-{familie}{stufe}`, z. B. `--col-mint700`):

| Stufe | amber | cyan | mint | crimson |
|---|---|---|---|---|
| 050 | #FFF5E9 | #E9FAFF | #E2FFEF | #FFF4F3 |
| 100 | #FFE7CA | #C9F4FF | #B3FFD9 | #FFE4E1 |
| 200 | #FFCE91 | #88E8FF | #90EFC1 | #FFC8C3 |
| 300 | #F6AF4D | #47D3F1 | #6CD8A7 | #FFA39B |
| 400 | #E29513 | #00BBDA | #45C28D | #FD7A73 |
| 500 | #C58000 | #00A2BD | #00AB75 | #E85C58 |
| 600 | #A76C00 | #0089A0 | #009163 | #CD4442 |
| 700 | #865600 | #006E81 | #00744E | #AA2F30 |
| 800 | #643F00 | #005160 | #005639 | #83191C |
| 850 | #4C2E00 | #003D48 | #004129 | #68070F |
| 900 | #331D00 | #002831 | #002B1A | #4A0004 |
| 950 | #1C0D00 | #00141A | #00160B | #2A0001 |
| 975 | #100400 | #00090E | #000B04 | #190000 |

Die Flächen-Tokens heißen `--state-success-surface`, `--state-warning-surface`, `--state-info-surface` und `--state-critical-surface`.

### 2.3 Semantische Rollen in beiden Themen

Gemessen am Code in `tokens/_semantic.scss`. Primitive, die im Nacht-Thema umbelegt werden, sind die Flächen-Primitive (canvas, canvas2, sheet50/100/200). Akzent- und Verlaufsfarben (sheet300 bis 500, azure, deep, navy900, white) bleiben in beiden Themen gleich.

| Rolle | Papier (hell) | Nacht (dunkel) |
|---|---|---|
| `--surface-base` | #EDF1F5 | #0B1722 |
| `--surface-raised / --surface-sunken` | #E4EAF0 | #08121B |
| `--surface-card` | #FFFFFF | #102131 |
| `--col-sheet50` | #F3F9FD | #12263A |
| `--col-sheet100` | #DCEFFA | #16304A |
| `--col-sheet200` | #C4E4F6 | #1D3F5E |
| `--text-strong` | #0B2E4C | #F1F6FA |
| `--text-default` | #0B2E4C | #E1EBF3 |
| `--text-muted` | #06101A | #DCE8F1 |
| `--text-ink` | #06101A | #FFFFFF |
| `--text-accent` | #0B6BB0 | #7CCBF3 |
| `--text-accent-hover` | #084F85 | #B4E0F8 |
| `--border-hairline` | Navy 12 % | Weiß 16 % |
| `--edge-highlight` | Weiß 80 % | Weiß 14 % |
| `--shadow-rgb` | 10 65 115 | 0 0 0 |
| `--material-tint` | #F3F9FD | #12263A |
| `--stufe-3-von` | sheet200 | sheet300 |

> **Regel:** Text und Flächen immer über `--text-*` und `--surface-*`, Akzenttext über `--text-accent`. Nie `--col-navy900`, `--col-white` oder `--col-azure600` als Text- oder Kartenfarbe, sonst bricht der Dark Mode.

### 2.4 Verläufe (Signatur)

| Verlauf | Werte | Einsatz |
|---|---|---|
| Einband | 90°, Sheet 400 → Azure 600, 7 px hoch | Oberkante der Karten |
| Logo-Icon | diagonal, Sheet 400 → Azure 600 | Icon, Favicon |
| Leuchtendes Blatt | Sheet 500 → Azure 600 | InfoBox / CTA |
| Treppe | 165°, je Stufe ein Sheet-Ton zum nächsten (50→100 bis 400→500) | Chart-Boxen |
| Zweites Blatt | Sheet 200 → Sheet 300 | Zettel dunkel |

#### Akzent-Tokens --accent-*

`tokens/_pillars.scss` stellt eine Akzentleiter bereit. Der Mechanismus `data-pillar` (marketing, ki, design, webentwicklung, weboptimierung) bleibt erhalten, liefert aber für alle fünf Bereiche dieselben Werte: Papier kennt keine Themenfarben.

| Token | zeigt auf |
|---|---|
| `--accent-100` | `--col-sheet100` |
| `--accent-300` | `--col-sheet300` |
| `--accent-400` | `--col-sheet400` |
| `--accent-500` | `--col-sheet500` |
| `--accent-700` | `--col-azure700` |
| `--accent-900` | `--col-deep900` |
| `--accent-text` | `--text-accent` |

### 2.5 Kompatibilitäts-Aliase --c-*

Die Slugs stehen als Feldwerte in der Datenbank (Farbauswahl für Buttons, Infoboxen, Boxen). Die Namen dürfen nie geändert werden. Papier kennt kein Messing, deshalb zeigt `--c-messing` ersatzweise auf Azure.

| Alias | zeigt auf | Wert |
|---|---|---|
| `--c-tinte` | `--col-navy900` | #0B2E4C |
| `--c-blau` | `--col-azure600` | #0B6BB0 |
| `--c-blau-tief` | `--col-azure700` | #084F85 |
| `--c-logo-blau` | `--col-sheet400` | #5FBBEB |
| `--c-logo-blau-hell` | `--col-sheet300` | #9BD3F1 |
| `--c-eis` | `--col-sheet50` | #F3F9FD |
| `--c-porzellan` | `--col-canvas` | #EDF1F5 |
| `--c-messing` | `--col-azure600` | #0B6BB0 |
| `--c-messing-hell` | `--col-sheet400` | #5FBBEB |
| `--c-text` | `--col-navysoft` | #3E5D79 |
| `--c-text-hell` | `--col-sheet100` | #DCEFFA |
| `--c-linie` | `--col-sheet100` | #DCEFFA |
| `--c-weiss` | `--col-white` | #FFFFFF |
| `--c-tinte-mitte` | `--col-deep900` | #083253 |
| `--c-tinte-hell` | `--col-deep800` | #0A4173 |
| `--c-marker-dunkel` | `--col-sheet300` | #9BD3F1 |

### 2.6 Kontraste (gerechnet)

Berechnet nach WCAG 2.x (relative Luminanz). Text braucht 4,5:1, große Schrift und Grafik 3:1.

| Kombination | Vordergrund | Hintergrund | Verhältnis | Urteil |
|---|---|---|---|---|
| Text Navy 900 auf Seitengrund Canvas | #0B2E4C | #EDF1F5 | 12.26:1 | besteht |
| Text Navy 900 auf Weiß | #0B2E4C | #FFFFFF | 13.91:1 | besteht |
| Text Ink (muted) auf Weiß | #06101A | #FFFFFF | 19.15:1 | besteht |
| Navysoft (Altwert) auf Weiß | #3E5D79 | #FFFFFF | 6.89:1 | besteht |
| Akzent Azure 600 auf Weiß | #0B6BB0 | #FFFFFF | 5.61:1 | besteht |
| Akzent Azure 600 auf Canvas | #0B6BB0 | #EDF1F5 | 4.94:1 | besteht |
| Akzent Azure 600 auf Sheet 100 | #0B6BB0 | #DCEFFA | 4.75:1 | besteht |
| Weiß auf Azure 600 (Primärbutton) | #FFFFFF | #0B6BB0 | 5.61:1 | besteht |
| Weiß auf Azure 700 (Subnav) | #FFFFFF | #084F85 | 8.51:1 | besteht |
| Nacht: Text strong auf Canvas | #F1F6FA | #0B1722 | 16.64:1 | besteht |
| Nacht: Text muted auf Canvas | #DCE8F1 | #0B1722 | 14.53:1 | besteht |
| Nacht: Akzent auf Canvas | #7CCBF3 | #0B1722 | 10.08:1 | besteht |
| Nacht: Text auf Karte | #E1EBF3 | #102131 | 13.54:1 | besteht |
| Sheet 400 auf Canvas (nicht für Text!) | #5FBBEB | #EDF1F5 | 1.89:1 | durchgefallen |

> **Merke:** Sheet 400 (`#5FBBEB`) auf Canvas erreicht nur 1,88:1 und darf nie für Text oder bedeutungstragende Zahlen dienen. Die Guides-Nummern sind deshalb Azure 600. Das Skript `scripts/kontrast-pruefung.py` prüft neue Kombinationen.

### 2.7 Logo

| Element | Farbe | Hex |
|---|---|---|
| Icon-Verlauf Start (oben links) | Sheet 400 | #5FBBEB |
| Icon-Verlauf Ende (unten rechts) | Azure 600 | #0B6BB0 |
| Wortmarke „DIGITAL“ (Outfit 600) und „Herrmann“ (Outfit 200) | Navy 900 | #0B2E4C |

Das Icon ist ein abgerundetes Quadrat (Eckenradius 16 von 52) mit diagonalem Verlauf. Dateien: `docs/logo/digitalherrmann-logo.svg` (Wortmarke mit Icon, Text in Pfade umgewandelt), `digitalherrmann-icon.svg`, `digitalherrmann-favicon.svg`. Auf der Website liegen die Logos unter `frontend/public/ci/`. Alle Farbwerte als Liste: `docs/farbwerte.md`.

---

## Kapitel 3 · Typografie

Zwei Schriftfamilien, lokal als variable `woff2` eingebunden: Outfit (Gewicht 200 bis 500) und Manrope (300 bis 700). Source Code Pro (400) nur für die Dachzeile in Pillar und Artikel.

### 3.1 Tokens

| Token | Wert | Verwendung |
|---|---|---|
| `--font-display` | Outfit, OutfitFallback, system-ui | Überschriften |
| `--font-text` | Manrope, ManropeFallback, system-ui | Fließtext, UI |
| `--font-mono` | Source Code Pro, ui-monospace | nur Dachzeile Pillar/Artikel |
| `--fw-display` / `--fw-heading` | 200 | Display, H1, H2 |
| `--fw-subheading` | 500 | H3 bis H6, Titel |
| `--fw-body` | 300 | Fließtext |
| `--fw-ui` | 400 | Navigation, UI |
| `--fw-strong` | 600 | Buttons, Chips, Spaltenüberschriften |

### 3.2 Skala

Die Funktion `fluid(min,max)` interpoliert in px zwischen 360 und 1080 px Viewportbreite. Die Beispiele zeigen jeweils den Maximalwert.

| Stufe | Größe, Zeilenhöhe, Schrift | Beispiel |
|---|---|---|
| **Display** | fluid(47,25 – 81) LH 1,1 · LS 0,008em Outfit 200 | Papier wirkt |
| **H1** | clamp(2,925rem, 5,6vw, 5,0625rem) LH 1,1 · LS 0,008em Outfit 200 | Hardcoding und KI |
| **H2** | fluid(36 – 50,625) LH 1,15 · Outfit 200 | Fünf Themenbereiche |
| **H3** | fluid(21,375 – 23,625) LH 1,28 · Manrope 500 | Online-Marketing im Überblick |
| **H4 bis H6** | fluid(20,25 – 21,375) LH 1,3 · Manrope 500 | Kartentitel und Zwischenüberschrift |
| **Lead** | fluid(20 – 20) LH 1,6 · Manrope 300 | Der Lead führt in einen Abschnitt ein und ist größer als der Fließtext. |
| **Body** | fluid(16 – 16,5) LH 1,72 · Manrope 300 | Fließtext in Manrope 300 mit großzügiger Zeilenhöhe. Die Lesebreite ist auf 44rem begrenzt, damit Zeilen nicht zu lang werden. |
| **Body-Lead** | fluid(20 – 20,5) | Body-Lead für hervorgehobene Absätze. |
| **Body-S** | fluid(14 – 15) Manrope 300 | Kleiner Fließtext für Karten, Fußzeilen und Beschreibungen. |
| **Caption** | fluid(12 – 12,5) LS 0,06em · 600 | Caption, Untertitel, Datum |

### 3.3 Freie Skala (Rich-Text-Zeichenformat)

| --fs-xs | --fs-s | --fs-m | --fs-l | --fs-xl | --fs-2xl | --fs-3xl | --fs-4xl | --fs-5xl |
|---|---|---|---|---|---|---|---|---|
| 10 px | 12 px | 14 px | 16 px | 20 px | 28 px | 40 px | 52 px | 64 px |

### 3.4 Regeln

| Regel | Inhalt |
|---|---|
| Umbruch | Überschriften `text-wrap: balance`, Absätze `text-wrap: pretty`. |
| Lesebreite | `--breite-lesen` = 44rem. |
| Fett im Fließtext | Gewicht 500. |
| Links | Farbe `--text-accent`, Unterstreichung 1 px, Offset 0,2em, Hover Azure 700. |
| Kernphrase („strong“) | Im Titel Gewicht 500 und Akzentfarbe, z. B. „… **wirkt und skaliert**“. |
| Mindestgewicht | Unter 20 px nie unter 300. Kleintext bis 14 px mindestens 400, bei kleinen UI-Texten 600. |

### 3.5 Chip / Eyebrow

Papierstreifen mit Hintergrund `--surface-sunken`, Manrope 600, Caption-Größe, Padding 0,3 / 0,85 rem, Radius 6 px, Schatten `0 2px 6px -2px rgba(10,65,115,.25)`. Auf dunklem Band: Weiß 14 % mit Blur und weißer Text.

---

## Kapitel 4 · Abstände, Raster, Form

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

## Kapitel 5 · Bewegung, Material, Linien

### 5.1 Dauern und Kurven

| Token | Wert | Einsatz |
|---|---|---|
| `--dur-instant` | 120 ms | Druckzustand, Mikro-Feedback |
| `--dur-fast` | 200 ms | Hover, Farbwechsel |
| `--dur-base` | 320 ms | Standard-Übergang (`--uebergang` = 320 ms + ease-out) |
| `--dur-slow` | 560 ms | Balken wachsen, größere Bewegungen |
| `--dur-hero` | 900 ms | die beiden orchestrierten Lade-Momente |
| `--ease-out` | cubic-bezier(0.2, 0, 0, 1) | Standard |
| `--ease-in-out` | cubic-bezier(0.65, 0, 0.35, 1) | symmetrische Bewegung |
| `--ease-soft` | cubic-bezier(0.34, 1.26, 0.64, 1) | leichtes Überschwingen |

### 5.2 Federn (Apple: smooth, snappy, bouncy)

Federn sind `linear()`-Kurven. Sie beschreiben nur den Weg, die Dauer liefert `--dur-spring-*`. Einsatz ausschließlich für `transform` und Größe, nie für Opacity oder Farbe (Überschwingen). Fallback ohne `linear()`: `--ease-out` bzw. `--ease-soft`. Eingesetzt bei Anhebung und Neigung von Buttons und Karten (`--ease-spring-snappy`).

| Token | Dauer |
|---|---|
| `--dur-spring-smooth` (Kurve `--ease-spring-smooth`, Fallback `--ease-out`) | 500 ms |
| `--dur-spring-snappy` (Kurve `--ease-spring-snappy`, Fallback `--ease-soft`) | 450 ms |
| `--dur-spring-bouncy` (Kurve `--ease-spring-bouncy`, Fallback `--ease-soft`) | 650 ms |

> **Regeln:** Mixin `motion-safe`: jede Bewegung nur unter `prefers-reduced-motion: no-preference`. Hover nur bei `(hover: hover) and (pointer: fine)`. Weitere Bausteine: Header-Schrumpf scroll-gekoppelt ohne JavaScript, `view-transition-name: page-title`.

### 5.3 Material (Glas)

Karten und Blätter bleiben matt. Material gibt es nur für Flächen, die über Inhalt schweben. Aufruf: `@include t.material('thin' | 'regular' | 'thick')`.

| Stufe | Token (Mischanteil) | Blur | Einsatz |
|---|---|---|---|
| thin | `--material-thin` 90 % | 12 px | Header |
| regular | `--material-regular` 99 % | 20 px | Mega-Menü, Dropdown |
| thick | `--material-thick` 99 % | 28 px | Overlays (noch nicht eingesetzt) |

Die Blur-Werte stehen als `--material-blur-thin`, `--material-blur-regular` und `--material-blur-thick` bereit. Tint ist `--material-tint` (Sheet 50, wechselt mit dem Thema), dazu `saturate(170%)`. Das Mega-Menü liegt im Header, der selbst `backdrop-filter` hat. Verschachtelter Blur greift nicht, deshalb ist „regular“ fast deckend. **Rückfälle im Mixin:** kein `backdrop-filter` → deckend (`--surface-raised`); `prefers-reduced-transparency: reduce` und `prefers-contrast: more` → deckend ohne Blur; `forced-colors` → `Canvas`.

### 5.4 Linienarten

Tokens `--linienart-solid`, `--linienart-dotted`, `--linienart-dashed`, `--linienart-double`, `--linienart-groove`, `--linienart-ridge`, `--linienart-inset`, `--linienart-outset`, `--linienart-none`, `--linienart-hidden`, dieselben Namen wie im CMS-Feld (`backend/lib/linienarten.js`). Utilities: `.linienart-*`.

### 5.5 Utilities

| Klasse | Zweck |
|---|---|
| `.visually-hidden` | nur für Screenreader sichtbar |
| `.col-*` | Textfarbe je Primitiv und Statusstufe |
| `.h1 … .h6`, `.ce-h1 … .ce-h6` | Überschrifts-Optik unabhängig vom HTML-Tag |
| `.fw-100 … .fw-900` | Schriftgewicht |
| `.container`, `.prose`, `.lead` | Breite, Lesetext, Einleitung |
| `.skip-link`, `.mit-sidebar` | Barrierefreiheit, Layout mit Sidebar |

---

## Kapitel 6 · Komponenten

Alle Beispiele sind nachgebaut mit den echten Tokenwerten und zeigen, wie die Bausteine in der Webseite aussehen. Wo es sich lohnt, folgt dieselbe Komponente im Nacht-Thema.

### 6.1 Buttons

Basis: Manrope 600, `--fs-body-s`, Padding 12 / 32 px, Radius 12 px, Mindesthöhe ca. 46 px, `:active` scale .98. Button-Reihe `.content-button__reihe` (links, zentriert, rechts; nebeneinander oder untereinander), `.button--breite-block` volle Breite.

| Variante | Klasse | Werte |
|---|---|---|
| Primär | `.button` | Azure 600, weißer Text, Schatten `0 12px 24px -12px rgba(11,107,176,.7)`. Hover Azure 700, −1 px, Glanzstreifen läuft einmal durch. |
| Ghost | `.button--ghost` | Weißes Blatt, Schatten `--elev-card`, Text Navy 900. Hover `--surface-sunken` plus `--elev-card-hover`. |
| Quiet | `.button--quiet` | Transparent, Text gedämpft, Hover Akzentfarbe. Im CMS „Textlink mit Pfeil“. |
| Auf Verläufen | (InfoBox) | Weißer Button, Text strong, Schatten `0 12px 24px -12px rgba(8,50,83,.35)`. |

### 6.2 Badge, Chip, KI-Kennzeichnung

| Element | Werte |
|---|---|
| `.badge` | Pille 999 px, Hintergrund `--surface-sunken`, Text Azure 600, 600, Caption-Größe. Varianten `--big`, `--small`, `--schatten`, `--hover`. |
| `.ce-guides__badge` | Eckig, Sheet 100, Text Azure 700, 12 px, 600. |
| `.ki-kennzeichnung` | Pflicht-Kennzeichnung für KI-Bilder: kleine dunkle Pille (Navy 900), Kreis „KI“, 9-px-Text. Variante `--solo` nur Symbol. Position `--bild` oder `--text`. Container `.ki-bild`. |

### 6.3 Header

Sticky, z-index 50, Material „thin“. Höhe 74 px, beim Scrollen 58 px. Navigation ab 900 px: marketing · ki · design · develop · optimize (Outfit 400, aktiv in Akzentfarbe, 600, mit 3-px-Verlaufslinie). Mega-Menü und Dropdown: Material „regular“, Radius 4 px. Icon-Buttons 40 px rund mit Hairline-Rahmen, Theme-Umschalter links vom Primärbutton (`aria-pressed`), Burger unter 900 px, rechts Primärbutton „Projekt anfragen“.

### 6.4 Footer

Hintergrund `--surface-raised`, Text gedämpft, `--fs-body-s`. Drei Spalten (1,6fr 1fr 1fr; bis 860 px zwei, bis 560 px eine). Spaltenüberschriften Manrope 600. Links gedämpft, Hover Akzent und Unterstreichung. Fußzeile mit Hairline oben, © links, Impressum · Datenschutz · Redaktion rechts. „Nach oben“-Button `.ha-top`: fixiert, 48 px, Azure 600, Radius 4 px.

### 6.5 Karte .ce-card („lose Blätter“)

Weiß, Radius 4 px, `--elev-card`, Padding 32 px (oben 48 px). Einband oben 7 px (Sheet 400 nach Azure 600). Geknickte Ecke unten rechts 30 px. Drehung über `--tilt`. Hover: gerade, 6 px Lift, Titel in Akzentfarbe. Titel H4 500, Untertitel 600 Caption, Dachzeile Azure 600 600.

### 6.6 Notiz .ce-note

Weiß, Radius 4 px, Schatten `0 14px 24px -14px rgba(0,0,0,.4)`. Klebestreifen oben 80 × 18 px (Sheet 300, 65 %, −2°). Hover: dreht gerade, 5 px Lift. Wird auf dem dunklen Band eingesetzt.

### 6.7 Chart / Treppe .ce-chart (max. 5)

Schräger Oberkantenschnitt `clip-path: polygon(0 26px,100% 0,100% 100%,0 100%)`. Mindesthöhen 270 / 300 / 330 / 360 / 390 px. Verläufe 165°: Sheet 50→100, 100→200, 200→300, 300→400, 400→500. Text immer Navy 900.

### 6.8 Linie .ce-linie (max. 6)

Horizontale 1-px-Linie Azure 600, Punkte als Kreise 44 px (Azure 600 12 % auf Weiß), Kennzeichen max. 5 Zeichen, Text max. 14rem.

### 6.9 InfoBox / CTA

Verlauf Sheet 500 → Azure 600, Radius 6 px, `--elev-feature`, aufgerollte Ecke unten rechts 64 px, Titel Gewicht 500 eine Stufe größer, Text immer weiß, weißer Button. Inhalt einzeilig: Titel links, Button rechts.

### 6.10 Hinweisbox .content-text__box

Sheet 100, Padding links 4,4rem, zwei Icon-Quadrate (Azure 600 −12° und Outline Navy 900 8°).

### 6.11 Accordion .ce-accordion__item

Weiße Karte, Radius 4 px, `--elev-card`. Trigger Padding 1,3 / 1,6 rem, 600. Icon: 28-px-Kreis Sheet 100, das Plus (Azure 600) dreht um 45° zum Kreuz. Keine Trennlinie nach der Dachzeile.

### 6.12 History und Guides-Liste

`.ce-history`: Jahr (Azure 600, 500) links, Titel 600 und Text rechts, gestrichelte Hairline. `.ce-guides__eintrag`: große Nummer (Outfit 200, Azure 600, `clamp(2.6rem,5vw,3.8rem)`), Titel Outfit 500, Text 300, Badges, Link rechts, Trennlinie `rgb(11 46 76/.14)`, Hover Weiß-Fläche und 1 rem Einzug.

### 6.13 Weitere Komponenten

| Klasse | Aussehen |
|---|---|
| `.ce-boxen__box` | Standard: weiße Karte, 2-px-Verlaufslinie (Azure → Sheet) 45 % Breite, Hover −3 px mit Blauschatten. Sections: Radius 0, Schatten `--elev-card`, Hover `--elev-feature` + 4 px, dunkler Button. |
| `.ce-schritte` | Fläche Canvas 2, Schritt-Marke 42 px Azure 600, weiß, −6° gedreht, Trennlinie oben 2 px Sheet 300. |
| `.ce-linklist` | Pfeil-Links, Trennlinie über CSS-Variablen (Standard gepunktet, Azure 600, 1 px). Hover: runder Kreis (2,25em) hinter dem Pfeil, optional Schatten. |
| `.ce-bereiche__rahmen` | „Verwandte Bereiche“: Überschrift Outfit 500, 1,05rem plus Pfeil-Links Azure 600 600. Schwebender Rahmen, Kante `rgb(11 46 76/.08)`, Schatten `0 14px 30px -20px rgb(10 65 115/.35)`. |
| `.ce-kanal` („Kanal-Karte“) | Weiße Karte, Schatten `0 24px 48px -30px rgb(10 65 115/.4)`, 3-px-Verlaufslinie oben. Links Spalte Sheet 50 mit Nummer, Titel, Button und Deko-Quadraten (Rahmen Sheet 200 + gefülltes Quadrat, 5er-Zyklus). Rechts Abschnitte (Lead, Standard, Liste). Hover −2 px. |
| `.cta-banner`, `.author-box`, `.intro-points` | CTA-Band, Autorenbox (Portrait, Name, Rolle, Bio), Intro-Punkte. |
| `.ce-formular` | Vertrauenskarte (gedrehtes weißes Blatt −0,7° auf gedrehtem blauem Blatt +1,6°, Sheet 400) neben dem Formular. Zweispaltig ab 900 px. Honeypot, Meldungen Erfolg und Fehler. |

#### Subnav .subnav

Tafel Azure 700, Schatten `0 16px 36px -10px rgb(6 40 68/.45)`, Titel Outfit 500 weiß, aufklappbare Gruppen (Trennlinie Sheet 300 18 %), Links Sheet 200, aktiv weiß 600, Mindesthöhe 44 px. Sticky unter dem Header.

### 6.14 Fokus

Global in `base/_reset.scss`: `:focus-visible` zeichnet eine Kontur von 2 px (`--fokus-breite`) in `--border-interactive` (Azure 600) mit 3 px Abstand (`--fokus-abstand`) und 2 px Rundung (`--radius-fokus`). `:focus:not(:focus-visible)` hat keine Kontur, Mausklicks zeigen also keinen Ring. Formularfelder färben zusätzlich ihren Rahmen. Auf dunklen Flächen ist der Ring weiß, unter `prefers-contrast: more` 3 px breit, unter `forced-colors` 3 px in `Highlight`. Textauswahl: Azure 600 mit 30 % Deckkraft.

---

## Kapitel 7 · Sektions-Hintergründe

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

## Kapitel 8 · Widget-Katalog

Jedes Widget ist überall in jede Widget-Area schachtelbar (`coreWidgets` in `backend/lib/area.js`). Registry: `frontend/src/widgets/index.js`, der Schlüssel muss exakt dem Backend-Modulnamen entsprechen.

### 8.1 Gemeinsame Feldgruppen

| Gruppe | Felder |
|---|---|
| Überschriften `headingFields` | Dachzeile, Titel, Untertitel (HTML erlaubt), Untertitel-Größe (H1–H6, Standard h4), Titel-Tag (H1–H6, Absatz, Block), Titel-Optik (H1–H6). |
| Hintergrund `backgroundFields` | Siehe Kapitel 7, plus Bild, Schatten, KI-Kennzeichnung, Layerfarbe und -luminanz, Helligkeit, Textfarbe. |
| Link `lib/link.js` | `linkType` (Seite / Datei / URL), `_linkPage`, `_linkFile`, `linkUrl`, `linkAlt`, `linkTarget`. Feldnamen unveränderlich. |
| Spalten | `desktopColumns`, `tabletColumns`, `mobileColumns`: Zahl 1–6 oder Verhältnis (`4-2`, `1-2-1`). |
| Weitere | Link-Darstellung (über die Fläche / Fläche mit Button / als Button), vertikale Ausrichtung (oben / mittig / unten), Button-Stil (gefüllt / Outline / Textlink, Farbe aus der 16er-Palette, volle Breite). |

#### Projektfarbpalette (16 Farben der Redaktion)

Tinte, Blau, Blau Tief, Logo-Blau, Logo-Blau Hell, Eis, Porzellan, Messing, Messing Hell, Text, Text Hell, Linie, Weiß, Tinte Mitte, Tinte Hell, Marker Dunkel (Werte siehe Abschnitt 2.5).

### 8.2 Seitenaufbau (Layout)

| Widget (Registry-Key) | Zweck und Einstellungen | Wurzelklasse |
|---|---|---|
| **Sektion** `section` | Strukturabschnitt mit Überschrift, Hintergrund und Inhalts-Area. `contentWidth` (Full / Standard / Small 70 %), `contentMaxWidth` 10–100 %, `marginBottom` 0–8. | `ce-section ce-section--{modus}` |
| **Container** `content-container` | Schlanker Rahmen ohne Überschrift und Hintergrund. Breite, Ausrichtung, Rahmen über den Stil-Reiter. | `ce-container container` |
| **Artikel** `content-article` | Bis zu 6 Spalten, je eigene Area, Ausrichtung und Hintergrund, plus Gesamt-Hintergrund. | `ce-article ce-article--columns` |
| **Raster** `raster` | Zeilen (Prozentbreite), Masonry, Bento (Spalten-/Zeilen-Span). `rasterTyp`, Box-Hover-Schatten. | `ce-raster--{typ}` |
| **Subnav** `layout-subnav` | Bereichsnavigation aus dem Seitenbaum für die Sidebar. Einstiegsseite, Verhalten mitlaufend oder statisch. | `layout-subnav`, `subnav` |
| **Layout / Layout-Spalte** `@apostrophecms/layout`, `@apostrophecms/layout-column` | Apostrophe-Grid-Layout, Komponenten aus dem Paket `@apostrophecms/apostrophe-astro`. | – |

### 8.3 Hero und Animation

| Widget | Zweck und Einstellungen |
|---|---|
| **Hero – Papier-Fächer** `page-hero` | Hero der Hub-Seiten: Dachzeile, Titel mit Kernphrase, Lead, bis zu 2 Aktionen (gefüllt / Quiet), Themenleiste unten. Felder `eyebrow`, `title` (Pflicht), `titleStrong`, `lead`, `actions` (max. 2), `themenbereiche` (Titel, Anzahl, Link). |
| **Content – Animationen** `content-animation` | Hero-Animation als eigenes Element. Animation `balken` oder `hero-pillar`, Ausrichtung oben / links / unten / rechts, Größe 10–100 %, Ablauf einmal / Schleife / Endzustand. |

#### Page-Hero-Spezifikation .pillar-hero

Weiß (`--surface-card`), Inhalt auf `--container`, `padding-block: --space-section`. Inhalt max. 60 % der Breite (ab 900 px). Titel Display (Outfit 200), Kernphrase 500 Azure. Lead `--fs-lead`, 300, gedämpft, max. 36rem. Aktionen mit 16 px Abstand, 48 px unter dem Lead. **Balken** (5 Stück in den rechten 40 %, mobil 10 % Deckkraft): Höhe 11,25 %, Radius 4 px, `--elev-card`, Farben Sheet 100 / 400 / Azure 600 / Sheet 200 / 300, wachsen nacheinander (90 ms Versatz, 560 ms). **Themenleiste** `.pillar-hero__themen`: Grid mit Zellen auf weißem Grund, Titel Outfit 500 H3, Anzahl Caption gedämpft, Hover `--surface-sunken`, mobil 2 Spalten. Titel, Lead und Aktionen steigen versetzt ein (`hero-enter`, 120 / 220 / 300 ms).

### 8.4 Inhalt

| Widget | Zweck und Einstellungen |
|---|---|
| **Content – Text** `content-text` | Überschriften plus Inhalts-Area, mit Hinweisbox-Variante. |
| **Rich-Text** `@apostrophecms/rich-text` | Formate Absatz, **Lead**, **Akzentpunkt** (Verlaufspunkt 1 rem davor), **Badge**, H1–H6, Größen XS–5XL. Textfarbe nur aus den 16 Projektfarben. Zitat mit 2-px-Akzentlinie links. Aufzählungspunkte Azure 600. |
| **Bild** `@apostrophecms/image` | Bild mit Focal Point, srcset, Maßen, KI-Kennzeichnung. |
| **Video** `@apostrophecms/video` | Vorschau plus Lightbox, Web-Component. Seitenverhältnis `--video-ratio`. |
| **Datei** `@apostrophecms/file` | Download-Link. |
| **Button** `button` | Einzelner Button: `label`, Variante primär / sekundär, Link. |
| **Content – Button** `content-button` | Gruppe von Buttons: Ausrichtung, untereinander, je Button Stil, Farbe, Link. |
| **Badge** `badge` | Einzelne Pille, Feld `text`. |
| **History** `history` | Zeitleiste: Jahr, Titel, Text. |
| **Content – Bereiche** `content-bereiche` | Zeile „Verwandte Bereiche“ mit Pfeil-Links. Überschrift (Standard „Verwandte Bereiche“), Links. |
| **Content – Guides** `content-guides` | Liste nummerierter Guides **oder** Kanal-Karten (`darstellung` liste / karten). Je Guide Titel, Rich-Text, ≤ 5 Badges, Abschnitte (Lead / Standard / Liste), Link-Text, Link. |

### 8.5 Boxen, Listen, Aufklappen

| Widget | Zweck und Einstellungen |
|---|---|
| **Content – Boxen** `content-boxen` | Sechs Stile: Standard, PostIt, Notiz, Chart (max. 5), Sections (max. 5), Linie (max. 6), plus Schritte. Stil, Spalten, Widget-Hintergrund, Boxen mit Hintergrund, Link, Ausrichtung. |
| **Content – BoxList** `content-box-list` | Stapel von Karten **oder** schlichte Link-Liste mit Punkt, Überschrift, Text. `art`, `maxWidth` 200–1600 px, Hover-Hintergrund. |
| **Content – LinkList** `content-linklist` | Spaltige Pfeil-Link-Liste. Spalten, Kreisfarbe und -schatten, Trennlinie (Art, Farbe, Dicke). |
| **Content – Accordion** `content-accordion` | FAQ-Akkordeon, jeder Eintrag mit voller Inhalts-Area. `maxWidth` 200–1600 px (Standard 900), Eintrags-Überschriftsebene H2–H6 (Standard H3). |
| **Formular** `form` | Vertrauenskarte (Avatar, Name, Badges, Kennzahlen, Adresse, Telefon) neben beliebig vielen Feldern (Text, E-Mail, Telefon, mehrzeilig, Checkbox). Versand per signierter Nutzlast, Honeypot, Zeitfalle, Link-Heuristik, IP-Rate-Limit. Standard: Karte „Zettel hell“, Formular Weiß mit Schatten. |

---

## Kapitel 9 · Seitentypen

Alle Seiten sind „blank“: Es gibt kein automatisches H1 aus dem Seitentitel, die Überschrift kommt aus dem ersten Widget (Hero oder Sektion). Jedes Widget außer der Sektion setzt der `PageWidget` in einen `.container` (1240 px). Sektionen laufen vollbreit und regeln ihre Inhaltsbreite über `.content-inner`.

Gemeinsamer Rahmen: Skip-Link → Header (sticky) → `<main id="inhalt">` → Footer. Die Seitenwurzel trägt `.cms-page--sections` (vollbreit).

### 9.1 Startseite @apostrophecms/home-page

Template `HomePage.astro`. `<div class="home">` mit einer einzigen Area `main`. Einzige Seite mit dem vollen Hero-Auftritt. Referenz: `docs/design/startseite/dh-startseite-papier.html`.

| # | Abschnitt | Umsetzung |
|---|---|---|
| 1 | **Hero** (Papier-Fächer) | Dachzeile (Chip), H1 zweizeilig mit Kernphrase („… **wirkt und skaliert**“), Subline, zwei Buttons (Primär „Themen entdecken“, Quiet „Projekt anfragen“). Hintergrund `hero` / `streifen`. |
| 2 | **Aktuell** („Was gerade relevant ist“) | Drei lose Blätter (`.ce-card` PostIt), je Kategorie-Einband, Datum, Lesezeit, „Weiterlesen“. |
| 3 | **Themenbereiche** („Fünf Themenbereiche, ein Ziel“) | Stufen-Fächer (`ce-chart`, fünf Paneele aufsteigend 270–390 px) auf Canvas 2. |
| 4 | **Schwerpunkt** („KI praktisch, nicht theoretisch“) | Dunkles Band (`schwerpunkt`) mit drei Notizzetteln (`.ce-note`) und Beweis-Zeile mit drei Kennzahlen (Zahl Outfit 200, 2,1rem). |
| 5 | **Person** („Andre Herrmann“) | Blatt auf dem Tisch (`zettel`), links Text und Buttons, rechts Stationsliste (History: 1996 Print, 2003 Web, 2024 KI). |
| 6 | **CTA** („Ein Projekt, das Strategie und Umsetzung braucht?“) | `infobox`, ein Button „Projekt anfragen“. |

### 9.2 Hub-Seite hub-page

Template `HubPage.astro`. Themenbereich mit Unterbereichen und FAQ (z. B. `/marketing/`). `<section class="hub-page container cms-page--sections">` mit einer Area `main`, keine Sidebar. Felder: `title`, `navLabel` (Hauptnavigation zeigt kurze englische Wörter, Seitentitel bleibt deutsch), `main`, SEO.

| # | Typischer Aufbau (Area-Reihenfolge) |
|---|---|
| 1 | `page-hero` (Papier-Fächer mit Themenleiste) oder Sektion mit Hero-Hintergrund des Bereichs (`streifen` = Marketing, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`). |
| 2 | Unterbereiche als Boxen (Standard-Karten oder `chart`-Treppe), Content-Guides (Liste). |
| 3 | Hervorhebung als „Dunkles Band“ oder `infobox`. |
| 4 | FAQ (`content-accordion`). |
| 5 | Verwandte Bereiche (`content-bereiche`), CTA. |

Stilregel: Navigation und Hero tragen die Bereichsidentität. Die Akzentfarbe ist für alle Bereiche gleich.

### 9.3 Pillar-Seite pillar-page

Template `PillarPage.astro`. Unterthema (z. B. `/marketing/online-marketing/`) mit Navigation in der Sidebar. Drei Areas. Mobil (< 900 px) einspaltig, Sidebar über dem Main. Abstand Spalten 32 px, 2 rem Abstand zum Hero. Widgets in den Spalten füllen die Spaltenbreite (kein zweiter Container).

```
.pillar-page
├─ .pillar-hero-bereich      Area `hero`   volle Breite, unbegrenzt
└─ .pillar-layout.container  Grid
   ├─ aside.pillar-layout__sidebar   Area `sidebar`  (≤ 240 px, ab 900 px links)
   └─ .pillar-layout__main           Area `main`     (Rest der 1240 px)
```

| Bereich | Stil |
|---|---|
| Hero | Kompakte Sektion, Padding oben/unten 12 px, Hairline unten `rgb(11 46 76/.1)`. Dachzeile in **Source Code Pro**, 0,8rem, Azure 600, ohne Chip („// Marketing / Online-Marketing“). H1 in Größe einer H2 (Outfit 200, max. 40rem), Kernphrase 500 Azure 600. Lead (Rich-Text) max. 45 % Breite, 1rem, 300, gedämpft, Zeilenhöhe 1,65. Hintergrund `hero-pillar` oder anderer Hero-Modus. |
| Sidebar | Widget **Layout – Subnav**: blaue Tafel Azure 700, sticky `top = Header + 12 px`, aufklappbare Gruppen aus dem Seitenbaum. |
| Main | Content-Guides (Liste), Boxen, Text, Accordion, Bereiche-Zeile. |
| Felder | `title`, `navLabel`, `hero`, `sidebar`, `main`, SEO. |

### 9.4 Artikel-Seite article-page und Piece article

#### a) Indexansicht ArticleIndexPage.astro (Registry-Key article-page:index, Wurzel .article-index-page)

Struktur wie die Pillar-Seite: Hero (volle Breite) + Sidebar (≤ 240 px) + Main. Die Artikelliste kommt als Widget (Karten oder Guides), Apostrophe liefert `aposData.pieces`. H2 in der Indexansicht in H3-Größe mit Gewicht 500.

#### b) Einzelansicht ArticlePage.astro (Registry-Key article-page:show, Wurzel .article-page, Daten aus piece)

`<article class="article-page container cms-page--sections">` mit Area `piece.main`. Einspaltig, keine Sidebar. Piece-Felder: `title`, `main`, `_author` (Relationship `person`, ohne Auswahl greift die Standard-Autorin oder der Standard-Autor), SEO. `SchemaOrg.astro` erzeugt Article-Markup.

| Anpassung | Wert |
|---|---|
| Hero-Animationen | `hero-pillar`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `fan` auf 50 % skaliert, 2 rem vom rechten Rand. |
| `streifen` | Bänder auf 28 / 16 / 7 % Breite, 2 rem Abstand rechts. |
| Hero-Text | H1 in H2-Größe, Hero-Padding 30 % des Standards (ca. 14 px). |
| Lesetext | Outfit-H2 200, Fließtext Manrope 300, Zeilenhöhe 1,72, max. 44rem. |
| Typischer Aufbau | Hero-Sektion → Lead → Rich-Text (Lesebreite) → Kanal-Karten / Guides → Zitat → Bild/Video → Autorenbox → „Verwandte Bereiche“ → CTA. |

### 9.5 Rechtsseite legal-page

Template `LegalPage.astro`. Datenschutz **und** Impressum: ein Seitentyp, unterschiedlicher Inhalt. `<section class="legal-page container cms-page--sections">` mit Area `main`, einspaltige Lesespalte. Aufbau: Sektion mit Titel (H1 Outfit 200) → Rich-Text-Kapitel (H2 Outfit 200, H3 500) → Listen (Marker Azure 600), Links unterstrichen → optional Accordion. Ruhig, kein Hero-Effekt, Hintergrund `body` oder `weiss`, Lesebreite 44rem, Tabellen max. 100 %.

**Geplant (im Code vorbereitet, nicht verdrahtet):** mitlaufendes Inhaltsverzeichnis, Layout `.mit-sidebar` (Inhalt `1fr` + Sidebar 300 px ab 1000 px, sticky; darunter Sidebar **unter** dem Inhalt).

### 9.6 Weitere Seitentypen

| Typ | Template | Struktur |
|---|---|---|
| Kontakt `contact-page` | `ContactPage.astro` | Einspaltig `.contact-page`, Widget `form` und Kontaktwege, Ablauf (`schritte`), kurze FAQ. |
| Redaktion & KI `editorial-page` | `EditorialPage.astro` | Einspaltig, Kennzahlenband, sechs Grundsätze, KI-Einsatz, Kennzeichnungs-Legende. |
| Ordner `ordner-page` | `OrdnerPage.astro` | Reiner Navigationsknoten ohne Link, Notfall-Ansicht mit Liste der Unterseiten. |
| Weiterleitung `redirect-page`, Sitemap `sitemap-page`, 404 `@apostrophecms/page:notFound` | `RedirectPage.astro`, `SitemapPage.astro`, `NotFoundPage.astro` | Funktional. |

### 9.7 Seitenbau-Matrix: welche Widgets wo

| Baustein | Start | Hub | Pillar | Artikel | Recht |
|---|---|---|---|---|---|
| Sektion (Hintergrund-Modi) | ● | ● | ● | ● | ● |
| Hero (page-hero / Hero-Modi) | ● | ● | ● kompakt | ● halb | – |
| Content – Animationen | ● | ○ | ● | ○ | – |
| Layout – Subnav | – | – | ● | ● Index | ○ TOC geplant |
| Boxen (Karten, Notiz, Chart, Linie) | ● | ● | ● | ○ | – |
| Content – Guides | – | ● | ● | ● | – |
| Content – Bereiche | – | ● | ● | ● | – |
| Accordion | ○ | ● | ○ | ○ | ○ |
| History | ● | – | – | ○ | – |
| Rich-Text | ● | ● | ● | ● | ● |
| Bild / Video | ● | ○ | ○ | ● | – |
| Button / Content-Button | ● | ● | ● | ● | – |
| InfoBox / CTA | ● | ● | ● | ● | – |

● typisch · ○ möglich · – unüblich. Technisch ist jedes Widget überall wählbar. Das Formular steht nur auf der Kontakt-Seite.

---

## Kapitel 10 · Barrierefreiheit und Qualität

| Bereich | Regel |
|---|---|
| Kontrast | Fließtext ≥ 4,5:1, große Überschriften ≥ 3:1, UI und Grafik ≥ 3:1. Jede neue Kombination wird gerechnet (`scripts/kontrast-pruefung.py`). Gemessen im Nacht-Thema: Text/Grund 15,0:1, gedämpft 9,0:1, Akzent 10,1:1, weißer Text auf Primärbutton 5,6:1. |
| Schnitt | Unter 20 px nie unter 300. Kleintext bis 14 px mindestens 400, bei kleinen UI-Texten 600. |
| Touch / Klick | ≥ 44 px, gesamte Karte als Link (ein Anker, `::after`-Overlay). Links im Karteninhalt verlieren dann ihre eigene Klickbarkeit. |
| Fokus | 2 px Azure 600, Offset 3 px (auf Dunkel weiß). Nie `outline: none` ohne Ersatz. |
| Semantik | Ein H1 pro Seite. Titel-Tag und Optik sind getrennt wählbar (Gliederung bleibt, Optik ändert sich). |
| `prefers-contrast: more` | Gedämpfter Text wird Volltext, Haarlinien 60 %, Fokus 3 px, Links unterstrichen. |
| `prefers-reduced-transparency` | Alle Unschärfen aus, Flächen deckend. |
| `forced-colors: active` | Fokus `Highlight`, Buttons mit Rahmen. |
| Bewegung | Alles hinter `motion-safe`. Das Hero zeigt unter reduzierter Bewegung sofort den Endzustand. |

Die Regeln stehen in `utilities/_a11y.scss` und im Material-Mixin.

### Code-Konventionen

| Konvention | Inhalt |
|---|---|
| Werte | Aus Tokens, keine freien Hex- oder Pixelwerte in Komponenten. |
| Klassen | BEM-artig (`ce-*`). HTML-Klassennamen nie ändern, die SCSS hängt daran. |
| `!important` | Apostrophe setzt Inline-Styles für die Stil-Reiter (Padding, Margin), deshalb stehen einzelne Regeln mit `!important` (Hero-Padding, InfoBox-Textfarbe). |
| Redaktionsfarben | Redaktionsinhalt trägt feste Inline-Farben aus `backend/lib/area.js`. Die dunklen davon folgen im dunklen Thema den Tokens (`_rich-text.scss`, Mixin `inline-farbe`). Neue Palettenfarben müssen dort ergänzt werden. |
| Helle Verläufe im Dunkeln | `@include t.tinte-hell` setzt die Text-Tokens auf Papier-Werte zurück (Themenbereiche-Treppe ab Stufe 3, Zettel „Die Person dahinter“). `--stufe-3-von` hebt den Verlaufsanfang im dunklen Thema an. |

---

## Kapitel 11 · Icons, Bilder, Code

### 11.1 Icon-Inventar (71 Icons)

`<Icon name="…" size={20} />` lädt `/icons/lucide.svg#name`. Neue Icons werden im Sprite `frontend/public/icons/lucide.svg` ergänzt. Pfeile sind immer Icons, nie Textzeichen.

`accessibility`, `activity`, `alert-triangle`, `award`, `bar-chart`, `bot`, `briefcase`, `calendar`, `check-circle`, `check-square`, `code`, `compass`, `component`, `cpu`, `database`, `eye`, `file-edit`, `file-text`, `flame`, `folder`, `form-input`, `git-branch`, `git-compare`, `git-merge`, `globe`, `grid`, `keyboard`, `layers`, `layout`, `layout-dashboard`, `layout-grid`, `layout-template`, `library`, `link`, `mail`, `map`, `map-pin`, `message-circle`, `monitor`, `mouse-pointer`, `package`, `palette`, `pen-tool`, `play`, `rocket`, `scale`, `search`, `server`, `settings`, `shield`, `sparkles`, `target`, `terminal`, `tool`, `trending-up`, `type`, `user`, `users`, `workflow`, `wrench`, `zap`, `menu`, `x`, `sun`, `moon`, `arrow-right`, `chevron-down`, `lightbulb`, `info`, `copy`, `check`

### 11.2 Bilder

`ImageWidget.astro` und `@apostrophecms/apostrophe-astro/lib/attachment.js`: Kein festes Seitenverhältnis, `aspect-ratio` kommt aus den Originalmaßen (`getWidth` / `getHeight`), `srcset` aus `getAttachmentSrcset`, der Fokuspunkt aus `getFocalPoint` als `object-position`. Layout-Verschiebung wird über Breite und Höhe verhindert. Feste Verhältnisse (z. B. Hero) legen die Komponenten per CSS fest. KI-Bilder tragen die Kennzeichnung (Abschnitt 6.2).

### 11.3 Registries und Hilfsfunktionen

| Datei | Zweck |
|---|---|
| `frontend/src/templates/index.js` | Seitentyp-Name → Astro-Komponente. |
| `frontend/src/widgets/index.js` | Widget-Name → Astro-Komponente. Schlüssel muss exakt dem Backend-Modulnamen entsprechen, sonst fällt es still auf einen Standard-Renderer zurück. |
| `frontend/src/utils/link.js` | `getLinkPath(link)` löst Seite, Datei oder URL auf. `opensInNewTab(linkTarget)`. |
| `backend/lib/link.js` | Kanonisches Link-Feldset. Feldnamen unveränderlich. |
| `backend/lib/area.js` | Exportiert `basicConfig`, `fullConfig`, `fullConfigExpandedGroups`. |
| `frontend/src/widgets/players.ts` | Client-JS für Widgets (Web-Components). Nie als Inline-Script in `.astro`. Lädt derzeit `VideoWidget`, `Lightbox`, `SiteChrome`, `FormWidget` und `ContentAccordionWidget`. |

### 11.4 Quellenverzeichnis

| Pfad | Inhalt |
|---|---|
| `frontend/src/styles/tokens/` | Primitive, Semantik (beide Themen), Typografie, Abstände, Elevation, Bewegung, Material, Linienarten, Pillars |
| `frontend/src/styles/base/` | Reset, Fonts, Typografie, Formulare |
| `frontend/src/styles/layout/` | Header, Footer, Main, Container, Sidebar, Pillar- und Artikel-Seite |
| `frontend/src/styles/components/` | Alle Komponenten (u. a. `_section.scss` mit 1352 Zeilen) |
| `frontend/src/styles/utilities/` | a11y, Farben, Linienarten, Motion, Schriftgewichte, Überschriften |
| `frontend/src/widgets/`, `backend/modules/*-widget/` | Widgets in Frontend und Backend |
| `frontend/src/templates/` | Seitentyp-Templates |
| `docs/design-system-claude-design.md` | Textliche Grundlage (Stand 28.10.2026) |
| `docs/design/`, `docs/page-design/` | Referenzen und Entwürfe der Seiten |

---

## Kapitel 12 · Offene Punkte und Abweichungen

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

## Anhang A · Feldschemata aus ApostropheCMS

Ausgelesen am 28.11.2026 aus den Modulen unter `backend/modules/`. Aufgeführt sind die Felder, die das jeweilige Modul selbst hinzufügt (`fields.add`), ohne die geerbten Apostrophe-Standardfelder. Schreibweise: `feldname` (Typ). Die vollständigen Tabellen mit Bezeichnung, Auswahlwerten und Standardwerten stehen in den Widget- und Seitentyp-Notizen der Obsidian-Fassung.

### A.1 Widgets

| Widget | Modul | Anzahl | Felder |
|---|---|---|---|
| Content – Text | `content-text-widget` | 8 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `darstellung` (select), `main` (area) |
| Inhalt – Button | `button-widget` | 8 | `label` (string), `variant` (select), `linkType` (select), `_linkPage` (relationship), `_linkFile` (relationship), `linkUrl` (url), `linkAlt` (string), `linkTarget` (checkboxes) |
| Content – Button | `content-button-widget` | 9 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `ausrichtung` (select), `untereinander` (boolean), `buttons` (array) |
| Content – Animationen | `content-animation-widget` | 4 | `animation` (select), `ausrichtung` (select), `groesse` (range), `ablauf` (select) |
| Layout – Subnav | `layout-subnav-widget` | 2 | `_einstieg` (relationship), `verhalten` (select) |
| Content – Guides | `content-guides-widget` | 8 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `darstellung` (select), `guides` (array) |
| Content – Bereiche | `content-bereiche-widget` | 2 | `titel` (string), `bereiche` (array) |
| Layout – Sektion | `section-widget` | 21 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `hintergrund` (select), `_hintergrundbild` (relationship), `schatten` (boolean), `kiKennzeichnung` (select), `layerFarbe` (select), `layerEigeneFarbe` (color), `bildHelligkeit` (range), `textFarbe` (select), `layerLuminanz` (range), `schwerpunktObenHintergrund` (select), `schwerpunktUntenHintergrund` (select), `contentWidth` (select), `contentMaxWidth` (range), `marginBottom` (range), `main` (area) |
| Layout – Container | `content-container-widget` | 1 | `main` (area) |
| Layout – Artikel | `content-article-widget` | 93 | `desktopColumns` (string), `tabletColumns` (string), `mobileColumns` (string), `desktopSpaltenanzahl` (integer), `gesamtHintergrund` (select), `_gesamtHintergrundbild` (relationship), `gesamtSchatten` (boolean), `gesamtKiKennzeichnung` (select), `gesamtLayerFarbe` (select), `gesamtLayerEigeneFarbe` (color), `gesamtBildHelligkeit` (range), `gesamtTextFarbe` (select), `gesamtLayerLuminanz` (range), `gesamtSchwerpunktObenHintergrund` (select), `gesamtSchwerpunktUntenHintergrund` (select), `main` (area), `vertikaleAusrichtung` (select), `hintergrund` (select), `_hintergrundbild` (relationship), `schatten` (boolean), `kiKennzeichnung` (select), `layerFarbe` (select), `layerEigeneFarbe` (color), `bildHelligkeit` (range), `textFarbe` (select), `layerLuminanz` (range), `schwerpunktObenHintergrund` (select), `schwerpunktUntenHintergrund` (select), `spalte2Main` (area), `spalte2VertikaleAusrichtung` (select), `spalte2Hintergrund` (select), `_spalte2Hintergrundbild` (relationship), `spalte2Schatten` (boolean), `spalte2KiKennzeichnung` (select), `spalte2LayerFarbe` (select), `spalte2LayerEigeneFarbe` (color), `spalte2BildHelligkeit` (range), `spalte2TextFarbe` (select), `spalte2LayerLuminanz` (range), `spalte2SchwerpunktObenHintergrund` (select), `spalte2SchwerpunktUntenHintergrund` (select), `spalte3Main` (area), `spalte3VertikaleAusrichtung` (select), `spalte3Hintergrund` (select), `_spalte3Hintergrundbild` (relationship), `spalte3Schatten` (boolean), `spalte3KiKennzeichnung` (select), `spalte3LayerFarbe` (select), `spalte3LayerEigeneFarbe` (color), `spalte3BildHelligkeit` (range), `spalte3TextFarbe` (select), `spalte3LayerLuminanz` (range), `spalte3SchwerpunktObenHintergrund` (select), `spalte3SchwerpunktUntenHintergrund` (select), `spalte4Main` (area), `spalte4VertikaleAusrichtung` (select), `spalte4Hintergrund` (select), `_spalte4Hintergrundbild` (relationship), `spalte4Schatten` (boolean), `spalte4KiKennzeichnung` (select), `spalte4LayerFarbe` (select), `spalte4LayerEigeneFarbe` (color), `spalte4BildHelligkeit` (range), `spalte4TextFarbe` (select), `spalte4LayerLuminanz` (range), `spalte4SchwerpunktObenHintergrund` (select), `spalte4SchwerpunktUntenHintergrund` (select), `spalte5Main` (area), `spalte5VertikaleAusrichtung` (select), `spalte5Hintergrund` (select), `_spalte5Hintergrundbild` (relationship), `spalte5Schatten` (boolean), `spalte5KiKennzeichnung` (select), `spalte5LayerFarbe` (select), `spalte5LayerEigeneFarbe` (color), `spalte5BildHelligkeit` (range), `spalte5TextFarbe` (select), `spalte5LayerLuminanz` (range), `spalte5SchwerpunktObenHintergrund` (select), `spalte5SchwerpunktUntenHintergrund` (select), `spalte6Main` (area), `spalte6VertikaleAusrichtung` (select), `spalte6Hintergrund` (select), `_spalte6Hintergrundbild` (relationship), `spalte6Schatten` (boolean), `spalte6KiKennzeichnung` (select), `spalte6LayerFarbe` (select), `spalte6LayerEigeneFarbe` (color), `spalte6BildHelligkeit` (range), `spalte6TextFarbe` (select), `spalte6LayerLuminanz` (range), `spalte6SchwerpunktObenHintergrund` (select), `spalte6SchwerpunktUntenHintergrund` (select) |
| Content – Boxen | `content-boxen-widget` | 20 | `stil` (select), `desktopColumns` (string), `tabletColumns` (string), `mobileColumns` (string), `hintergrund` (select), `_hintergrundbild` (relationship), `schatten` (boolean), `kiKennzeichnung` (select), `layerFarbe` (select), `layerEigeneFarbe` (color), `bildHelligkeit` (range), `textFarbe` (select), `layerLuminanz` (range), `schwerpunktObenHintergrund` (select), `schwerpunktUntenHintergrund` (select), `boxen` (array), `boxenChart` (array), `boxenLinie` (array), `schritteTitel` (string), `boxenSchritte` (array) |
| Content – BoxList | `content-box-list-widget` | 17 | `art` (select), `maxWidth` (range), `hintergrund` (select), `_hintergrundbild` (relationship), `schatten` (boolean), `kiKennzeichnung` (select), `layerFarbe` (select), `layerEigeneFarbe` (color), `bildHelligkeit` (range), `textFarbe` (select), `layerLuminanz` (range), `schwerpunktObenHintergrund` (select), `schwerpunktUntenHintergrund` (select), `boxenInhalt` (array), `linksHintergrund` (select), `linksHintergrundHover` (select), `boxenLinks` (array) |
| Content – LinkList | `content-linklist-widget` | 15 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `desktopColumns` (string), `tabletColumns` (string), `mobileColumns` (string), `kreisFarbe` (color), `kreisSchatten` (boolean), `trennlinieArt` (select), `trennlinieFarbe` (color), `trennlinieDicke` (range), `links` (array) |
| Content – Accordion | `content-accordion-widget` | 20 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `maxWidth` (range), `ersterEintragOffen` (boolean), `hintergrund` (select), `_hintergrundbild` (relationship), `schatten` (boolean), `kiKennzeichnung` (select), `layerFarbe` (select), `layerEigeneFarbe` (color), `bildHelligkeit` (range), `textFarbe` (select), `layerLuminanz` (range), `schwerpunktObenHintergrund` (select), `schwerpunktUntenHintergrund` (select), `eintraege` (array) |
| Layout – Raster | `raster-widget` | 7 | `rasterTyp` (select), `masonrySpaltenDesktop` (range), `masonrySpaltenTablet` (range), `masonrySpaltenMobile` (range), `boxenZeilen` (array), `boxenMasonry` (array), `boxenBento` (array) |
| Content – History | `history-widget` | 1 | `eintraege` (array) |
| Formular | `form-widget` | 58 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `hintergrund` (select), `_hintergrundbild` (relationship), `schatten` (boolean), `kiKennzeichnung` (select), `layerFarbe` (select), `layerEigeneFarbe` (color), `bildHelligkeit` (range), `textFarbe` (select), `layerLuminanz` (range), `schwerpunktObenHintergrund` (select), `schwerpunktUntenHintergrund` (select), `main` (area), `zeigeKarte` (boolean), `kartenAvatarInitialen` (string), `kartenName` (string), `kartenUntertitel` (string), `kartenBadges` (array), `kartenKennzahlen` (array), `kartenText` (string), `kartenAdresseName` (string), `kartenAdresseStrasse` (string), `kartenAdressePlzOrt` (string), `kartenTelefonLabel` (string), `kartenTelefonUrl` (string), `karteHintergrund` (select), `_karteHintergrundbild` (relationship), `karteSchatten` (boolean), `karteKiKennzeichnung` (select), `karteLayerFarbe` (select), `karteLayerEigeneFarbe` (color), `karteBildHelligkeit` (range), `karteTextFarbe` (select), `karteLayerLuminanz` (range), `karteSchwerpunktObenHintergrund` (select), `karteSchwerpunktUntenHintergrund` (select), `formularHintergrund` (select), `_formularHintergrundbild` (relationship), `formularSchatten` (boolean), `formularKiKennzeichnung` (select), `formularLayerFarbe` (select), `formularLayerEigeneFarbe` (color), `formularBildHelligkeit` (range), `formularTextFarbe` (select), `formularLayerLuminanz` (range), `formularSchwerpunktObenHintergrund` (select), `formularSchwerpunktUntenHintergrund` (select), `felder` (array), `empfaenger` (string), `betreff` (string), `buttonText` (string), `erfolgsText` (string), `fehlerText` (string) |
| Content – Badge | `badge-widget` | 8 | `dachzeile` (string), `titel` (string), `untertitel` (string), `untertitelOptik` (select), `titelTag` (select), `titelOptik` (select), `untereinander` (boolean), `badges` (array) |
| Hero – Papier-Fächer | `page-hero-widget` | 6 | `eyebrow` (string), `title` (string), `titleStrong` (string), `lead` (string), `actions` (array), `themenbereiche` (array) |

### A.2 Seitentypen und Inhaltstypen

| Typ | Modul | Anzahl | Felder |
|---|---|---|---|
| Hub-Seite | `hub-page` | 12 | `copyContent` (copyContentButton), `main` (area), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Pillar-Seite | `pillar-page` | 13 | `hero` (area), `sidebar` (area), `main` (area), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Artikel-Seite | `article-page` | 13 | `hero` (area), `sidebar` (area), `main` (area), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Rechtsseite | `legal-page` | 11 | `main` (area), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Kontakt-Seite | `contact-page` | 11 | `main` (area), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Redaktion & KI | `editorial-page` | 11 | `main` (area), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Ordner | `ordner-page` | 0 | keine eigenen Felder |
| Weiterleitungsseite | `redirect-page` | 6 | `linkType` (select), `_linkPage` (relationship), `_linkFile` (relationship), `linkUrl` (url), `linkAlt` (string), `linkTarget` (checkboxes) |
| Sitemap & Suche | `sitemap-page` | 11 | `main` (area), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Artikel (Piece) | `article` | 12 | `main` (area), `_author` (relationship), `metaTitle` (string), `metaDescription` (string), `canonicalUrl` (url), `_ogImage` (relationship), `ogImageAlt` (string), `schemaAbout` (string), `schemaMentions` (string), `noindex` (boolean), `datePublished` (date), `dateModified` (date) |
| Person (Piece) | `person` | 7 | `role` (string), `_portrait` (relationship), `bio` (string), `email` (string), `profileUrl` (url), `socialLinks` (array), `isDefaultAuthor` (boolean) |
