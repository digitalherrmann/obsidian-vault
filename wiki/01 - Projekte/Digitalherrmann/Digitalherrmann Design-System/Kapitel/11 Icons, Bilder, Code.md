---
system: papier
typ: kapitel
nummer: 11
thema: Icons, Bilder, Code
tags:
- design-system
- papier
---

# Kapitel 11 · Icons, Bilder, Code

### 11.1 Icon-Inventar (71 Icons)

`<Icon name="…" size={20} />` lädt `/icons/lucide.svg#name`. Neue Icons werden im Sprite `frontend/public/icons/lucide.svg` ergänzt. Pfeile sind immer Icons, nie Textzeichen.

`accessibility`, `activity`, `alert-triangle`, `award`, `bar-chart`, `bot`, `briefcase`, `calendar`, `check-circle`, `check-square`, `code`, `compass`, `component`, `cpu`, `database`, `eye`, `file-edit`, `file-text`, `flame`, `folder`, `form-input`, `git-branch`, `git-compare`, `git-merge`, `globe`, `grid`, `keyboard`, `layers`, `layout`, `layout-dashboard`, `layout-grid`, `layout-template`, `library`, `link`, `mail`, `map`, `map-pin`, `message-circle`, `monitor`, `mouse-pointer`, `package`, `palette`, `pen-tool`, `play`, `rocket`, `scale`, `search`, `server`, `settings`, `shield`, `sparkles`, `target`, `terminal`, `tool`, `trending-up`, `type`, `user`, `users`, `workflow`, `wrench`, `zap`, `menu`, `x`, `sun`, `moon`, `arrow-right`, `chevron-down`, `lightbulb`, `info`, `copy`, `check`

### 11.2 Bilder

`ImageWidget.astro` und `@apostrophecms/apostrophe-astro/lib/attachment.js`: Kein festes Seitenverhältnis, `aspect-ratio` kommt aus den Originalmaßen (`getWidth` / `getHeight`), `srcset` aus `getAttachmentSrcset`, der Fokuspunkt aus `getFocalPoint` als `object-position`. Layout-Verschiebung wird über Breite und Höhe verhindert. Feste Verhältnisse (z. B. Hero) legen die Komponenten per CSS fest. KI-Bilder tragen die Kennzeichnung (Abschnitt 6.2).

### 11.3 Registries und Hilfsfunktionen

| Datei | Zweck |
|---|---|
| `frontend/src/templates/index.js` | Seitentyp-Name → Astro-Komponente. |
| `frontend/src/widgets/index.js` | Widget-Name → Astro-Komponente. Schlüssel muss exakt dem Backend-Modulnamen entsprechen, sonst fällt es still auf einen Standard-Renderer zurück. |
| `frontend/src/utils/link.js` | `getLinkPath(link)` löst Seite, Datei oder URL auf. `opensInNewTab(linkTarget)`. |
| `backend/lib/link.js` | Kanonisches Link-Feldset. Feldnamen unveränderlich. |
| `backend/lib/area.js` | Exportiert `basicConfig`, `fullConfig`, `fullConfigExpandedGroups`. |
| `frontend/src/widgets/players.ts` | Client-JS für Widgets (Web-Components). Nie als Inline-Script in `.astro`. Lädt derzeit `VideoWidget`, `Lightbox`, `SiteChrome`, `FormWidget` und `ContentAccordionWidget`. |

### 11.4 Quellenverzeichnis

| Pfad | Inhalt |
|---|---|
| `frontend/src/styles/tokens/` | Primitive, Semantik (beide Themen), Typografie, Abstände, Elevation, Bewegung, Material, Linienarten, Pillars |
| `frontend/src/styles/base/` | Reset, Fonts, Typografie, Formulare |
| `frontend/src/styles/layout/` | Header, Footer, Main, Container, Sidebar, Pillar- und Artikel-Seite |
| `frontend/src/styles/components/` | Alle Komponenten (u. a. `_section.scss` mit 1352 Zeilen) |
| `frontend/src/styles/utilities/` | a11y, Farben, Linienarten, Motion, Schriftgewichte, Überschriften |
| `frontend/src/widgets/`, `backend/modules/*-widget/` | Widgets in Frontend und Backend |
| `frontend/src/templates/` | Seitentyp-Templates |
| `docs/design-system-claude-design.md` | Textliche Grundlage (Stand 28.10.2026) |
| `docs/design/`, `docs/page-design/` | Referenzen und Entwürfe der Seiten |


---
Zurück: [[10 Barrierefreiheit und Qualität]] · [[Design-System]] · Weiter: [[12 Offene Punkte und Abweichungen]]
