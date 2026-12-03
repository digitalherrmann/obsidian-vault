---
ds: ligasano
typ: "befund"
prioritaet: "mittel"
rang: 2
status: "offen"
nr: 6
---
`headline-base` setzt `font-weight: 500 !important`; das `font-weight: 600` für H1 in `styles_lm_us` greift deshalb nicht.

**Vorschlag:** `!important` im Mixin entfernen oder im US-Theme gezielt überschreiben.
