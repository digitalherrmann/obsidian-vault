---
typ: entscheidung
datum: 2026-09-27
status: gültig
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - entscheidung
  - entscheidung
---

# 2026-09-27 liveuser und ACL

**Entscheidung:** Login-User `liveuser` + Gruppe `liveuser`, Rechte per ACL statt chown/chgrp.

**Umsetzung:** Alle acht Projekt-User in der Gruppe, `setfacl -R` inkl. Default-ACL.

**Begründung/Kontext:** Plesk-Eigentümerstruktur bleibt unangetastet.
