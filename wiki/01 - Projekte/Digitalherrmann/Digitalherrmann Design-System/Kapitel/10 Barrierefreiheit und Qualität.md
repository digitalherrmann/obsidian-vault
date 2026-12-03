---
system: papier
typ: kapitel
nummer: 10
thema: Barrierefreiheit und Qualität
tags:
- design-system
- papier
---

# Kapitel 10 · Barrierefreiheit und Qualität

| Bereich | Regel |
|---|---|
| Kontrast | Fließtext ≥ 4,5:1, große Überschriften ≥ 3:1, UI und Grafik ≥ 3:1. Jede neue Kombination wird gerechnet (`scripts/kontrast-pruefung.py`). Gemessen im Nacht-Thema: Text/Grund 15,0:1, gedämpft 9,0:1, Akzent 10,1:1, weißer Text auf Primärbutton 5,6:1. |
| Schnitt | Unter 20 px nie unter 300. Kleintext bis 14 px mindestens 400, bei kleinen UI-Texten 600. |
| Touch / Klick | ≥ 44 px, gesamte Karte als Link (ein Anker, `::after`-Overlay). Links im Karteninhalt verlieren dann ihre eigene Klickbarkeit. |
| Fokus | 2 px Azure 600, Offset 3 px (auf Dunkel weiß). Nie `outline: none` ohne Ersatz. |
| Semantik | Ein H1 pro Seite. Titel-Tag und Optik sind getrennt wählbar (Gliederung bleibt, Optik ändert sich). |
| `prefers-contrast: more` | Gedämpfter Text wird Volltext, Haarlinien 60 %, Fokus 3 px, Links unterstrichen. |
| `prefers-reduced-transparency` | Alle Unschärfen aus, Flächen deckend. |
| `forced-colors: active` | Fokus `Highlight`, Buttons mit Rahmen. |
| Bewegung | Alles hinter `motion-safe`. Das Hero zeigt unter reduzierter Bewegung sofort den Endzustand. |

Die Regeln stehen in `utilities/_a11y.scss` und im Material-Mixin.

### Code-Konventionen

| Konvention | Inhalt |
|---|---|
| Werte | Aus Tokens, keine freien Hex- oder Pixelwerte in Komponenten. |
| Klassen | BEM-artig (`ce-*`). HTML-Klassennamen nie ändern, die SCSS hängt daran. |
| `!important` | Apostrophe setzt Inline-Styles für die Stil-Reiter (Padding, Margin), deshalb stehen einzelne Regeln mit `!important` (Hero-Padding, InfoBox-Textfarbe). |
| Redaktionsfarben | Redaktionsinhalt trägt feste Inline-Farben aus `backend/lib/area.js`. Die dunklen davon folgen im dunklen Thema den Tokens (`_rich-text.scss`, Mixin `inline-farbe`). Neue Palettenfarben müssen dort ergänzt werden. |
| Helle Verläufe im Dunkeln | `@include t.tinte-hell` setzt die Text-Tokens auf Papier-Werte zurück (Themenbereiche-Treppe ab Stufe 3, Zettel „Die Person dahinter“). `--stufe-3-von` hebt den Verlaufsanfang im dunklen Thema an. |


---
Zurück: [[09 Seitentypen]] · [[Design-System]] · Weiter: [[11 Icons, Bilder, Code]]
