---
system: papier
typ: kapitel
nummer: 6
thema: Komponenten
tags:
- design-system
- papier
---

# Kapitel 6 · Komponenten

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
Zurück: [[05 Bewegung, Material, Linien]] · [[Design-System]] · Weiter: [[07 Sektions-Hintergründe]]
