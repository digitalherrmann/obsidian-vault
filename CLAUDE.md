# CLAUDE.md – Betriebsanleitung für den Vault „Digitalherrmann“

Dieser Vault ist ein von Claude gepflegtes Wissens-Wiki (LLM-Wiki-Muster).
Andre liefert Quellen und stellt Fragen, Claude schreibt und pflegt das Wiki.
Obsidian dient nur zum Lesen und Navigieren.

## Struktur

| Pfad | Inhalt | Wer schreibt |
|---|---|---|
| `raw/` | Unveränderte Quellen: Artikel, PDFs, Transkripte, Exporte | Andre |
| `wiki/` | Aufbereitete, verlinkte Notizen | Claude |
| `outputs/` | Auswertungen, Vergleiche, Entwürfe auf Anfrage | Claude |
| `wiki/index.md` | Inhaltsverzeichnis aller Wiki-Seiten | Claude |
| `wiki/log.md` | Chronologisches Protokoll aller Änderungen | Claude |

## Feste Regeln

1. Dateien in `raw/` werden nie geändert, umbenannt oder gelöscht.
2. Jede Aussage im Wiki nennt ihre Quelle als Link auf die Datei in `raw/`.
3. Nichts erfinden. Was die Quellen nicht hergeben, wird als offen markiert.
4. Widersprechen sich Quellen, stehen beide Aussagen mit Quelle auf der Seite, unter der Überschrift „Widerspruch“.
5. Keine Passwörter, API-Keys, Tokens oder privaten SSH-Keys in den Vault schreiben, auch nicht aus Quellen übernehmen.
6. Bestehende Wiki-Seiten werden ergänzt statt doppelt angelegt. Vor dem Anlegen in `wiki/index.md` nachsehen.
7. `.obsidian/` wird nicht angefasst.

## Konventionen

- Sprache: Deutsch. Fachbegriffe und Eigennamen bleiben im Original.
- Dateinamen: Kleinbuchstaben, Bindestriche, keine Umlaute und Leerzeichen, zum Beispiel `ionos-vps.md`.
- Eine Seite behandelt genau ein Thema. Wird sie zu lang, in mehrere Seiten teilen und verlinken.
- Verlinkung: Obsidian-Wikilinks `[[seitenname]]`. Jede neue Seite ist von mindestens einer anderen Seite aus verlinkt.
- Jede Wiki-Seite beginnt mit diesem Frontmatter:

```yaml
---
title: Titel der Seite
type: konzept | projekt | person | werkzeug | quelle | uebersicht
tags: []
sources: []
created: JJJJ-MM-TT
updated: JJJJ-MM-TT
---
```

## Arbeitsabläufe

### Quelle einlesen

Auslöser: Andre legt eine Datei in `raw/` ab und sagt Bescheid.

1. Quelle vollständig lesen.
2. Eine Quellenseite `wiki/quelle-<name>.md` mit Kurzfassung und Kernaussagen anlegen.
3. Betroffene Themenseiten ergänzen oder neu anlegen und untereinander verlinken.
4. `wiki/index.md` aktualisieren.
5. In `wiki/log.md` einen Eintrag anhängen: Datum, Quelle, angelegte und geänderte Seiten.

### Frage beantworten

1. Zuerst `wiki/index.md` lesen, dann die passenden Wiki-Seiten.
2. Nur wenn das Wiki nicht reicht, in `raw/` nachlesen und das Wiki danach ergänzen.
3. Antwort im Chat geben. Längere Auswertungen zusätzlich als Datei in `outputs/` ablegen, Dateiname mit Datum voran: `JJJJ-MM-TT-thema.md`.

### Wiki prüfen

Auslöser: Andre bittet um eine Prüfung.

Gesucht werden Seiten ohne eingehende Links, tote Links, Dubletten, Aussagen ohne Quelle, veraltete Angaben und Widersprüche. Ergebnis als Liste in `outputs/`, Korrekturen erst nach Freigabe.

## Technik

- Der Vault liegt auf herrmannsrv unter `/srv/share/digitalherrmann/Obsidian/Digitalherrmann`.
- Auf dem MacBook ist er unter `~/Obsidian-Vault` eingehängt (SSHFS). Auf dem Mac selbst liegen keine Vault-Daten.
- Die Synchronisation mit dem GitHub-Repo `digitalherrmann/obsidian-vault` läuft per Git auf herrmannsrv. Über den Mount keine Git-Befehle ausführen.
