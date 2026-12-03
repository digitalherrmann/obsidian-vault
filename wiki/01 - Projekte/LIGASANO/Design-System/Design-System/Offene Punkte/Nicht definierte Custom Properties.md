---
ds: ligasano
typ: "befund"
prioritaet: "mittel"
rang: 2
status: "offen"
nr: 4
---
`--space-xs`, `--space-xxs`, `--space-1`, `--radius-xxs`, `--card-pad`, `--text-p-600` werden ohne Fallback genutzt, aber in den Theme-SCSS nicht definiert. Die Deklarationen wirken nur, wenn sie von außen kommen.

**Vorschlag:** Definieren oder auf vorhandene Tokens umstellen (`--padding-*`, `--radius-2`, `--col-p-600`).

[[col-p-600]] · [[radius-2]]
