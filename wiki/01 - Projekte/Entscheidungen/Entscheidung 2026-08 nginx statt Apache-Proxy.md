---
typ: entscheidung
datum: 2026-08
status: gültig
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - entscheidung
  - entscheidung
---

# 2026-08 nginx statt Apache-Proxy

**Entscheidung:** Apache-ProxyPass wird bei ah2026, dh2026, net2026 durch direkte nginx-Proxy-Direktiven ersetzt (Proxymodus aus).

**Umsetzung:** Reihenfolge: erst dev, dann live; ACME-Ausnahme-Location.

**Begründung/Kontext:** Let's Encrypt scheiterte, weil der Proxy den ACME-Pfad abfing.
