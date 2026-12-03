---
ds: ligasano
typ: "komponente"
gruppe: "Formulare"
theme: "HUM"
klassen: ".formbody .widget .f-25 … .f-100 .f-rest .w-shadow .f-title"
quelle: "components/ui-elements/_forms.scss"
---
*Formulare · Theme HUM*

Klassen: `.formbody .widget .f-25 … .f-100 .f-rest .w-shadow .f-title`

- **Raster:** Flex mit Gap .75rem, Breiten `.f-25 / 33 / 50 / 66 / 75 / 100 / rest`, unter 640px alles 100 %.
- **Abstand unten:** `.mb-10 / 25 / 50 / 75 / 100`.
- **Feld mit `.w-shadow`:** weiß, Radius .25rem, Schatten `0 2px 8px rgba(0,0,0,.15), 0 1px 3px rgba(0,0,0,.12)`, Padding .75rem 1rem, ohne Rand.
- **Select:** Grund helles Teal (`lighten(p-050, 5%)`).
- **Gruppentitel `.f-title`:** 1rem / 600, Linie unten `rgba(0,0,0,.08)`.
- **Checkbox/Radio:** weißes Fieldset mit Schatten, 1rem-Kästchen, Optionen inline; Spalten `.col-25 … .col-100`; `.no-frame` ohne Rahmen.
- **Absenden:** im `.formbody` standardmäßig **full orange** (IFU-Formular: grün).

Quelle: `components/ui-elements/_forms.scss`
