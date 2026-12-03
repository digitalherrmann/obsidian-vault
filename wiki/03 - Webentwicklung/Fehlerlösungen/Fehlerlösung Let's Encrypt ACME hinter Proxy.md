---
typ: fehlerloesung
symptom: "Zertifikatsausstellung scheitert (Token unter `/.well-known/acme-challenge/` nicht erreichbar)"
bereich: SSL
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# Let's Encrypt ACME hinter Proxy

## Symptom
Zertifikatsausstellung scheitert (Token unter `/.well-known/acme-challenge/` nicht erreichbar)

## Ursache
Proxy fängt den ACME-Pfad ab

## Lösung
Ausnahme-Location für ACME-Challenge in der nginx-Proxy-Konfiguration.
