---
typ: wissen
kategorie: webentwicklung
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - scss
  - wissen
---

# SCSS-Konventionen
- Trennzeilen 60 Zeichen; Dateikopf `// dateiname` + `// ----…----`; alle Kommentare ab Spalte 1
- Astro/Next.js: `@use/@forward`, kein `@import`; Layer: Design-Tokens → Base → Layout → Components
- Tokens: primitiv → semantisch → CSS-Variable → Komponente; keine Hex-Werte, keine Magic Numbers, keine `<style>`-Blöcke in `.astro`
- **Ausnahme Contao/LIGASANO:** nur `@import` (scssphp) → [[LIGASANO Theme 0V2]]
- Button-System: drei Typen (Full, Outline, Open) in Grün/Orange/Grau, Basisklasse `.btn`, BEM-Modifier, Pfeil-Icon beim Open-Button
