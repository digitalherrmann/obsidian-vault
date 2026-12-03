---
typ: projekt
projekt: Favoriten (fav.aherrmann.org)
kategorie: webentwicklung
framework: offen
hosting: IONOS VPS
status: in Arbeit
domain: fav.aherrmann.org
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - projekt
---

# Favoriten-Seite und zentrale Lesezeichen

## Web-Ansicht (fav.aherrmann.org)
~3.750 Links, verschachtelte Ordner. Gewünscht: Umschalter Liste (Name, URL, Icon) / Cards (Vorschau, Inhaltsangabe); Sortierung nach Ordnerstruktur; Drag & Drop; Bearbeiten/Löschen; neue Einträge/Ordner; Export als Bookmark-HTML; Import mit Ersetzen/Ergänzen. Umsetzung per Claude Code anhand einer Spezifikations-MD.

## Zentrale Verwaltung
- Master auf dem VPS unter `/var/www/dh-info/api/favoriten`: `fav-standard.html`, `fav-ligamed.html`, `fav-dev.html`
- Vivaldi-Profile: „Digitalherrmann“ (früher „Arbeit“), „Develop“, „Ligamed“
- Sync per Browser-Erweiterung (Floccus), Dateien nur per SSH erreichbar (nicht öffentlich)
