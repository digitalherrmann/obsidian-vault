---
typ: projekt
projekt: LIGASANO Anwenderberichte
kategorie: webentwicklung
framework: Contao 5.3 MetaModels
status: in Umsetzung
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - contao
  - ligasano
  - metamodels
  - projekt
---

# Anwenderberichte als MetaModels-Struktur

Haupttabelle `mm_anwenderberichte`, Hilfstabellen `mm_ab_*`. Entscheidungen vom 05.11.2026:
- Kapitel der Broschüre = Wundart; Stufen nur als Bezeichnung (Erklärungen später); Autoren in eigener Tabelle; Berichtsteil als 5 feste Paare Galerie + Text
- Je Wundart mit Stufen (Dekubitus, Ulcus cruris, Diabetische Fußulzera, Verbrennungen) eigene Stufen-Tabelle, im Backend als Checkboxen je nach gewählter Wundart
- Zusatzfelder Körperregion, Vorerkrankungen, Versorgung (Ambulant/Stationär/HomeCare/Pflege-Altenheim/Intensiv) als Mehrfachauswahl; Teasertext per RTE
- „Anwendungsbereich“ = Fachbereich/Patientengruppe (Podologie, Intensivpflege, Pädiatrie, Neonatologie, Prävention)
- Sprachen: DE, EN, ES, IT, PL
- Frontend-Filter: bei fester Sortierung im Listen-Element muss „Überschreiben der Sortierung erlauben“ aktiv sein ([[Fehlerlösung MetaModels Filter wirkt nicht]])
- Autoren-Tags nutzen das Alias-Attribut (z. B. `koch-beate`)
Doku-Doc: „MetaModels-Struktur Anwenderberichte (LIGASANO)“. Gehört zu [[LIGASANO Website]].
