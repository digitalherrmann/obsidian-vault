---
system: papier
typ: kapitel
nummer: 3
thema: Typografie
tags:
- design-system
- papier
---

# Kapitel 3 · Typografie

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
Zurück: [[02 Farbe]] · [[Design-System]] · Weiter: [[04 Abstände, Raster, Form]]
