---
typ: fehlerloesung
symptom: Diverse Fehler im Next.js/Prisma/Plesk-Setup
bereich: Next.js
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# Next.js Prisma Plesk Stolpersteine

## Symptom
Diverse Fehler im Next.js/Prisma/Plesk-Setup

## Ursache
siehe Liste

## Lösung
Middleware: `getToken` statt `pg`/Prisma (Edge Runtime). Prisma 7: Adapter im `PrismaClient`, URL via `prisma.config.ts`. DB-User braucht `CREATEDB`. PM2-Variablen unter `env`. Server Actions: `getServerSession()` vor DB-Zugriff, `redirect()` nie in try/catch. `next.config.ts`: `allowedDevOrigins`, `serverExternalPackages` für `pg`/`bcryptjs`.
