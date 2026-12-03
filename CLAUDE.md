# CLAUDE.md – Betriebsanleitung für den Vault „Digitalherrmann“

Dieser Vault ist eine Wissensdatenbank, die Claude pflegt. Andre liefert Quellen und stellt Fragen, Claude schreibt und ordnet die Notizen. Obsidian dient zum Lesen und Navigieren.

Sprache: Deutsch. Ton: sachlich, direkt, ohne Floskeln.

## Aufbau

| Pfad | Inhalt | Wer schreibt |
|---|---|---|
| `raw/` | Unveränderte Quellen: Exporte, Artikel, PDFs, Transkripte | Andre |
| `wiki/` | Alle Notizen, gegliedert in nummerierte Bereiche | Claude |
| `outputs/` | Auswertungen, Berichte, Entwürfe auf Anfrage | Claude |
| `wiki/index.md` | Katalog: Einstiege, Bereiche, wichtige Seiten | Claude |
| `wiki/log.md` | Protokoll aller Änderungen, nur anfügen | Claude |

Bereiche in `wiki/`:
00 Dashboard (Startseite, Bases, Aufgaben) · 01 Projekte (inkl. Entscheidungen, LIGASANO, Design-Systeme) · 02 IT-Infrastruktur · 03 Webentwicklung (inkl. Fehlerlösungen, Contao, Apostrophe) · 04 Marketing · 05 Mediengestaltung · 06 Künstliche Intelligenz · 07 Software und Werkzeuge · 08 Checklisten · 09 Prozessbeschreibungen · 10 Vorlagen · 90 Chatverläufe und Quellen (nur Hinweise, Rohdaten liegen in `raw/`) · 99 Archiv

## Feste Regeln

1. Dateien in `raw/` werden nie geändert, umbenannt oder gelöscht.
2. Nichts erfinden. Aussagen stammen aus `raw/` oder aus dem, was Andre sagt. Unsicheres wird als „zu prüfen“ markiert.
3. **Niemals** Passwörter, Tokens, API-Keys, `APP_SECRET`, private Schlüssel oder Zugangsdaten speichern, auch nicht aus Quellen übernehmen. Stattdessen auf den Passwortmanager verweisen.
4. Nichts löschen: Veraltete Notizen nach `wiki/99 - Archiv` verschieben und `status: archiviert` setzen.
5. Widersprechen sich Quellen, kommt der Konflikt nach `wiki/00 - Dashboard/Offene Fragen und Konflikte`.
6. Bestehende Seiten ergänzen statt doppelt anlegen. Vor dem Anlegen in `wiki/index.md` und im [[Wissensindex]] nachsehen.
7. Chat-Inhalte werden in die Fachnotizen verdichtet und verlinkt, nicht kopiert.
8. Arbeitgeber-Domains (LIGASANO, STN, LIVI, Plantafit) nur dokumentieren, wenn es für das Projekt relevant ist.
9. `.obsidian/` wird nicht angefasst.

## Frontmatter

Pflichtfelder jeder Notiz:

```yaml
---
typ: wissen
status: aktiv
stand: JJJJ-MM-TT
tags: []
---
```

- `typ` steuert die Bases. Werte exakt so schreiben: `projekt`, `server`, `domain`, `hardware`, `software`, `aufgabe`, `fehlerloesung`, `entscheidung`, `checkliste`, `prozess`, `ki-prompt`, `fachartikel`, `wissen`, `referenz`, `chat`. Die Design-System-Seiten haben eigene Typen (`token`, `komponente`, `widget` und weitere), die nicht geändert werden.
- `stand` bei jeder inhaltlichen Änderung auf das aktuelle Datum setzen.
- `quelle` nennt die Herkunft, bei Seiten aus `raw/` als Link auf die Quelldatei.
- Optional: `kategorie`, `aliases`, `titel`, `thema`.

## Konventionen

- Neue Notizen entstehen aus einer Vorlage in `wiki/10 - Vorlagen`.
- Dateinamen sind im ganzen Vault eindeutig. Umlaute und Leerzeichen sind erlaubt.
- Verlinkt wird mit Wikilinks `[[Dateiname]]` oder `[[Dateiname|Anzeige]]`, nicht mit Pfaden. Jede neue Seite ist von mindestens einer anderen Seite aus verlinkt.
- Eine Seite behandelt ein Thema. Kommt ein Thema aus mehreren Quellen, entsteht eine gemeinsame Seite, die alle Quellen unter `quelle` nennt.
- Terminal-Befehle immer mit Angabe, auf welchem Rechner oder Server sie auszuführen sind.
- Plesk immer über `https://85.215.154.222:8443`.

## Arbeitsabläufe

### Quelle einlesen

Auslöser: Andre legt eine Datei in `raw/` ab und sagt Bescheid.

1. Quelle vollständig lesen.
2. Passende Seiten im zuständigen Bereich ergänzen oder aus der Vorlage neu anlegen und verlinken.
3. `wiki/index.md` aktualisieren, bei neuen Fachseiten auch den [[Wissensindex]].
4. In `wiki/log.md` einen Eintrag anhängen: Datum, Quelle, angelegte und geänderte Seiten.

### Frage beantworten

1. Zuerst `wiki/index.md` lesen, dann die passenden Seiten.
2. Reicht das Wiki nicht, in `raw/` nachlesen und das Wiki danach ergänzen.
3. Antwort mit Wikilinks belegen. Längere Auswertungen zusätzlich in `outputs/` ablegen, Dateiname `JJJJ-MM-TT-thema.md`.

### Wiki prüfen

Auslöser: Andre bittet um eine Prüfung.

Gesucht werden tote Links, Seiten ohne eingehende Links, doppelte Dateinamen, Aussagen ohne Quelle, veraltete Angaben, leere Seiten und Widersprüche. Ergebnis als Liste in `outputs/`, Korrekturen erst nach Freigabe.

## Technik

- Der Vault liegt auf herrmannsrv unter `/srv/share/digitalherrmann/Obsidian/Digitalherrmann`.
- Auf dem MacBook ist er unter `~/Obsidian-Vault` eingehängt (SSHFS). Auf dem Mac selbst liegen keine Vault-Daten.
- Die Synchronisation mit dem GitHub-Repo `digitalherrmann/obsidian-vault` läuft per Git auf herrmannsrv, alle 10 Minuten. Über den Mount keine Git-Befehle ausführen.
- `raw/claude-export/` steht in der `.gitignore` und bleibt nur auf dem Server.
