---
system: papier
typ: kapitel
nummer: 9
thema: Seitentypen
tags:
- design-system
- papier
---

# Kapitel 9 · Seitentypen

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
Zurück: [[08 Widget-Katalog]] · [[Design-System]] · Weiter: [[10 Barrierefreiheit und Qualität]]
