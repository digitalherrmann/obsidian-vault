# LIGASANO Design System

Design-System der LIGASANO-Websites (Ligamed), erzeugt aus dem Code in `theme/` (Contao-Themes HUM, VET, US, IFU, PlantaFit). Stand 28.11.2026, HUM-Build 120.

## Inhalt

1. [Marke und Haltung](#1-marke-und-haltung)
2. [Gestaltungsprinzipien](#2-gestaltungsprinzipien)
3. [Farben – Paletten](#3-farben--paletten)
4. [Farben – Rollen](#4-farben--rollen)
5. [Kontrast (WCAG)](#5-kontrast-wcag)
6. [Typografie](#6-typografie)
7. [Abstände](#7-abstände)
8. [Radius](#8-radius)
9. [Schatten](#9-schatten)
10. [Breakpoints und Layout](#10-breakpoints-und-layout)
11. [Bewegung](#11-bewegung)
12. [Komponenten – Bedienelemente](#12-komponenten--bedienelemente)
13. [Komponenten – Formulare](#13-komponenten--formulare)
14. [Komponenten – Karten](#14-komponenten--karten)
15. [Komponenten – Inhalt](#15-komponenten--inhalt)
16. [Komponenten – Hero](#16-komponenten--hero)
17. [Komponenten – Layout](#17-komponenten--layout)
18. [Komponenten – Navigation](#18-komponenten--navigation)
19. [Komponenten – Events und News](#19-komponenten--events-und-news)
20. [Komponenten – Anwenderberichte](#20-komponenten--anwenderberichte)
21. [Komponenten – Produkt](#21-komponenten--produkt)
22. [Komponenten – Aktionen](#22-komponenten--aktionen)
23. [Ikonografie und Bildsprache](#23-ikonografie-und-bildsprache)
24. [Barrierefreiheit](#24-barrierefreiheit)
25. [Theme-Varianten](#25-theme-varianten)
26. [Offene Punkte](#26-offene-punkte)
27. [Anhang – Token-Datei (CSS)](#27-anhang--token-datei-css)
28. [Anhang – Quellen](#28-anhang--quellen)

---

## 1. Marke und Haltung

- **Produkt:** LIGASANO – Verbandstoffe und Polster für Wundversorgung, Druckentlastung, Exsudatmanagement und Intertrigo-Prophylaxe.
- **Zielgruppen:** Klinik/Arzt, Pflege/Versorgung, Homecare/Angehörige, Podologie/Diabetologie, Einkauf/Beschaffung, Veterinär.
- **Wirkung:** klinisch-sauber, ruhig, vertrauenswürdig. Viel Weiß und helles Grau, Teal als Markenfarbe, Orange nur als Aktions-Akzent.
- **Persönlichkeit:** einzelne Schlüsselwörter in Handschrift (Ligamed Hand, Segoe Print) als Kontrast zur Frutiger.
- **Sprache:** Deutsch in Sie-Form (US: Englisch), kurze sachliche Interface-Texte („Weiterlesen“, „Zum Produkt“).
- **Marken im Text:** `ligamed.js` zeichnet LIGASANO, Ligamed, Wundputzer und Plantafit automatisch mit ® aus und entfernt Dubletten.

---

## 2. Gestaltungsprinzipien

1. **Semantik vor Rohwert.** Komponenten nutzen Rollen-Tokens (`--brand`, `--text`, `--surface`) oder benannte Primitive (`--col-p-600`).
2. **Eine Quelle für Farbflächen:** grau, grün, brand, weiß. Farbe und Schatten sind frei kombinierbar.
3. **Schatten statt Rahmen.** Karten und Medien schweben; Hover verstärkt den Schatten und hebt um 2–3px.
4. **em-basierter Rhythmus.** Abstände skalieren mit der Schriftgröße.
5. **Kurze, ruhige Bewegung** (.2–.35s), mit Rücksicht auf `prefers-reduced-motion`.
6. **Links ohne Unterstreichung**, außer Fließtext-Links beim Hover und Links auf der Brand-Fläche.

---

## 3. Farben – Paletten

Drei Primitiv-Paletten mit je 11 Stufen, dazu `--white` und `--black`. CSS-Variable: `--col-<familie>-<stufe>`.

### Grau

| Token | Hex | RGB |
|---|---|---|
| `--col-g-050` | `#f6f6f7` | 246, 246, 247 |
| `--col-g-100` | `#f8f8f8` | 248, 248, 248 |
| `--col-g-200` | `#e0e1e2` | 224, 225, 226 |
| `--col-g-300` | `#c7c9cc` | 199, 201, 204 |
| `--col-g-400` | `#afb2b6` | 175, 178, 182 |
| `--col-g-500` | `#969ba0` | 150, 155, 160 |
| `--col-g-600` | `#7e8389` | 126, 131, 137 |
| `--col-g-700` | `#666c73` | 102, 108, 115 |
| `--col-g-800` | `#4d545d` | 77, 84, 93 |
| `--col-g-900` | `#353d47` | 53, 61, 71 |
| `--col-g-950` | `#2c2d2e` | 44, 45, 46 |

### Primär (Teal)

| Token | Hex | RGB |
|---|---|---|
| `--col-p-050` | `#eefcfc` | 238, 252, 252 |
| `--col-p-100` | `#9eecec` | 158, 236, 236 |
| `--col-p-200` | `#76dedd` | 118, 222, 221 |
| `--col-p-300` | `#53cfcc` | 83, 207, 204 |
| `--col-p-400` | `#38c1be` | 56, 193, 190 |
| `--col-p-500` | `#00bcb3` | 0, 188, 179 |
| `--col-p-600` | `#14988a` | 20, 152, 138 |
| `--col-p-700` | `#118073` | 17, 128, 115 |
| `--col-p-800` | `#0e665b` | 14, 102, 91 |
| `--col-p-900` | `#0c4d44` | 12, 77, 68 |
| `--col-p-950` | `#0a342f` | 10, 52, 47 |

### Orange

| Token | Hex | RGB |
|---|---|---|
| `--col-o-050` | `#f3e3d8` | 243, 227, 216 |
| `--col-o-100` | `#f3d8c5` | 243, 216, 197 |
| `--col-o-200` | `#f3c3a0` | 243, 195, 160 |
| `--col-o-300` | `#f3ac7a` | 243, 172, 122 |
| `--col-o-400` | `#f39755` | 243, 151, 85 |
| `--col-o-500` | `#f38538` | 243, 133, 56 |
| `--col-o-600` | `#ef7d1a` | 239, 125, 26 |
| `--col-o-700` | `#c26a23` | 194, 106, 35 |
| `--col-o-800` | `#995522` | 153, 85, 34 |
| `--col-o-900` | `#70421f` | 112, 66, 31 |
| `--col-o-950` | `#472e1b` | 71, 46, 27 |

---

## 4. Farben – Rollen

Rollen-Tokens sind die bevorzugte Ebene für Komponenten.

### Brand

| Token | Verweist auf | Hex | Verwendung |
|---|---|---|---|
| `--brand` | p-600 | `#14988a` | Primärflächen, Buttons, H1, Datums-Chip |
| `--brand-hover` | p-700 | `#118073` | Hover-Zustand |
| `--brand-active` | p-800 | `#0e665b` | Aktiv-Zustand |
| `--brand-emphasis` | p-900 | `#0c4d44` | starke Betonung, Glossarbegriffe |
| `--brand-subtle` | p-100 | `#9eecec` | helle Tönung, Mobilnavi-Hover |
| `--brand-subtle-hover` | p-200 | `#76dedd` | Hover auf heller Tönung |
| `--on-brand` | p-050 | `#eefcfc` | Text und Icon auf Brand-Fläche |

### Akzent

| Token | Verweist auf | Hex | Verwendung |
|---|---|---|---|
| `--accent` | o-600 | `#ef7d1a` | CTA, Formular-Absenden |
| `--accent-hover` | o-700 | `#c26a23` | Hover |
| `--accent-active` | o-800 | `#995522` | Aktiv |
| `--accent-subtle` | o-100 | `#f3d8c5` | helle Akzentfläche |
| `--on-accent` | o-950 | `#472e1b` | dunkler Text auf hellem Orange |

### Text

| Token | Verweist auf | Hex | Verwendung |
|---|---|---|---|
| `--text` | g-900 | `#353d47` | Standardtext, H2–H6 |
| `--text-muted` | g-700 | `#666c73` | sekundär, Meta |
| `--text-subtle` | g-500 | `#969ba0` | Platzhalter, deaktiviert |
| `--text-inverse` | g-050 | `#f6f6f7` | Text auf dunklem Grund |
| `--text-brand` | p-700 | `#118073` | Text in Markenfarbe, Handschrift |
| `--text-link` | p-600 | `#14988a` | Fließtext-Link |
| `--text-link-hover` | p-700 | `#118073` | Link-Hover |

### Fläche

| Token | Verweist auf | Hex | Verwendung |
|---|---|---|---|
| `--bg` | g-050 | `#f6f6f7` | Seitenhintergrund, Mega-Menü |
| `--bg-subtle` | g-100 | `#f8f8f8` | ruhige Fläche, Filter |
| `--bg-muted` | g-200 | `#e0e1e2` | Hover grauer Elemente |
| `--bg-inverse` | g-900 | `#353d47` | dunkle Fläche |
| `--surface` | g-050 | `#f6f6f7` | Karten und Boxen |
| `--surface-brand` | p-050 | `#eefcfc` | Brand-getönte Fläche |
| `--surface-accent` | o-050 | `#f3e3d8` | Akzent-getönte Fläche |

### Rand

| Token | Verweist auf | Hex | Verwendung |
|---|---|---|---|
| `--border` | g-200 | `#e0e1e2` | Linien |
| `--border-strong` | g-300 | `#c7c9cc` | kräftige Linien |
| `--border-subtle` | g-100 | `#f8f8f8` | feine Trennlinien |
| `--border-brand` | p-600 | `#14988a` | Akzentlinien (Zitat, Info-Box) |
| `--border-focus` | p-500 | `#00bcb3` | Fokus-Ring |

---

## 5. Kontrast (WCAG)

Aus den aktuellen Hex-Werten berechnet. AA verlangt 4,5:1 für normalen und 3:1 für großen Text.

| Kombination | Verhältnis | Bewertung |
|---|---|---|
| `--text` auf Weiß | 11,00:1 | AAA |
| `--text` auf --bg | 10,18:1 | AAA |
| `--text-muted` auf Weiß | 5,31:1 | AA |
| `--text-brand` auf Weiß | 4,82:1 | AA |
| `--brand` auf Weiß | 3,57:1 | nur groß/fett |
| `--text-subtle` auf Weiß | 2,80:1 | fällt durch |
| Weiß auf `--brand` | 3,57:1 | nur groß/fett |
| Weiß auf `--brand-hover` | 4,82:1 | AA |
| Weiß auf `--accent` | 2,76:1 | fällt durch |

---

## 6. Typografie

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

---

## 7. Abstände

Jeder Wert existiert als `--padding-*` und `--margin-*` (auch je Richtung: `--margin-top-2`) sowie als Klasse (`.padding-1`).

| Suffix | Wert | bei 16px |
|---|---|---|
| 0 | 0 | 0px |
| 025 | 0.25em | 4px |
| 05 | 0.5em | 8px |
| 075 | 0.75em | 12px |
| 1 | 1em | 16px |
| 15 | 1.5em | 24px |
| 2 | 2em | 32px |
| 3 | 3em | 48px |
| 4 | 4em | 64px |
| 5 | 5em | 80px |
| 6 | 6em | 96px |

Typisch: Karten innen 1.5rem, Raster-Gap 2.5rem (Boxen) und 1.75rem (Link-Boxen), Formular-Gap .75rem, Section 3em/2em, Inhaltselement 1em.

---

## 8. Radius

| Token | Wert | Verwendung |
|---|---|---|
| `--radius-2` | 2px | Menü-Leisten, kleine Balken |
| `--radius-4` | 4px | Karten, Bilder, Badges, Modal |
| `--radius-6` | 6px | Link-Boxen, Glossar-Chips, Portfolio |
| `--radius-8` | 8px | Datums-Chip, Rätselfeld |
| `--radius-12` | 12px | definiert, ungenutzt/selten |
| `--radius-18` | 18px | Weihnachtsrätsel-Karte |
| `--radius-24` | 24px | definiert, ungenutzt/selten |
| `--radius-32` | 32px | definiert, ungenutzt/selten |

Buttons: 9.6px (`--btn-radius`).

---

## 9. Schatten

Zweilagig: enge Kontaktkante plus gestreuter Kern. Jede Stufe hat einen `-hover`-Partner mit stärkerer Deckkraft.

| Token | Wert | Einsatz |
|---|---|---|
| `--shadow-none` | `none` | Ausgangswert für Übergänge |
| `--shadow-s` | `0 8px 26px rgba(0, 0, 0, .08)` | flach: Mega-Menü, News-Bilder, Event-Tageskarten |
| `--shadow-s-hover` | `0 8px 26px rgba(0, 0, 0, .14)` | Hover |
| `--shadow-sm` | `0 1px 2px rgba(0, 0, 0, .10), 0 6px 14px -2px rgba(0, 0, 0, .20)` | angehoben: Badges, Info-Texte, Artikelnummer |
| `--shadow-sm-hover` | `0 1px 2px rgba(0, 0, 0, .15), 0 6px 14px -2px rgba(0, 0, 0, .30)` | Hover |
| `--shadow-m` | `0 2px 4px rgba(0, 0, 0, .10), 0 14px 30px -8px rgba(0, 0, 0, .30)` | schwebend: Standard für Karten, Medien, Accordion (`.ce-shadow`) |
| `--shadow-m-hover` | `0 2px 4px rgba(0, 0, 0, .16), 0 14px 30px -8px rgba(0, 0, 0, .42)` | Hover |
| `--shadow-l` | `0 2px 5px rgba(0, 0, 0, .12), 0 16px 34px -10px rgba(0, 0, 0, .34)` | abgehoben: Textstreifen über Bildern |
| `--shadow-l-hover` | `0 2px 5px rgba(0, 0, 0, .18), 0 16px 34px -10px rgba(0, 0, 0, .46)` | Hover |

---

## 10. Breakpoints und Layout

| Name | Wert | Rolle |
|---|---|---|
| phone | 360px | kleine Smartphones |
| phone-landscape | 480px | Smartphone quer |
| tablet | 600px | 2 Spalten, Suche im Header |
| tablet-large | 900px | 3 Spalten, Sidebar |
| desktop | 1200px | 4 Spalten, Container-Maximum, Desktop-Navigation |
| desktop-large | 1440px |  |
| desktop-wide | 1920px |  |

- Mobile-first mit `bp-up`; `bp-down` = `max-width: X − 0.02px`; außerdem `bp-between`, `bp-min`, `bp-max`.
- Container und Formular max. 1200px, Seitenrand mobil 5.55556 %.
- Boxen als CSS-Grid mit 1–6 Spalten; Spaltenraster mit Gutter 1/13; Footer bis 10 Spalten.

---

## 11. Bewegung

| Zweck | Dauer | Easing |
|---|---|---|
| Buttons, Farbwechsel | .2s | ease / ease-in-out |
| Karten-Anheben (Link-Boxen, News) | .25s | cubic-bezier(.33, 1, .68, 1) |
| Floating-Link | .25s | ease |
| News-Overlay | .3s | ease |
| Bild-Zoom Hero-Karte | .35s | ease |
| Aufklapp-Inhalt | .35s | cubic-bezier(.4, 0, .2, 1) |
| Bild-Zoom (US) | .2s | cubic-bezier(.2, 0, 0, 1) |

Anheben: `translate(3px, −3px)` (Boxen, News), `translateY(−2px)` (CTA-Chips, Tageskarten), `translateY(−3px)` (Event-Archiv). Bei `prefers-reduced-motion: reduce` entfallen Bewegung und Zoom in den meisten Komponenten.

---

## 12. Komponenten – Bedienelemente

### Button

*Theme: HUM · Klassen: `.btn .btn--full|outline|open .btn--green|orange|grey|white`*

Drei Typen mal vier Farben. Kurzform: `.btn-full-green`, `.btn-outline-orange` usw. Jedes Button-Element ohne Klasse wird **full green**.

| Farbe | Fläche (full) | Hover | Text |
|---|---|---|---|
| green | `#14988a` | `#0f7469` | `#ffffff` |
| orange | `#ef7d1a` | `#d2690f` | `#ffffff` |
| grey | `#e5e8ea` | `#ced4d8` | `#3a3f42` |
| white | `#ffffff` | `#ebebeb` | `#666c73` |

- **Basis:** `inline-flex`, Mindesthöhe 2.4em, Padding .6em 1.2em, Radius 9.6px, 14px / 600, Zeilenhöhe 1.25, Rand 1.6px, `nowrap`, Außenabstand .4em rechts/unten, Übergang .2s.
- **outline:** weißer Grund (white: transparent, für dunkle Flächen), Rand in der Farbe, beim Hover gefüllt. Outline-green hat dunklen Text (`#3a3f42`) mit grünem Rand.
- **open:** ohne Fläche und Rand, Gewicht 400, Pfeil nach dem Text, der beim Hover .2em nach rechts rückt.
- **Zustände:** `:focus-visible` wie Hover; `:disabled` / `.is-disabled` mit Deckkraft .5.
- **Modifikatoren:** `.btn-block` (volle Breite), `.btn-center`, `.btn-modal` (full orange).
- Alle Maße sind als `--btn-*` Custom Properties verfügbar.

Quelle: `styles_lm_hum/components/ui-elements/_buttons.scss`

### Badges (Kicks)

*Theme: HUM · Klassen: `.kick-persona .kick-product .kick-trust .kick-action`*

Versal-Etiketten, 10px, Laufweite 1px, Padding .25em .5em, Radius 4px.

| Klasse | Aussehen | Bedeutung |
|---|---|---|
| `.kick-persona` | gefüllt `--col-p-700`, weiß | Zielgruppe |
| `.kick-product` | Rand und Text `--col-p-700` | Produktbezug |
| `.kick-trust` | `--col-g-100`, Rand `--col-g-300` | Vertrauen, Zertifikat |
| `.kick-action` | `--col-o-050`, Rand `--col-g-300` | Aktion |

Quelle: `styles_lm_hum/components/ui-elements/_badges.scss`

### Zum-Seitenanfang

*Theme: HUM · Klassen: `.footer-top-link.-floating`*

Schwebt unten mittig (1.5rem Abstand, `--shadow-sm`), blendet in .25s ein. Reduced Motion wird beachtet.

Quelle: `styles_lm_hum/components/ui-elements/_footer-top-link.scss`

### Modal

*Theme: HUM · Klassen: `.simple-modal`*

Overlay Schwarz 60 %, Inhalt weiß, Radius 4px, Padding 2em, max. 90vw / 90vh, z-index 1000/1001, Schließen oben rechts.

Quelle: `styles_lm_hum/components/ui-elements/_modal.scss`

### CTA-Abschluss

*Theme: HUM · Klassen: `.cta-abschluss`*

Zeile mit Brand-Linie oben, Links als Chips (`g-100`, Rand `g-300`); Hover helles Teal, `--shadow-m`, hebt 2px.

Quelle: `styles_lm_hum/components/ui-elements/_cta.scss`

### Cookie-Consent

*Theme: HUM, US · Klassen: `.ccm-modal`*

CCM19: alle Buttons als outline orange im Button-System, schwebendes Icon ausgeblendet. US hat eine eigene Variante.

Quelle: `styles_lm_hum/components/ui-elements/_cookie-consent.scss`

---

## 13. Komponenten – Formulare

### Formular

*Theme: HUM · Klassen: `.formbody .widget .f-25 … .f-100 .f-rest .w-shadow .f-title`*

- **Raster:** Flex mit Gap .75rem, Breiten `.f-25 / 33 / 50 / 66 / 75 / 100 / rest`, unter 640px alles 100 %.
- **Abstand unten:** `.mb-10 / 25 / 50 / 75 / 100`.
- **Feld mit `.w-shadow`:** weiß, Radius .25rem, Schatten `0 2px 8px rgba(0,0,0,.15), 0 1px 3px rgba(0,0,0,.12)`, Padding .75rem 1rem, ohne Rand.
- **Select:** Grund helles Teal (`lighten(p-050, 5%)`).
- **Gruppentitel `.f-title`:** 1rem / 600, Linie unten `rgba(0,0,0,.08)`.
- **Checkbox/Radio:** weißes Fieldset mit Schatten, 1rem-Kästchen, Optionen inline; Spalten `.col-25 … .col-100`; `.no-frame` ohne Rahmen.
- **Absenden:** im `.formbody` standardmäßig **full orange** (IFU-Formular: grün).

Quelle: `styles_lm_hum/components/ui-elements/_forms.scss`

### Zustimmungs-Box

*Theme: HUM · Klassen: `.f-100-green`*

Checkbox in voller Breite auf hellem Teal (`--col-p-050`), ohne Rand, Radius und Schatten, Padding 1rem. Kästchen 1.5rem oben bündig, Gap .75rem, Text darf umbrechen. Trotz Ablage im Weihnachts-Partial in jedem Contao-Formular nutzbar.

Quelle: `styles_lm_hum/components/content-elements/_weihnacht.scss`

### Newsletter-Formular

*Theme: HUM · Klassen: `.cr-web-wrapper .newsletter-abmeldung`*

CleverReach-Markup mit transparenten Flächen und weißen Feldern. Abmeldung: Feld (max. 20em) und Button in einer Zeile, rechtsbündig.

Quelle: `styles_lm_hum/components/ui-elements/_forms.scss`

---

## 14. Komponenten – Karten

### Teaser-Boxen

*Theme: HUM · Klassen: `.teaser-boxes .cols-1…6 .cols-m-N .cols-s-N .boxes-gray`*

CSS-Grid mit `--tb-cols`, `--tb-gap` 2.5rem, `--tb-min` 14rem. Item: Flex-Spalte, Padding 1.5rem. Bild oben zentriert, `h3` zentriert. Buttons am Kartenende (`margin-top: auto`). Varianten: `.ce-bg-grau|gruen|brand|weiss`, `.ce-shadow`; auf Brand-Fläche weißer Button mit Brand-Text.

Quelle: `styles_lm_hum/components/content-elements/_boxen.scss`

### Link-Boxen

*Theme: HUM · Klassen: `.boxen-link .icon-link`*

Ganze Karte klickbar. Fläche `#f4f5f7`, Padding 1.75rem, Radius 6px, Gap .75rem, Bildhöhe 180px (Icon-Variante: Bild max. 86px).

**Hover/Fokus:** `translate(3px, -3px)`, Schatten `0 14px 28px -10px rgba(0,0,0,.28), 0 6px 10px -6px rgba(0,0,0,.14)`, .25s `cubic-bezier(.33,1,.68,1)`. Fokus-Ring 2px `currentColor`, Offset 3px. Bei reduzierter Bewegung kein Anheben. Unter 767px max. 2, unter 479px 1 Spalte.

Quelle: `styles_lm_hum/components/content-elements/_boxen.scss`

### Headliner-Boxen

*Theme: HUM · Klassen: `.headliners`*

Karte mit 2px Brand-Rand, Radius .25rem: Titelleiste `--col-p-600` (weiß, 1.25rem, 700), Unterzeile auf `--col-p-050`, Häkchenliste mit runden Brand-Markern, Bild unten. Jede zweite Karte in Grau (`g-400`).

Quelle: `styles_lm_hum/components/content-elements/_boxen.scss`

### Icon-Bild-Boxen

*Theme: HUM · Klassen: `.img-icon-box`*

Zentriertes Bild bis 200px mit `drop-shadow(0 3px 3px rgba(0,0,0,.35))`, Überschrift `--col-p-700` / 600.

Quelle: `styles_lm_hum/components/content-elements/_boxen.scss`

---

## 15. Komponenten – Inhalt

### Info-Box und Info-Text

*Theme: HUM · Klassen: `.info-box .text-info-grau .text-info-gruen`*

**Info-Box:** sehr helles Teal, linke Linie 3px `--col-p-600`, `--shadow-m`, oben 1em, unten 5em Abstand.

**Info-Text:** Fläche grau oder grün, Padding 1em 2em 1em 1em, `--shadow-sm`.

Quelle: `styles_lm_hum/components/content-elements/_text-ce.scss`

### Dachzeile

*Theme: HUM · Klassen: `.dach`*

Überzeile über Headlines: `--col-p-600`, 800, Versalien, Laufweite .06em, .82rem.

Quelle: `styles_lm_hum/components/content-elements/_text-ce.scss`

### Farbige Inhaltselemente

*Theme: HUM · Klassen: `.ce-text-grau|gruen|brand .grau|gruen|brand-section .grau|gruen|brand-ce`*

Eine Quelle für Farbflächen:

| Variante | Fläche | Vordergrund | Linie oben |
|---|---|---|---|
| grau | `--col-g-050` | erbt | keine |
| gruen | `--col-p-050` | erbt | 1px, Fläche 95 % + Schwarz |
| brand | `--col-p-600` | weiß, Links unterstrichen | wie gruen |
| weiss | `--white` | erbt | – |

**section:** 3em oben, 2em unten, Fläche randlos bis zum Viewport. **ce:** Padding 1em.

Quelle: `styles_lm_hum/components/content-elements/_text-ce.scss, styles_lm_hum/base/layout/_frames.scss`

### Accordion

*Theme: HUM · Klassen: `.acc-content .acc-faq .acc-newsletter`*

- **`.acc-content`:** Header 1.2em / 500 auf `g-050`, Hover etwas dunkler, Panel transparent mit 0 1em.
- **`.acc-faq` / `.acc-newsletter`:** weiße Karte mit `--shadow-m`, Padding 2em 1em 0, Abstand 2em; Header mit Linie `g-300`, Panel `g-100` mit feinem Rand.
- Das Newsletter-Archiv (CleverReach-iFrame) liegt in `.acc-newsletter`.

Quelle: `styles_lm_hum/components/content-elements/_accordion.scss`

### Aufklapp-Inhalt

*Theme: HUM · Klassen: `.blend-frame .blend-btn .blend-content`*

Runder Plus-Button (3.5rem, `#2ab7b5`), dreht sich beim Öffnen um 45°. Inhalt blendet über `grid-template-rows` in .35s ein; geschlossen nicht fokussierbar. Reduced Motion wird beachtet.

Quelle: `styles_lm_hum/components/content-elements/_blend-content.scss`

### Glossar

*Theme: HUM · Klassen: `.hum-glossar .glossary-term #gs-hovercard`*

A–Z-Chips (min. 2.5rem, 2px Rand, Radius 6px, 600); aktiv Orange `o-600`, inaktiv `g-200`. Begriffe im Text mit Hovercard.

Quelle: `styles_lm_hum/components/content-elements/_glossar.scss`

---

## 16. Komponenten – Hero

### Hero-Karte

*Theme: HUM · Klassen: `.centered-hero-big .herocard`*

Bild oder Video (Radius 4px, Schatten wie `--shadow-m`), darüber weißer Textstreifen mit Schatten wie `--shadow-l`, seitlich 12px überstehend, Überlappung max. 30 %. Hover: Bild `scale(1.05)`, .35s. Unter 767px kompaktere Abstände.

Quelle: `styles_lm_hum/components/content-elements/_tagline.scss`

### Tagline-Video

*Theme: HUM · Klassen: `.tagline-video`*

16:9, max. Höhe `clamp(220px, 45vh, 560px)`, Video `object-fit: cover`, weiße zentrierte Headline `clamp(1.5rem, 4.5vw, 3.5rem)` mit Textschatten.

Quelle: `styles_lm_hum/components/content-elements/_tagline.scss`

### Seiten-Hero (Verlauf)

*Theme: HUM · Klassen: `.meta-page .contact-page .report-page`*

Heller Verlauf von `#f2fbfb` nach Weiß mit Teal-Schein oben rechts, Padding 42px 22px 76px, Dachzeile, H1 und H2 in H3-Größe.

Quelle: `styles_lm_hum/components/content-elements/_page-themes.scss`

---

## 17. Komponenten – Layout

### Spaltenraster

*Theme: HUM · Klassen: `.rs-columns .rs-column .equal`*

RockSolid-Columns mit Gutter 1/13, bis 6 Spalten, Umbruch bei 900px und 600px. `.equal` gleicht die Spaltenhöhen an.

Quelle: `styles_lm_hum/components/content-elements/_spalten.scss`

### Footer

*Theme: HUM · Klassen: `.page-footer .footer-bar`*

Fläche `g-050`, Text `--text`, Link-Hover `p-600`, `h3` 1.2em / 400. Logogalerie 2-spaltig, Logos max. 120px. Raster bis 10 Spalten mit 6.25 % Gutter.

Quelle: `styles_lm_hum/base/layout/_page-footer.scss`

---

## 18. Komponenten – Navigation

### Top-Bar

*Theme: HUM · Klassen: `.header-bar .header-top-links`*

42px hoch auf `--brand`, weiße Schrift. Links als Kacheln `p-600`, Hover `p-700`, aktiv `p-700` 8 % heller, letzter Eintrag `p-600` 5 % heller. Schrift .9em, Laufweite .05em.

Quelle: `styles_lm_hum/components/navigation/_header-top.scss`

### Mega-Menü

*Theme: HUM · Klassen: `.mod_rocksolid_mega_menu.main-navigation`*

Ab 1200px. Aktive Hauptpunkte schwarz, Chevron-Button 24px. Dropdown: Grund `--bg`, Rand `g-200`, `--shadow-s`, Padding .75em. Spaltentitel als grüne Leiste (`p-600`, weiß, 500, Radius 2px), Links auf leicht dunklerem Grau mit optionaler Unterzeile. `.mm-split` teilt 3:1.

Quelle: `styles_lm_hum/components/navigation/_mega-menu.scss`

### Mobile Navigation

*Theme: HUM · Klassen: `.main-navigation-mobile .mobile-nav-head .mobile-nav-quicklinks`*

Bis 1199px, Offcanvas 82 % (max. 22rem), Grund `--bg`.
- **Kopf:** sticky, `--brand`, Telefonnummer und Schließen-Button (2.75rem).
- **Logozeile** 2.5rem, **Quicklinks** im 2er-Raster (`p-600`, letzter Eintrag orange `o-600`).
- **Einträge:** Padding .85em 3.25em .85em 1em, Linie `g-200`; Hover `--brand-subtle`; aktiv `--brand` mit `--on-brand`.
- **Unterebenen:** eingerückt, 3px Brand-Linie links.

Quelle: `styles_lm_hum/components/navigation/_mobile-nav.scss`

### Sidebar-Navigation

*Theme: HUM · Klassen: `.sidebar .sub-nav-left .sub-navigation`*

Box `g-050` mit `--shadow-m`, Titel als volle grüne Leiste (1.4em, 400, weiß). Einträge `g-100`, Hover/aktiv `g-200`, Pfeil ▸ dreht beim Öffnen. Zweite Variante `.sub-navigation` mit Brand-Linie links.

Quelle: `styles_lm_hum/components/navigation/_sidebar-nav.scss`

### Breadcrumb

*Theme: HUM · Klassen: `.mod_breadcrumb`*

.75em, rechtsbündig auf Weiß, Farbe `g-800`, Hover `p-700`. Erstes Element ist ein Home-Icon (1rem, SVG-Maske).

Quelle: `styles_lm_hum/components/navigation/_breadcrumb.scss`

---

## 19. Komponenten – Events und News

### Event-Karte

*Theme: HUM · Klassen: `.event-card`*

Datums-Chip (`--brand`, weiß, Radius 8px, Tag 16px/700, Monat 10px), Meta 14px `--text-muted`, Titel erbt Farbe, CTA am Kartenende.

Quelle: `styles_lm_hum/components/content-elements/_events.scss`

### Eventliste

*Theme: HUM · Klassen: `.event-list-wrapper .event-list-wrapper-webinar`*

Ab 600px Text 70 % und Bild 30 %. Datum als Versal-Leiste auf `p-050`, Titel 24px `--text-brand`, Zeit mit Tabellenziffern, Trennlinie `--border-subtle`.

Quelle: `styles_lm_hum/components/content-elements/_events.scss`

### Event-Tageskarte und Archiv

*Theme: HUM · Klassen: `.day-container .event-flex .category-badge .event-pagination`*

Karte `g-100`, Rand `--border`, Radius 6px, `--shadow-s`, Hover hebt um 2px. Archiv 2-spaltig ab 900px, Kategorien als 10px-Versal-Badges. Jahres-/Monatstitel zentriert; Pagination-Chips, aktiv `p-300`. Filter per `webinar-filter.js`.

Quelle: `styles_lm_hum/components/content-elements/_events.scss`

### Programm

*Theme: HUM · Klassen: `.programm .prog__datum .prog__row .prog__zeit .prog__titel .prog__ref .prog__person`*

Datum 24px mit 3px Linie `p-200`; Zeilen als Grid aus Uhrzeit und Inhalt (`g-100`). Titel 20px / 600, Pause auf `p-050`. Mobil einspaltig.

Quelle: `styles_lm_hum/components/content-elements/_events-program.scss`

### News-Karte

*Theme: HUM · Klassen: `.news-list-boxed-item .news-startpage`*

Bild mit `--shadow-s`; Hover: Anheben 3px, `--shadow-m-hover`, Overlay `p-500` 30 % mit „WEITERLESEN“. Startseiten-Titel 1.4em, min. 3em hoch.

Quelle: `styles_lm_hum/components/content-elements/_news.scss`

---

## 20. Komponenten – Anwenderberichte

### Berichtliste

*Theme: HUM · Klassen: `.page-berichtliste .bericht`*

Grid 110px / Inhalt / 220px. Titelleiste `--bg-subtle` mit 5px Brand-Linie, Berichtsnummer auf `p-100`, Wundart-Icon max. 80px, Fakten-Spalte rechts. Umbruch bei 1024px und 360px.

Quelle: `styles_lm_hum/components/content-elements/_berichte.scss`

### Bericht-Detail

*Theme: HUM · Klassen: `.bericht_detail_seite .bericht-hero .bericht-stats .bericht-card .bericht__galerie .bericht__fazit`*

- **Hero:** Text und Bild (max. 45vw / 450px), Badges `--brand | --outline | --neutral`, Autorenliste mit runden Initialen.
- **Kennzahlenband:** randlos auf `--brand`, weiße Werte, „Stand“ rechts.
- **Patientendaten & Anamnese:** Karten im Verhältnis 2:1, weiß, Radius 4px.
- **Galerie:** 4 Spalten, unter 768px 1 Spalte.
- **Fazit:** randloses Band auf `p-050`, danach Zurück-Zeile.

Quelle: `styles_lm_hum/components/content-elements/_berichte.scss`

---

## 21. Komponenten – Produkt

### Produktliste

*Theme: HUM · Klassen: `.product-list .article-number .article-name .product-info`*

Artikelnummer-Badge (5px Brand-Linie, `g-050`, `--shadow-sm`), Name 18px / 600 `--brand`, Zertifikats-Icons 24px. Bildspalte 170px, Info-Spalte 220px auf `--bg-subtle`. Steril in Brand, unsteril in `o-500`. Leerzustand `.product-empty`.

Quelle: `styles_lm_hum/components/ui-elements/_metamodels.scss`

### Produktfilter

*Theme: HUM · Klassen: `.produktfilter`*

Sidebar auf `--bg-subtle`, Titelleiste `p-600`, Gruppen-Labels 300 `--text-brand`, Felder weiß mit Rand `--border` und Radius 4px.

Quelle: `styles_lm_hum/components/content-elements/_produktfilter.scss`

### Produktdetailseite

*Theme: HUM · Klassen: `.produktbild .hauptblock .related-blocks .white-shadow`*

Transparenter Hintergrund, freigestelltes Produktbild (max. 480px) ohne Rahmen, zweispaltiger Hauptblock (min. 280px je Spalte), weiße Karten mit `--shadow-s`.

Quelle: `styles_lm_hum/components/content-elements/_produktdetails.scss`

### Portfolio-Tabelle

*Theme: US · Klassen: `.portfolio .portfolio-row .row-dark .row-light`*

Weiße Karte (Radius 6px, `--shadow-m`), Zeilen mit 3 Spalten, Kopfzeile auf `--brand`. Produktzeilen mit Thumbnail 2.75em und Status-Badge steril (Teal) / nonsteril (Orange). Unter 900px gestapelt.

Quelle: `styles_lm_us/components/content-elements/_portfolio.scss`

### IFU-Downloadliste

*Theme: IFU · Klassen: `.ifu-liste .ifu-produktliste .ifu-liste-downloads .ifu-kopf`*

Weiße Karte mit `.ce-shadow`, Radius 4px. Gebrauchsanweisungen als linksbündige Download-Liste mit kompakten Buttons. Zentrierte H1 in `p-700`.

Quelle: `styles_lm_ifu/components/content-elements/_ifu-klassen.scss`

---

## 22. Komponenten – Aktionen

### Weihnachtsrätsel

*Theme: HUM · Klassen: `.weihnachtsraetsel .wr-loesung .wr-feld .wr-formular`*

Weiße Karten (Radius 18px, Rand `g-200`) mit Nummernkreis `p-800`. Buchstabenfelder bis 3rem, markierte Felder gelb (`#fbefc9` / `#d9a233`), Fokus mit Teal-Ring.

Steuerung per Klassen: `wr-laenge-8`, `wr-markiert-3`, `wr-vorgabe-2-E`, `wr-ziel-NAME`, `wr-pflicht`.

Quelle: `styles_lm_hum/components/content-elements/_weihnacht.scss, theme/js/weihnacht.js`

---

## 23. Ikonografie und Bildsprache

- **Icons:** 411 SVG-Icons in vier Farbfassungen (`ligasano/icons/gruen|orange|grau|schwarz`). UI-Icons (Chevron, Pfeil, Home, Schließen, Telefon) sind SVG-Masken oder Data-URIs.
- **Persona- und Wundart-Icons:** `ligasano/hum/icons/`, Bericht-Icons in `theme/icons/mm-berichte/`.
- **Pads:** Produktmotive in Grün, Orange, Weiß (`theme/image/pads`).
- **Illustrationen:** `ligasano/hum/illustration/` in 16:9, 1:1, 4:3 und Banner.
- **Fotografie:** Anwendungsszenen als WebP; Produktfreisteller mit weichem Drop-Shadow.
- **Zertifikate:** EMAS, DQS, QUB, ICW, FgSKW, ECM (`ligasano/brands`).
- **Logos:** `theme/image/ci/` – Standard, invertiert, VET, US; dazu Favicons und Wellen-Motiv.
- **Bilder:** standardmäßig ohne Rahmen; `.img-no-frame` entfernt Rand, Schatten und Padding vollständig.

---

## 24. Barrierefreiheit

Ziel: WCAG 2.1 AA.

- Sichtbarer Fokus bei Buttons (Hover-Optik) und Link-Boxen (2px-Ring), Fokus-Ring im Portfolio und Rätsel.
- Reduced Motion in CTA, Hero-Karte, News, Link-Boxen, Aufklapp-Inhalt und Floating-Link.
- Mega-Menü mit `aria-haspopup`, `aria-expanded` und Tastaturbedienung über `.is-open`.
- Rätselfelder mit `aria-label` je Buchstabe.
- Offene Punkte (Kontrast, Link-Farbe, Formular-Fokus) siehe „Offene Punkte“.

---

## 25. Theme-Varianten

| Kürzel | Bereich | Build | Unterschiede |
|---|---|---|---|
| HUM | Humanmedizin (Basis) | 120 | Vollständiges System: Tokens und alle Komponenten. |
| VET | Veterinär | 8 | Bindet HUM 1:1 ein, keine eigenen Regeln. Eigene Logos und Favicons. |
| PlantaFit | PlantaFit | 6 | Bindet HUM 1:1 ein, keine eigenen Regeln. |
| US | USA (englisch) | 33 | HUM plus: weißer Header, Footer dunkel (`#17262e`) mit Verlauf, Headlines in `--text`, Bild-Zoom statt Weichzeichnen, Hero-Verlauf, Portfolio-Tabelle, eigener Cookie-Dialog, LinkedIn-Link. |
| IFU | Gebrauchsanweisungen | 1^6 | HUM plus: Header `--col-p-700`, linksbündiges Mega-Menü mit weißer Schrift, Footer zentriert, IFU-Klassen und grüner Formular-Button. |

---

## 26. Offene Punkte

Befunde aus dem Code-Stand, nach Priorität.

### 1. Kontrast Brand und Orange

*Priorität: hoch*

Weiß auf `--brand` = 3,57:1, Weiß auf `--accent` = 2,76:1. Buttons (14px/600) verfehlen WCAG AA.

**Vorschlag:** Buttonfläche Grün auf `p-700` (4,82:1), Orange auf `o-800` (5,71:1) oder dunkler Text.

### 2. Fließtext-Link zu hell

*Priorität: hoch*

`--text-link` = `#14988a` erreicht nur 3,57:1.

**Vorschlag:** `--text-link` auf `--text-brand` (`p-700`) setzen.

### 3. Formularfelder ohne Fokus-Stil

*Priorität: hoch*

`_forms.scss` setzt `outline: none !important` auf Felder und definiert keine `:focus`-Regel.

**Vorschlag:** `:focus-visible` mit `--border-focus` ergänzen und im Browser mit Tastatur prüfen.

### 4. Nicht definierte Custom Properties

*Priorität: mittel*

`--space-xs`, `--space-xxs`, `--space-1`, `--radius-xxs`, `--card-pad`, `--text-p-600` werden ohne Fallback genutzt, aber in den Theme-SCSS nicht definiert. Die Deklarationen wirken nur, wenn sie von außen kommen.

**Vorschlag:** Definieren oder auf vorhandene Tokens umstellen (`--padding-*`, `--radius-2`, `--col-p-600`).

### 5. Primär 500 uneinheitlich

*Priorität: mittel*

`p-500` ist `#00bcb3`, der Kommentar nennt RGB 35,180,179 (`#23b4b3`). Logo: `#22b4b3`/`#2bb6b7`, Wellengrafik: `#00bcb3`, dazu `#2ab3b1`, `#2ab7b5`, `#28b4ad`.

**Vorschlag:** Ein verbindliches Marken-Teal festlegen (CI-Entscheidung).

### 6. US-Headlinegewicht wirkungslos

*Priorität: mittel*

`headline-base` setzt `font-weight: 500 !important`; das `font-weight: 600` für H1 in `styles_lm_us` greift deshalb nicht.

**Vorschlag:** `!important` im Mixin entfernen oder im US-Theme gezielt überschreiben.

### 7. Tippfehler im Produkt-Accordion

*Priorität: mittel*

`_accordion.scss` Zeile 212 `adding: 24px` und Zeile 218 `ap: 24px` sind ungültig.

**Vorschlag:** Zu `padding` und `gap` korrigieren.

### 8. Schriftgewicht 500 ohne Schnitt

*Priorität: niedrig*

Headlines nutzen 500, vorhanden sind 300, 400, 600, 700, 800. Der Browser rendert Roman (400).

**Vorschlag:** Als „Roman“ festschreiben oder Medium-Schnitt ergänzen.

### 9. Farben außerhalb der Palette

*Priorität: niedrig*

`#e5e8ea`, `#3a3f42`, `#f4f5f7`, `#d8e6e8`, `#2ab3b1`, `#2ab7b5`, `#229a98`, `#fbefc9`, `#d9a233`, `#f2fbfb`, `#17262e`, `#1e3642`, `#21313c`, `#ccc`, `#999`.

**Vorschlag:** Als Tokens anlegen oder auf die Palette abbilden.

### 10. Viele freie Breakpoints

*Priorität: niedrig*

Neben den Tokens: 1024, 767/768, 640, 479/480, 360px. Alias `$bp-nav-collapse` = 900px, die Navigation klappt aber bei 1199px um.

**Vorschlag:** Auf Breakpoint-Tokens zurückführen; Nav-Umbruch 1200px festschreiben.

### 11. Mehrere Schatten-Systeme

*Priorität: niedrig*

Tokens, Alt-Mixins mit `!important` und lokale Werte (Berichte, Formulare, Rätsel, Link-Boxen).

**Vorschlag:** Auf `--shadow-*` vereinheitlichen.

### 12. Zwei Button-Schreibweisen

*Priorität: niedrig*

`.btn--*` und `.btn-full-*` bestehen parallel.

**Vorschlag:** `.btn--*` als Standard dokumentieren.

### 13. Grau-Skala nicht monoton

*Priorität: niedrig*

`g-100` (`#f8f8f8`) ist heller als `g-050` (`#f6f6f7`).

**Vorschlag:** Werte tauschen oder die Abweichung bewusst dokumentieren.

### 14. Doppelte und leere Regeln

*Priorität: niedrig*

`_berichte.scss` wiederholt die `.bericht`-Regeln unter `.page-berichtliste` und enthält viele `--dummy: 0`-Platzhalter. `_ifu-klassen.scss` definiert `.ifu-liste-downloads` doppelt.

**Vorschlag:** Zusammenführen und Platzhalter entfernen.

### 15. Build-Stempel der Varianten

*Priorität: niedrig*

IFU hat `--build-stamp-ifu: 1^6`; US und PlantaFit verwenden den Namen `--build-stamp-vet`.

**Vorschlag:** Wert und Namen korrigieren.

### 16. Kein Dark Mode

*Priorität: info*

Es gibt keine Tokens für ein dunkles Farbschema.

**Vorschlag:** Nur bei Bedarf über die Rollen-Tokens ergänzen.

---

## 27. Anhang – Token-Datei (CSS)

Kompakte Token-Datei zur Übernahme in andere Werkzeuge. Hinweis: `--space-*` ist hier ein Ableitungs-Vorschlag; im Theme heißen die Variablen `--padding-*` und `--margin-*`.

```css
:root {
  /* Primitive Farben */
  --col-g-050: #f6f6f7;
  --col-g-100: #f8f8f8;
  --col-g-200: #e0e1e2;
  --col-g-300: #c7c9cc;
  --col-g-400: #afb2b6;
  --col-g-500: #969ba0;
  --col-g-600: #7e8389;
  --col-g-700: #666c73;
  --col-g-800: #4d545d;
  --col-g-900: #353d47;
  --col-g-950: #2c2d2e;
  --col-p-050: #eefcfc;
  --col-p-100: #9eecec;
  --col-p-200: #76dedd;
  --col-p-300: #53cfcc;
  --col-p-400: #38c1be;
  --col-p-500: #00bcb3;
  --col-p-600: #14988a;
  --col-p-700: #118073;
  --col-p-800: #0e665b;
  --col-p-900: #0c4d44;
  --col-p-950: #0a342f;
  --col-o-050: #f3e3d8;
  --col-o-100: #f3d8c5;
  --col-o-200: #f3c3a0;
  --col-o-300: #f3ac7a;
  --col-o-400: #f39755;
  --col-o-500: #f38538;
  --col-o-600: #ef7d1a;
  --col-o-700: #c26a23;
  --col-o-800: #995522;
  --col-o-900: #70421f;
  --col-o-950: #472e1b;
  --white: #ffffff;
  --black: #000000;
  /* Rollen */
  --brand: var(--col-p-600);
  --brand-hover: var(--col-p-700);
  --brand-active: var(--col-p-800);
  --brand-emphasis: var(--col-p-900);
  --brand-subtle: var(--col-p-100);
  --brand-subtle-hover: var(--col-p-200);
  --on-brand: var(--col-p-050);
  --accent: var(--col-o-600);
  --accent-hover: var(--col-o-700);
  --accent-active: var(--col-o-800);
  --accent-subtle: var(--col-o-100);
  --on-accent: var(--col-o-950);
  --text: var(--col-g-900);
  --text-muted: var(--col-g-700);
  --text-subtle: var(--col-g-500);
  --text-inverse: var(--col-g-050);
  --text-brand: var(--col-p-700);
  --text-link: var(--col-p-600);
  --text-link-hover: var(--col-p-700);
  --bg: var(--col-g-050);
  --bg-subtle: var(--col-g-100);
  --bg-muted: var(--col-g-200);
  --bg-inverse: var(--col-g-900);
  --surface: var(--col-g-050);
  --surface-brand: var(--col-p-050);
  --surface-accent: var(--col-o-050);
  --border: var(--col-g-200);
  --border-strong: var(--col-g-300);
  --border-subtle: var(--col-g-100);
  --border-brand: var(--col-p-600);
  --border-focus: var(--col-p-500);
  /* Schrift */
  --font-base: 'Frutiger', sans-serif;
  --font-title: 'Frutiger', sans-serif;
  --font-hand: 'Segoe Print', cursive, sans-serif;
  --font-liga: 'Ligamed Hand', cursive, sans-serif;
  --font-us: 'Cormorant Garamond', cursive, sans-serif;
  --fontsize-xxs: .625em;
  --fontsize-xs: .75em;
  --fontsize-s: .875em;
  --fontsize-m: 1em;
  --fontsize-l: 1.125em;
  --fontsize-xl: 1.25em;
  --fontsize-xxl: 1.5em;
  --fontsize-3xl: 1.75em;
  --fontsize-4xl: 2em;
  --fontsize-5xl: 2.25em;
  --fontsize-6xl: 2.5em;
  --fontsize-7xl: 2.8em;
  --h1-size: 1.58rem;
  --h2-size: 1.42rem;
  --h3-size: 1.12rem;
  --h4-size: 1.00rem;
  --h5-size: 0.98rem;
  --h6-size: 0.90rem;
  /* Abstand */
  --space-0: 0;
  --space-025: 0.25em;
  --space-05: 0.5em;
  --space-075: 0.75em;
  --space-1: 1em;
  --space-15: 1.5em;
  --space-2: 2em;
  --space-3: 3em;
  --space-4: 4em;
  --space-5: 5em;
  --space-6: 6em;
  /* Radius */
  --radius-2: 2px;
  --radius-4: 4px;
  --radius-6: 6px;
  --radius-8: 8px;
  --radius-12: 12px;
  --radius-18: 18px;
  --radius-24: 24px;
  --radius-32: 32px;
  --btn-radius: 9.6px;
  /* Schatten */
  --shadow-none: none;
  --shadow-s: 0 8px 26px rgba(0, 0, 0, .08);
  --shadow-s-hover: 0 8px 26px rgba(0, 0, 0, .14);
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, .10), 0 6px 14px -2px rgba(0, 0, 0, .20);
  --shadow-sm-hover: 0 1px 2px rgba(0, 0, 0, .15), 0 6px 14px -2px rgba(0, 0, 0, .30);
  --shadow-m: 0 2px 4px rgba(0, 0, 0, .10), 0 14px 30px -8px rgba(0, 0, 0, .30);
  --shadow-m-hover: 0 2px 4px rgba(0, 0, 0, .16), 0 14px 30px -8px rgba(0, 0, 0, .42);
  --shadow-l: 0 2px 5px rgba(0, 0, 0, .12), 0 16px 34px -10px rgba(0, 0, 0, .34);
  --shadow-l-hover: 0 2px 5px rgba(0, 0, 0, .18), 0 16px 34px -10px rgba(0, 0, 0, .46);
}

@media (min-width: 600px) { :root { --h1-size: 2.03rem; --h2-size: 1.70rem; --h3-size: 1.40rem; --h4-size: 1.15rem; --h5-size: 1.10rem; --h6-size: 0.98rem; } }
@media (min-width: 1200px) { :root { --h1-size: 2.70rem; --h2-size: 2.40rem; --h3-size: 1.70rem; --h4-size: 1.40rem; --h5-size: 1.25rem; --h6-size: 1.08rem; } }
```

---

## 28. Anhang – Quellen

| Thema | Pfad |
|---|---|
| Primitive Tokens | `theme/styles_lm_hum/token/` |
| Farbrollen | `theme/styles_lm_hum/base/color/` |
| Typografie | `theme/styles_lm_hum/base/typography/` |
| Layout, Frames, Header, Footer | `theme/styles_lm_hum/base/layout/` |
| Komponenten | `theme/styles_lm_hum/components/` |
| Varianten | `theme/styles_lm_us\|vet\|ifu\|plantafit/` |
| Skripte | `theme/js/` |
| Markup | `templates/` |
| Assets | `theme/font`, `theme/image`, `theme/icons`, `ligasano/` |
