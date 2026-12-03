---
typ: projekt
projekt: fin-platform
kategorie: webentwicklung
framework: Next.js
hosting: herrmannsrv (lokal)
datenbank: PostgreSQL (Container fin-db)
status: in Planung/Aufbau
domain: fin.loc
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - nextjs
  - finanzen
  - projekt
---

# fin-platform (Finanzplattform)

## Zweck
Belege/Rechnungen auslesen und Finanzanalysen: Abos, Kredite, Lohn, Einkäufe; Laufzeiten, Raten, Zahlungszeitpunkte, Optimierungspotenziale, Prognosen (Folgemonat), Wochen-/Monats-/Quartalsauswertungen.

## Technik
- Next.js + Prisma (6.19.3) + PostgreSQL, Node 22
- Verzeichnis `/var/www/html/fin.loc` auf [[herrmannsrv]], HTTPS per mkcert, nginx-Proxy auf Port 3000
- DB-Container `fin-db` (Host-Port 5434), DB `fin_plattform`
- Mount `FIN_loc_SRV` und `Root_loc_SRV` über SSH-Host `fin-loc` ([[SSH-Tunnel und Mounts]])
- KI-Teil: OpenCode in VS Code + lokales Ollama, siehe [[Lokale LLMs und Hardware]]
- Beide Firefly-III-Instanzen wurden entfernt
