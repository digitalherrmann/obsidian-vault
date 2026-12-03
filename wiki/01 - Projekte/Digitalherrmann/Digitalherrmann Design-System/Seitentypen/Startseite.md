---
system: papier
typ: seitentyp
art: Seite
schluessel: '@apostrophecms/home-page'
modul: '@apostrophecms/home-page'
template: HomePage.astro
kapitel: '[[09 Seitentypen]]'
tags:
- design-system
- papier
---

# Startseite

Registry-Schlüssel `@apostrophecms/home-page` · Template `frontend/src/templates/HomePage.astro`

Template `HomePage.astro`. `<div class="home">` mit einer einzigen Area `main`. Einzige Seite mit dem vollen Hero-Auftritt. Referenz: `docs/design/startseite/dh-startseite-papier.html`.

| # | Abschnitt | Umsetzung |
|---|---|---|
| 1 | **Hero** (Papier-Fächer) | Dachzeile (Chip), H1 zweizeilig mit Kernphrase („… **wirkt und skaliert**“), Subline, zwei Buttons (Primär „Themen entdecken“, Quiet „Projekt anfragen“). Hintergrund `hero` / `streifen`. |
| 2 | **Aktuell** („Was gerade relevant ist“) | Drei lose Blätter (`.ce-card` PostIt), je Kategorie-Einband, Datum, Lesezeit, „Weiterlesen“. |
| 3 | **Themenbereiche** („Fünf Themenbereiche, ein Ziel“) | Stufen-Fächer (`ce-chart`, fünf Paneele aufsteigend 270–390 px) auf Canvas 2. |
| 4 | **Schwerpunkt** („KI praktisch, nicht theoretisch“) | Dunkles Band (`schwerpunkt`) mit drei Notizzetteln (`.ce-note`) und Beweis-Zeile mit drei Kennzahlen (Zahl Outfit 200, 2,1rem). |
| 5 | **Person** („Andre Herrmann“) | Blatt auf dem Tisch (`zettel`), links Text und Buttons, rechts Stationsliste (History: 1996 Print, 2003 Web, 2024 KI). |
| 6 | **CTA** („Ein Projekt, das Strategie und Umsetzung braucht?“) | `infobox`, ein Button „Projekt anfragen“. |

Kapitel [[09 Seitentypen]]
