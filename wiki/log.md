---
titel: Log
typ: referenz
status: aktiv
stand: 2026-12-03
tags:
  - uebersicht
---

# Log

Chronologisches Protokoll aller Änderungen am Wiki. Neue Einträge unten anfügen, Format: `## [JJJJ-MM-TT] art | Titel`

## [2026-11-28] aufbau | Erster Vault in der Struktur 00–10/90/99

- Aufgebaut aus dem Claude-Gedächtnis (Projekte und Chats), nicht gegen Live-Systeme geprüft.

## [2026-12-03] aufbau | Neue Vault-Struktur

- Vault-Struktur angelegt: `raw/`, `wiki/`, `outputs/`, `CLAUDE.md`, `wiki/index.md`, `wiki/log.md`.

## [2026-12-03] ingest | Erstimport aus dem dh-info-Wiki

- Quelle: Live-Datenbank, nur lesend, abgelegt unter `raw/dh-wiki-2026-12-03/`
- 4 Bücher, 15 Seiten, 7 frühere Versionen
- In `wiki/` entfernt: HTML-Reste `&#x20;`. Die Originale in `raw/` sind unverändert.

## [2026-12-03] zusammenfuehrung | Alter Vault und dh-info-Import in einem Vault

- Quellen: Ordner „alt“ (Vault vom 28.11.2026, 697 Dateien) und der dh-info-Import (19 Seiten plus Rohexport).
- Die Bereiche 00–10, 90 und 99 liegen unverändert unter `wiki/`. Der Rohexport liegt unter `raw/dh-wiki-2026-12-03/`.
- Die dh-info-Seiten sind einsortiert: Contao und Apostrophe in `03 - Webentwicklung`, alles zu KI in `06 - Künstliche Intelligenz`.
- Zu je einer Seite verschmolzen: [[Contao]], [[ApostropheCMS]], [[Lokale LLMs Ollama]], [[Claude Code]], [[ChatGPT]]. Aufgegangen sind darin die Buchübersichten „Contao“, „Apostrophe“, „SRV LLM“, die Themenseiten „Lokale LLMs“, „Claude Code und Coding-Agenten“, „Prompt-Codes für ChatGPT“ und die Sammelseite „ChatGPT Codes“.
- [[Künstliche Intelligenz]] ist jetzt die Übersicht über den ganzen Bereich 06.
- Frontmatter der dh-info-Seiten ergänzt um `typ`, `kategorie`, `status`, `stand` nach den Vault-Regeln.
- Angepasst an den neuen Aufbau: [[Obsidian]], [[Pflege dieses Vaults]], [[Import-Anleitung Claude-Export]].
- Neue offene Punkte 8 bis 11 in [[Offene Fragen und Konflikte]].
- Dateinamen einheitlich in Unicode-Normalform NFC.
- `CLAUDE.md` aus den drei bisherigen Fassungen zusammengeführt.
