---
typ: projekt
projekt: LIGASANO Website
kategorie: webentwicklung
framework: Contao 5.3
hosting: Kundenserver (nur FTP)
datenbank: MySQL/MariaDB (MetaModels)
status: aktiv
kunde: LIGAMED medical Produkte GmbH
domain: ligasano.com / ligasano.us
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - contao
  - ligasano
  - projekt
---

# LIGASANO® Website (Contao 5.3)

Arbeitgeberprojekt für die LIGAMED medical Produkte GmbH (Cadolzburg), Hersteller der LIGASANO®-Wundversorgung (weiß, orange, grün; Wundputzer®), LIGASANO VET, PLANTAFIT®, Inhouse-Seminare und Fortbildungen (A.Pf.E.L., W.U.N.D.E., Parkett).
**Zugriff:** nur FTP/Contao-Backend, kein SSH. Staging: `2026.ligasano.us`.

## Stack
Contao 5.3, MetaModels, RockSolid TAO Theme, RSCE, RockSolid Mega Menu, Notification Center Pro, scssphp 1.13 (Contao-Combiner, kein dart-sass).

## Unterseiten dieses Projekts
- [[LIGASANO Lead-Routing]] · [[LIGASANO Event-Filter]] · [[LIGASANO Anwenderberichte]] · [[LIGASANO Wundreinigung SEO]]
- [[LIGASANO Theme 0V2]] · [[LIGASANO Content-Prinzipien]] · [[LIGASANO Bildsprache]]
- Testinstanz: [[ls-we]]

## Relaunch-Themen
- Redirect-Konzept: bisherige zweisprachige .com (/de/, /en/) → .de-Domain; /en/ bleibt auf .com; manuelle Redirects haben Vorrang
- Produktvarianten per MetaModels (`mm_produkte`, `varbase`/`vargroup`, Aggregatfelder `*_all`, `MetaModelsVariantSyncListener.php`); US-Markt-Filter (`art = US-Markt`)
- Newsletter-Archiv: CleverReach-Mailings per iFrame (Standarddomain `257335.seu2.cleverreach.com`, nicht die eigene Tracking-Subdomain mit SSL-Fehler)
- Backend-Menü: eigener `BackendMenuListener` (`ligasano_backend_mod`); geplant „MM - Allgemein/Produkte/Veterinär/Anwenderberichte“
- Claude-Design-System-Artefakt „ls-de“ mit 18 Komponenten

## Offen
- Korrekturrunde der Marketingleitung (~35 Punkte, v. a. Materialbedarf-Artikelnummern); Info-PDF-Links im Materialbedarf generell falsch
- Fehlerhafte Event-Links (404) prüfen
- `nachkaufpackungen`-Tags-Attribut erscheint nicht im Frontend-Template
- Umlaut-Dateinamen beim SFTP-Sync: [[Fehlerlösung Umlaute NFC NFD SFTP]]
