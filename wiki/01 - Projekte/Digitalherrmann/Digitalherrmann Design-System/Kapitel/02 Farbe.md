---
system: papier
typ: kapitel
nummer: 2
thema: Farbe
tags:
- design-system
- papier
---

# Kapitel 2 · Farbe

Die Palette hat eine Primärfarbe (Azure 600), eine Textfarbe (Navy 900, kein Schwarz) und eine Skala von Blatt-Tönen. Komponenten nutzen Rollen, nie die Primitive.

### 2.1 Papier-Palette (Primitive)

| Token | Hex | Rolle | Bester Textkontrast (Navy oder Weiß) |
|---|---|---|---|
| `--col-canvas` | #EDF1F5 | Seitengrund | 12.3:1 |
| `--col-canvas2` | #E4EAF0 | Footer, vertiefte Fläche | 11.5:1 |
| `--col-sheet50` | #F3F9FD | hellstes Blatt, Hover | 13.1:1 |
| `--col-sheet100` | #DCEFFA | Badges, Icon-Kreise, Hinweisbox | 11.8:1 |
| `--col-sheet200` | #C4E4F6 |  | 10.5:1 |
| `--col-sheet300` | #9BD3F1 | Linien, Akzente auf Dunkel | 8.6:1 |
| `--col-sheet400` | #5FBBEB | Logo-Blau, Verlaufsstart | 6.5:1 |
| `--col-sheet500` | #2FA8E8 | leuchtender Verlauf | 5.2:1 |
| `--col-azure600` | #0B6BB0 | Primärfarbe: Aktionen, Links | 5.6:1 |
| `--col-azure700` | #084F85 | Hover, Subnav-Tafel | 8.5:1 |
| `--col-deep800` | #0A4173 | Dunkel-Verlauf Ende | 10.4:1 |
| `--col-deep900` | #083253 | Text auf Verläufen | 13.2:1 |
| `--col-navy900` | #0B2E4C | Textfarbe (kein Schwarz) | 13.9:1 |
| `--col-navysoft` | #3E5D79 | gedämpfter Text (Altwert) | 6.9:1 |
| `--col-ink` | #06101A | tiefes Schwarz, gedämpfter Text | 19.1:1 |
| `--col-white` | #FFFFFF |  | 13.9:1 |
| `--col-black` | #000000 |  | 21.0:1 |

### 2.2 Statusfarben

Nur für Infobox und Explain-Box. Je Familie 13 Stufen (050 bis 975). Semantische Zuordnung: `--state-success` = mint700 (Fläche mint500), `--state-warning` = amber700 (amber500), `--state-info` = cyan700 (cyan500), `--state-critical` = crimson700 (crimson500).

| Familie | 050 | 500 | 700 | 975 |
|---|---|---|---|---|
| amber | #FFF5E9 | #C58000 | #865600 | #100400 |
| cyan | #E9FAFF | #00A2BD | #006E81 | #00090E |
| mint | #E2FFEF | #00AB75 | #00744E | #000B04 |
| crimson | #FFF4F3 | #E85C58 | #AA2F30 | #190000 |

Alle 13 Stufen aus `tokens/_primitives.scss` (Token-Name `--col-{familie}{stufe}`, z. B. `--col-mint700`):

| Stufe | amber | cyan | mint | crimson |
|---|---|---|---|---|
| 050 | #FFF5E9 | #E9FAFF | #E2FFEF | #FFF4F3 |
| 100 | #FFE7CA | #C9F4FF | #B3FFD9 | #FFE4E1 |
| 200 | #FFCE91 | #88E8FF | #90EFC1 | #FFC8C3 |
| 300 | #F6AF4D | #47D3F1 | #6CD8A7 | #FFA39B |
| 400 | #E29513 | #00BBDA | #45C28D | #FD7A73 |
| 500 | #C58000 | #00A2BD | #00AB75 | #E85C58 |
| 600 | #A76C00 | #0089A0 | #009163 | #CD4442 |
| 700 | #865600 | #006E81 | #00744E | #AA2F30 |
| 800 | #643F00 | #005160 | #005639 | #83191C |
| 850 | #4C2E00 | #003D48 | #004129 | #68070F |
| 900 | #331D00 | #002831 | #002B1A | #4A0004 |
| 950 | #1C0D00 | #00141A | #00160B | #2A0001 |
| 975 | #100400 | #00090E | #000B04 | #190000 |

Die Flächen-Tokens heißen `--state-success-surface`, `--state-warning-surface`, `--state-info-surface` und `--state-critical-surface`.

### 2.3 Semantische Rollen in beiden Themen

Gemessen am Code in `tokens/_semantic.scss`. Primitive, die im Nacht-Thema umbelegt werden, sind die Flächen-Primitive (canvas, canvas2, sheet50/100/200). Akzent- und Verlaufsfarben (sheet300 bis 500, azure, deep, navy900, white) bleiben in beiden Themen gleich.

| Rolle | Papier (hell) | Nacht (dunkel) |
|---|---|---|
| `--surface-base` | #EDF1F5 | #0B1722 |
| `--surface-raised / --surface-sunken` | #E4EAF0 | #08121B |
| `--surface-card` | #FFFFFF | #102131 |
| `--col-sheet50` | #F3F9FD | #12263A |
| `--col-sheet100` | #DCEFFA | #16304A |
| `--col-sheet200` | #C4E4F6 | #1D3F5E |
| `--text-strong` | #0B2E4C | #F1F6FA |
| `--text-default` | #0B2E4C | #E1EBF3 |
| `--text-muted` | #06101A | #DCE8F1 |
| `--text-ink` | #06101A | #FFFFFF |
| `--text-accent` | #0B6BB0 | #7CCBF3 |
| `--text-accent-hover` | #084F85 | #B4E0F8 |
| `--border-hairline` | Navy 12 % | Weiß 16 % |
| `--edge-highlight` | Weiß 80 % | Weiß 14 % |
| `--shadow-rgb` | 10 65 115 | 0 0 0 |
| `--material-tint` | #F3F9FD | #12263A |
| `--stufe-3-von` | sheet200 | sheet300 |

> **Regel:** Text und Flächen immer über `--text-*` und `--surface-*`, Akzenttext über `--text-accent`. Nie `--col-navy900`, `--col-white` oder `--col-azure600` als Text- oder Kartenfarbe, sonst bricht der Dark Mode.

### 2.4 Verläufe (Signatur)

| Verlauf | Werte | Einsatz |
|---|---|---|
| Einband | 90°, Sheet 400 → Azure 600, 7 px hoch | Oberkante der Karten |
| Logo-Icon | diagonal, Sheet 400 → Azure 600 | Icon, Favicon |
| Leuchtendes Blatt | Sheet 500 → Azure 600 | InfoBox / CTA |
| Treppe | 165°, je Stufe ein Sheet-Ton zum nächsten (50→100 bis 400→500) | Chart-Boxen |
| Zweites Blatt | Sheet 200 → Sheet 300 | Zettel dunkel |

#### Akzent-Tokens --accent-*

`tokens/_pillars.scss` stellt eine Akzentleiter bereit. Der Mechanismus `data-pillar` (marketing, ki, design, webentwicklung, weboptimierung) bleibt erhalten, liefert aber für alle fünf Bereiche dieselben Werte: Papier kennt keine Themenfarben.

| Token | zeigt auf |
|---|---|
| `--accent-100` | `--col-sheet100` |
| `--accent-300` | `--col-sheet300` |
| `--accent-400` | `--col-sheet400` |
| `--accent-500` | `--col-sheet500` |
| `--accent-700` | `--col-azure700` |
| `--accent-900` | `--col-deep900` |
| `--accent-text` | `--text-accent` |

### 2.5 Kompatibilitäts-Aliase --c-*

Die Slugs stehen als Feldwerte in der Datenbank (Farbauswahl für Buttons, Infoboxen, Boxen). Die Namen dürfen nie geändert werden. Papier kennt kein Messing, deshalb zeigt `--c-messing` ersatzweise auf Azure.

| Alias | zeigt auf | Wert |
|---|---|---|
| `--c-tinte` | `--col-navy900` | #0B2E4C |
| `--c-blau` | `--col-azure600` | #0B6BB0 |
| `--c-blau-tief` | `--col-azure700` | #084F85 |
| `--c-logo-blau` | `--col-sheet400` | #5FBBEB |
| `--c-logo-blau-hell` | `--col-sheet300` | #9BD3F1 |
| `--c-eis` | `--col-sheet50` | #F3F9FD |
| `--c-porzellan` | `--col-canvas` | #EDF1F5 |
| `--c-messing` | `--col-azure600` | #0B6BB0 |
| `--c-messing-hell` | `--col-sheet400` | #5FBBEB |
| `--c-text` | `--col-navysoft` | #3E5D79 |
| `--c-text-hell` | `--col-sheet100` | #DCEFFA |
| `--c-linie` | `--col-sheet100` | #DCEFFA |
| `--c-weiss` | `--col-white` | #FFFFFF |
| `--c-tinte-mitte` | `--col-deep900` | #083253 |
| `--c-tinte-hell` | `--col-deep800` | #0A4173 |
| `--c-marker-dunkel` | `--col-sheet300` | #9BD3F1 |

### 2.6 Kontraste (gerechnet)

Berechnet nach WCAG 2.x (relative Luminanz). Text braucht 4,5:1, große Schrift und Grafik 3:1.

| Kombination | Vordergrund | Hintergrund | Verhältnis | Urteil |
|---|---|---|---|---|
| Text Navy 900 auf Seitengrund Canvas | #0B2E4C | #EDF1F5 | 12.26:1 | besteht |
| Text Navy 900 auf Weiß | #0B2E4C | #FFFFFF | 13.91:1 | besteht |
| Text Ink (muted) auf Weiß | #06101A | #FFFFFF | 19.15:1 | besteht |
| Navysoft (Altwert) auf Weiß | #3E5D79 | #FFFFFF | 6.89:1 | besteht |
| Akzent Azure 600 auf Weiß | #0B6BB0 | #FFFFFF | 5.61:1 | besteht |
| Akzent Azure 600 auf Canvas | #0B6BB0 | #EDF1F5 | 4.94:1 | besteht |
| Akzent Azure 600 auf Sheet 100 | #0B6BB0 | #DCEFFA | 4.75:1 | besteht |
| Weiß auf Azure 600 (Primärbutton) | #FFFFFF | #0B6BB0 | 5.61:1 | besteht |
| Weiß auf Azure 700 (Subnav) | #FFFFFF | #084F85 | 8.51:1 | besteht |
| Nacht: Text strong auf Canvas | #F1F6FA | #0B1722 | 16.64:1 | besteht |
| Nacht: Text muted auf Canvas | #DCE8F1 | #0B1722 | 14.53:1 | besteht |
| Nacht: Akzent auf Canvas | #7CCBF3 | #0B1722 | 10.08:1 | besteht |
| Nacht: Text auf Karte | #E1EBF3 | #102131 | 13.54:1 | besteht |
| Sheet 400 auf Canvas (nicht für Text!) | #5FBBEB | #EDF1F5 | 1.89:1 | durchgefallen |

> **Merke:** Sheet 400 (`#5FBBEB`) auf Canvas erreicht nur 1,88:1 und darf nie für Text oder bedeutungstragende Zahlen dienen. Die Guides-Nummern sind deshalb Azure 600. Das Skript `scripts/kontrast-pruefung.py` prüft neue Kombinationen.

### 2.7 Logo

| Element | Farbe | Hex |
|---|---|---|
| Icon-Verlauf Start (oben links) | Sheet 400 | #5FBBEB |
| Icon-Verlauf Ende (unten rechts) | Azure 600 | #0B6BB0 |
| Wortmarke „DIGITAL“ (Outfit 600) und „Herrmann“ (Outfit 200) | Navy 900 | #0B2E4C |

Das Icon ist ein abgerundetes Quadrat (Eckenradius 16 von 52) mit diagonalem Verlauf. Dateien: `docs/logo/digitalherrmann-logo.svg` (Wortmarke mit Icon, Text in Pfade umgewandelt), `digitalherrmann-icon.svg`, `digitalherrmann-favicon.svg`. Auf der Website liegen die Logos unter `frontend/public/ci/`. Alle Farbwerte als Liste: `docs/farbwerte.md`.


---
Zurück: [[01 Prinzipien und Architektur]] · [[Design-System]] · Weiter: [[03 Typografie]]
