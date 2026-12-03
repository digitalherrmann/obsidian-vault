---
typ: projekt
projekt: LIGASANO Event-Filter
kategorie: webentwicklung
framework: Contao 5.3
status: in Umsetzung
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - contao
  - ligasano
  - projekt
---

# Event-Kategorie-Filter (Webinare, Messen, Fortbildungen)

**Entscheidung 03.11.2026:** eigene clientseitige Lösung statt Bundle. Dropdown wird per JavaScript aus den Kategorie-Badges im HTML gebaut; nicht passende Events werden per CSS/`hidden` ausgeblendet; beim Laden sind alle Events sichtbar. Der Bereich (Webinare, Messen, Fortbildungen) ist vordefiniert, jeder Bereich hat eigene Kategorien.

- Script: `/files/lm-theme/js/webinar-filter.js`, eingebunden im Seitenlayout neben dem CCM19-Script, Testseite `/web` auf `2026.ligasano.us`
- Fortbildungs-Slider: RockSolid-Slider-Modul „HUM - Event List - Fortbildung Liste“, Template `event_teaser`; Reader „HUM - Event Reader Fortbildung“ (Template `event_full_detail_fortbildung`)
- Detailseiten im Zweig „Include Seiten“; URLs ohne Pfad und `.html`
- Webinar-Teaser: Zoom-Button (Klasse `__zoom`) soll nach dem Eventdatum automatisch verschwinden
- Offenes Problem: Klick auf Event-Link führt zu 404
Gehört zu [[LIGASANO Website]]; Entscheidung: [[Entscheidung 2026-11-03 Event-Filter eigene Lösung]].
