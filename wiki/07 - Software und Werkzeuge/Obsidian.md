---
typ: software
kategorie: wissen
status: aktiv
hosting: herrmannsrv, per SSHFS am MacBook eingehängt
stand: 2026-12-03
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - obsidian
  - software
---

# Obsidian
Dieser Vault liegt auf [[herrmannsrv]] unter `/srv/share/digitalherrmann/Obsidian/Digitalherrmann`. Am MacBook ist er per SSHFS unter `~/Obsidian-Vault` eingehängt, auf dem Mac selbst liegen keine Vault-Daten. Ein Cronjob auf herrmannsrv synchronisiert alle 10 Minuten mit dem privaten GitHub-Repo `digitalherrmann/obsidian-vault`. Aufbau: `raw/` (Quellen), `wiki/` (Notizen), `outputs/` (Auswertungen). Aktiv: Bases, Canvas, Templates, Eigenschaften. Pflege: [[Pflege dieses Vaults]]; Claude-Anweisungen in `CLAUDE.md`.
