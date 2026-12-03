---
typ: prozess
bereich: wissen
status: offen
stand: 2026-12-03
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - import
  - prozess
---

# Import des Claude-Datenexports
1. claude.ai → Einstellungen → Datenschutz → „Daten exportieren“ (nur Web/Desktop; Download-Link per E-Mail). Der Export enthält Chats und Nutzerdaten, aber nicht den Inhalt hochgeladener Dateien.
2. ZIP nach `raw/claude-export/` legen und dort entpacken (nicht ändern). Der Ordner steht in der `.gitignore` und wird nicht ins GitHub-Repo übertragen.
3. Die Rohdaten bleiben in `raw/`. Inhalte werden von dort in die Fachnotizen unter `wiki/` verdichtet, nicht als Einzelchats kopiert.
4. Chats nach Projekt zuordnen, Kerninhalte in Fachnotizen verdichten, Konflikte in [[Offene Fragen und Konflikte]] eintragen.
5. Zugangsdaten und Secrets in Chats nicht übernehmen.
Projekt-Wissensdateien (Uploads) separat sichern: siehe [[Claude-Projekte Quellen]].
