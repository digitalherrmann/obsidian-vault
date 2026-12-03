---
typ: prozess
bereich: ki
status: etabliert
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - prozess
  - prozess
---

# Prozess: Claude-Workflow
1. Konzept, Inhalte, Design in claude.ai (Projekte)
2. Ergebnisse als Markdown/HTML in `docs/` des Repos
3. Claude Code (VS Code Remote SSH, Host-Alias `*-vscode`) liest `CLAUDE.md` + `docs/status.md`
4. Umsetzung, Build, Deployment auf dem VPS
5. `docs/status.md` aktualisieren; bei Bedarf Gegenstück im Vault
Authentifizierung über das Claude-Abo (Max). Siehe [[Claude]], [[Prompt Claude-Code-Handoff]].
