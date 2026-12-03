---
system: papier
typ: kapitel
nummer: 8
thema: Widget-Katalog
tags:
- design-system
- papier
---

# Kapitel 8 · Widget-Katalog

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
Zurück: [[07 Sektions-Hintergründe]] · [[Design-System]] · Weiter: [[09 Seitentypen]]
