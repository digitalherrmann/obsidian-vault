---
ds: ligasano
typ: "komponente"
gruppe: "Bedienelemente"
theme: "HUM"
klassen: ".btn .btn--full|outline|open .btn--green|orange|grey|white"
quelle: "components/ui-elements/_buttons.scss"
---
*Bedienelemente · Theme HUM*

Klassen: `.btn .btn--full|outline|open .btn--green|orange|grey|white`

Drei Typen mal vier Farben. Kurzform: `.btn-full-green`, `.btn-outline-orange` usw. Jedes Button-Element ohne Klasse wird **full green**.

| Farbe | Fläche (full) | Hover | Text |
|---|---|---|---|
| green | `#14988a` | `#0f7469` | `#ffffff` |
| orange | `#ef7d1a` | `#d2690f` | `#ffffff` |
| grey | `#e5e8ea` | `#ced4d8` | `#3a3f42` |
| white | `#ffffff` | `#ebebeb` | `#666c73` |

- **Basis:** `inline-flex`, Mindesthöhe 2.4em, Padding .6em 1.2em, Radius 9.6px, 14px / 600, Zeilenhöhe 1.25, Rand 1.6px, `nowrap`, Außenabstand .4em rechts/unten, Übergang .2s.
- **outline:** weißer Grund (white: transparent, für dunkle Flächen), Rand in der Farbe, beim Hover gefüllt. Outline-green hat dunklen Text (`#3a3f42`) mit grünem Rand.
- **open:** ohne Fläche und Rand, Gewicht 400, Pfeil nach dem Text, der beim Hover .2em nach rechts rückt.
- **Zustände:** `:focus-visible` wie Hover; `:disabled` / `.is-disabled` mit Deckkraft .5.
- **Modifikatoren:** `.btn-block` (volle Breite), `.btn-center`, `.btn-modal` (full orange).
- Alle Maße sind als `--btn-*` Custom Properties verfügbar.

Quelle: `components/ui-elements/_buttons.scss`
