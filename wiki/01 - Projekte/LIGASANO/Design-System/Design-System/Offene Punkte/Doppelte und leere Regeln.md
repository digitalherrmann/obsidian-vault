---
ds: ligasano
typ: "befund"
prioritaet: "niedrig"
rang: 3
status: "offen"
nr: 14
---
`_berichte.scss` wiederholt die `.bericht`-Regeln unter `.page-berichtliste` und enthält viele `--dummy: 0`-Platzhalter. `_ifu-klassen.scss` definiert `.ifu-liste-downloads` doppelt.

**Vorschlag:** Zusammenführen und Platzhalter entfernen.
