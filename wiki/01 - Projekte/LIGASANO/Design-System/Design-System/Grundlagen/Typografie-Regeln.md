---
ds: ligasano
typ: "grundlage"
---
### Schriften

| Rolle | Token | Familie |
|---|---|---|
| Text | `--font-base` | Frutiger |
| Überschriften | `--font-title` | Frutiger |
| Marken-Handschrift | `--font-liga` | Ligamed Hand (Regular) |
| Handschrift | `--font-hand` | Segoe Print (400, 700) |
| US-Akzent | `--font-us` | Cormorant Garamond (300–700, kursiv) |

Dateien liegen in `theme/font/` (WOFF/WOFF2, `font-display: swap`). Frutiger ist lizenzpflichtig.

### Frutiger-Gewichte

| font-weight | Schnitt |
|---|---|
| 300 | Light (+ Italic) |
| 400 | Roman (+ Italic) |
| 600 | Bold (+ Italic) |
| 700 | Black (+ Italic) |
| 800 | Ultra Black |

### Größenskala

| Token | Wert | bei 16px |
|---|---|---|
| `--fontsize-xxs` | .625em | 10px |
| `--fontsize-xs` | .75em | 12px |
| `--fontsize-s` | .875em | 14px |
| `--fontsize-m` | 1em | 16px |
| `--fontsize-l` | 1.125em | 18px |
| `--fontsize-xl` | 1.25em | 20px |
| `--fontsize-xxl` | 1.5em | 24px |
| `--fontsize-3xl` | 1.75em | 28px |
| `--fontsize-4xl` | 2em | 32px |
| `--fontsize-5xl` | 2.25em | 36px |
| `--fontsize-6xl` | 2.5em | 40px |
| `--fontsize-7xl` | 2.8em | 44,8px |

### Überschriften

Frutiger, Gewicht 500 (rendert als Roman), Zeilenhöhe 1.2, Abstand unten .75em (H1 zusätzlich 1em oben). Variablen `--h1-size`, `--h1-color`, `--h1-margin` bis H6.

| Stufe | mobil | ab 600px | ab 1200px | Farbe |
|---|---|---|---|---|
| H1 | 1.58rem | 2.03rem | 2.70rem | `--brand` |
| H2 | 1.42rem | 1.70rem | 2.40rem | `--text` |
| H3 | 1.12rem | 1.40rem | 1.70rem | `--text` |
| H4 | 1.00rem | 1.15rem | 1.40rem | `--text` |
| H5 | 0.98rem | 1.10rem | 1.25rem | `--text` |
| H6 | 0.90rem | 0.98rem | 1.08rem | `--text` |

### Textklassen

| Klasse | Wirkung |
|---|---|
| `.liga-hand` | Ligamed Hand, `--text-brand` |
| `.handwrite` | Segoe Print |
| `.handwrite-title` | Segoe Print 700, `--text-brand` |
| `.small-title` | Untertitel .5em, `--text-muted` |
| `.mark` | hochgestelltes ®/™, .6em |
| `.quelle` | Light, kursiv |
| `.auszug` | Light, linke Linie `--border-brand` |
| `.dach` | Dachzeile in Versalien |
| `.font-us` | Cormorant Garamond kursiv |

### Links

Fließtext: `--text-link`, Hover `--text-link-hover` mit Unterstreichung. Sonst ohne Unterstreichung. Glossarbegriffe: `--brand-emphasis`, Cursor `help`.
