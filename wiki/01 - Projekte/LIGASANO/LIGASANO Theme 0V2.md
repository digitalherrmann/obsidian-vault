---
typ: projekt
projekt: LIGASANO Theme 0V2
kategorie: webentwicklung
framework: SCSS (scssphp)
status: aktiv
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - scss
  - contao
  - ligasano
  - projekt
---

# Theme 0V2 (SCSS)

- Pfad `files/ligasano-theme/styles/0V2/`, Einstieg `LM-0V2.scss`
- Drei Ebenen: `token/_*-primitiv.scss` → `base/` (semantisch, Custom Properties) → `components/` (nur `var(--…)`)
- **Nur `@import`**, kein `@use/@forward` (scssphp, kein CLI)
- Farben: `g` Grau, `p` Primär/Teal (Brand `#14988a`), `o` Orange (Akzent `#ef7d1a`); Schriften Frutiger LT Std, Segoe Print, Ligamed Hand
- Frame-System: Maps `$frame-colors`, `$frame-padding`, Mixin `frame($color, $type)`; Reihenfolge der Imports beachten ([[Fehlerlösung SCSS Undefined mixin frame]])
- Komponenten: `.centered-hero-big`, `.tagline-video`, `.ce-text-grau/-gruen/-brand`, `.ce-shadow`, RSCE `rsce_tao_boxes` (Klasse `boxen-link`)
- TAO-Buttonklassen: `button` + `-secondary/-tertiary/-quaternary`, `-single`, `-small`
Gehört zu [[LIGASANO Website]]; allgemeine Regeln: [[SCSS-Konventionen]].
