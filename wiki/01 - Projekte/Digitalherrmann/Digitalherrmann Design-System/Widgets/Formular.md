---
system: papier
typ: widget
gruppe: Boxen, Listen, Aufklappen
schluessel: form
label: Formular
frontend: frontend/src/widgets/FormWidget.astro
backend: backend/modules/form-widget/index.js
client_js: true
felder: 58
stil_reiter: padding
kapitel: '[[08 Widget-Katalog]]'
tags:
- design-system
- papier
---

# Formular

Registry-Schlüssel `form` · Gruppe Boxen, Listen, Aufklappen

Vertrauenskarte (Avatar, Name, Badges, Kennzahlen, Adresse, Telefon) neben beliebig vielen Feldern (Text, E-Mail, Telefon, mehrzeilig, Checkbox). Versand per signierter Nutzlast, Honeypot, Zeitfalle, Link-Heuristik, IP-Rate-Limit. Standard: Karte „Zettel hell“, Formular Weiß mit Schatten.

## Dateien

| | Pfad |
|---|---|
| Astro-Komponente | `frontend/src/widgets/FormWidget.astro` |
| Backend-Modul | `backend/modules/form-widget/index.js` |
| Client-JavaScript | `frontend/src/widgets/FormWidget.ts` (über `players.ts` geladen) |

Stil-Reiter (Apostrophe `styles`): `padding`

## Felder im Schema (58)

Ausgelesen aus `backend/modules/form-widget/index.js`.

| Feld | Typ | Bezeichnung | Details |
|---|---|---|---|
| `dachzeile` | string | Dachzeile |  |
| `titel` | string | Titel |  |
| `untertitel` | string | Untertitel |  |
| `untertitelOptik` | select | Untertitel – Darstellung | Werte: `standard`, `kursiv`, `fett`, `fett-kursiv`; Standard `standard` |
| `titelTag` | select | Überschrift — Tag | Werte: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `div`; Standard `h2` |
| `titelOptik` | select | Überschrift — Größe | Werte: (leer), `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| `hintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `transparent` |
| `_hintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `schatten` | boolean | Schatten | Standard `False` |
| `kiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `layerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `layerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `bildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `textFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `layerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `schwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `schwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `main` | area | Hauptinhalt | 22 Widget-Typen erlaubt |
| `zeigeKarte` | boolean | Vertrauens-Karte anzeigen | Standard `True` |
| `kartenAvatarInitialen` | string | Avatar — Initialen |  |
| `kartenName` | string | Name |  |
| `kartenUntertitel` | string | Untertitel |  |
| `kartenBadges` | array | Badges | Unterfelder: `text` |
| `kartenKennzahlen` | array | Kennzahlen | Unterfelder: `wert`, `label` |
| `kartenText` | string | Beschreibungstext |  |
| `kartenAdresseName` | string | Name (Adresszeile) |  |
| `kartenAdresseStrasse` | string | Straße, Hausnummer |  |
| `kartenAdressePlzOrt` | string | PLZ, Ort |  |
| `kartenTelefonLabel` | string | Telefon — Anzeigetext |  |
| `kartenTelefonUrl` | string | Telefon — Link |  |
| `karteHintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `zettel-hell` |
| `_karteHintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `karteSchatten` | boolean | Schatten | Standard `False` |
| `karteKiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `karteLayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `karteLayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `karteBildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `karteTextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `karteLayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `karteSchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `karteSchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `formularHintergrund` | select | Hintergrund | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`, `hero`, `streifen`, `hero-ki`, `hero-design`, `hero-develop`, `hero-optimize`, `hero-pillar`, `schwerpunkt`, `zettel`, `zettel-hell`, `infobox`, `bild`, `bild-parallax`, `bild-layer`; Standard `weiss` |
| `_formularHintergrundbild` | relationship | Bild | verknüpft mit `@apostrophecms/image`; max. 1 |
| `formularSchatten` | boolean | Schatten | Standard `True` |
| `formularKiKennzeichnung` | select | KI-Kennzeichnung | Werte: (leer), `ai`, `generiert`, `bearbeitet` |
| `formularLayerFarbe` | select | Layer-Farbe | Werte: `tinte`, `blau`, `weiss`, `custom`; Standard `tinte` |
| `formularLayerEigeneFarbe` | color | Eigene Layer-Farbe | Standard `#0D2440` |
| `formularBildHelligkeit` | range | Bildhelligkeit (%) | Standard `100`; max. 200 |
| `formularTextFarbe` | select | Text auf Hintergrundbildern | Werte: `hell`, `dunkel`; Standard `hell` |
| `formularLayerLuminanz` | range | Layer-Deckkraft | Standard `55`; max. 100 |
| `formularSchwerpunktObenHintergrund` | select | Obere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `formularSchwerpunktUntenHintergrund` | select | Untere Fläche | Werte: `transparent`, `hell`, `weiss`, `body`, `dunkel`; Standard `transparent` |
| `felder` | array | Formularfelder | Unterfelder: `typ`, `label`, `name`, `pflichtfeld`, `platzhalter` |
| `empfaenger` | string | Empfänger-E-Mail | Pflicht |
| `betreff` | string | Betreff der E-Mail | Standard `Neue Nachricht über das Kontaktformular` |
| `buttonText` | string | Beschriftung Absenden-Button | Standard `Absenden` |
| `erfolgsText` | string | Text nach erfolgreichem Versand | Standard `Danke für Ihre Nachricht! Wir melden uns so schnell wie möglich.` |
| `fehlerText` | string | Text bei Fehler | Standard `Da ist leider etwas schiefgelaufen. Bitte versuchen Sie es erneut oder schreiben Sie uns direkt.` |

Kapitel [[08 Widget-Katalog]] · Hintergrund-Modi [[07 Sektions-Hintergründe]]
