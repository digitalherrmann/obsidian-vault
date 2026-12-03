---
system: papier
typ: kapitel
nummer: 5
thema: Bewegung, Material, Linien
tags:
- design-system
- papier
---

# Kapitel 5 · Bewegung, Material, Linien

### 5.1 Dauern und Kurven

| Token | Wert | Einsatz |
|---|---|---|
| `--dur-instant` | 120 ms | Druckzustand, Mikro-Feedback |
| `--dur-fast` | 200 ms | Hover, Farbwechsel |
| `--dur-base` | 320 ms | Standard-Übergang (`--uebergang` = 320 ms + ease-out) |
| `--dur-slow` | 560 ms | Balken wachsen, größere Bewegungen |
| `--dur-hero` | 900 ms | die beiden orchestrierten Lade-Momente |
| `--ease-out` | cubic-bezier(0.2, 0, 0, 1) | Standard |
| `--ease-in-out` | cubic-bezier(0.65, 0, 0.35, 1) | symmetrische Bewegung |
| `--ease-soft` | cubic-bezier(0.34, 1.26, 0.64, 1) | leichtes Überschwingen |

### 5.2 Federn (Apple: smooth, snappy, bouncy)

Federn sind `linear()`-Kurven. Sie beschreiben nur den Weg, die Dauer liefert `--dur-spring-*`. Einsatz ausschließlich für `transform` und Größe, nie für Opacity oder Farbe (Überschwingen). Fallback ohne `linear()`: `--ease-out` bzw. `--ease-soft`. Eingesetzt bei Anhebung und Neigung von Buttons und Karten (`--ease-spring-snappy`).

| Token | Dauer |
|---|---|
| `--dur-spring-smooth` (Kurve `--ease-spring-smooth`, Fallback `--ease-out`) | 500 ms |
| `--dur-spring-snappy` (Kurve `--ease-spring-snappy`, Fallback `--ease-soft`) | 450 ms |
| `--dur-spring-bouncy` (Kurve `--ease-spring-bouncy`, Fallback `--ease-soft`) | 650 ms |

> **Regeln:** Mixin `motion-safe`: jede Bewegung nur unter `prefers-reduced-motion: no-preference`. Hover nur bei `(hover: hover) and (pointer: fine)`. Weitere Bausteine: Header-Schrumpf scroll-gekoppelt ohne JavaScript, `view-transition-name: page-title`.

### 5.3 Material (Glas)

Karten und Blätter bleiben matt. Material gibt es nur für Flächen, die über Inhalt schweben. Aufruf: `@include t.material('thin' | 'regular' | 'thick')`.

| Stufe | Token (Mischanteil) | Blur | Einsatz |
|---|---|---|---|
| thin | `--material-thin` 90 % | 12 px | Header |
| regular | `--material-regular` 99 % | 20 px | Mega-Menü, Dropdown |
| thick | `--material-thick` 99 % | 28 px | Overlays (noch nicht eingesetzt) |

Die Blur-Werte stehen als `--material-blur-thin`, `--material-blur-regular` und `--material-blur-thick` bereit. Tint ist `--material-tint` (Sheet 50, wechselt mit dem Thema), dazu `saturate(170%)`. Das Mega-Menü liegt im Header, der selbst `backdrop-filter` hat. Verschachtelter Blur greift nicht, deshalb ist „regular“ fast deckend. **Rückfälle im Mixin:** kein `backdrop-filter` → deckend (`--surface-raised`); `prefers-reduced-transparency: reduce` und `prefers-contrast: more` → deckend ohne Blur; `forced-colors` → `Canvas`.

### 5.4 Linienarten

Tokens `--linienart-solid`, `--linienart-dotted`, `--linienart-dashed`, `--linienart-double`, `--linienart-groove`, `--linienart-ridge`, `--linienart-inset`, `--linienart-outset`, `--linienart-none`, `--linienart-hidden`, dieselben Namen wie im CMS-Feld (`backend/lib/linienarten.js`). Utilities: `.linienart-*`.

### 5.5 Utilities

| Klasse | Zweck |
|---|---|
| `.visually-hidden` | nur für Screenreader sichtbar |
| `.col-*` | Textfarbe je Primitiv und Statusstufe |
| `.h1 … .h6`, `.ce-h1 … .ce-h6` | Überschrifts-Optik unabhängig vom HTML-Tag |
| `.fw-100 … .fw-900` | Schriftgewicht |
| `.container`, `.prose`, `.lead` | Breite, Lesetext, Einleitung |
| `.skip-link`, `.mit-sidebar` | Barrierefreiheit, Layout mit Sidebar |


---
Zurück: [[04 Abstände, Raster, Form]] · [[Design-System]] · Weiter: [[06 Komponenten]]
