---
typ: projekt
projekt: Agentursystem (Lastenheft)
kategorie: konzept
framework: Next.js / Directus (geplant)
hosting: geplant
datenbank: offen
status: Konzeptphase
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - konzept
  - projekt
---

# Agentursystem (Lastenheft)

Agentur-Verwaltung plus Kunden-CMS, spezifiziert als nummerierte deutsche Markdown-Dateien (Lastenheft).

## Kernideen
- Automatische Dokumentation: jede CMS-Aktion wird in der Agentur-Seite protokolliert
- KI als zentrales Bedienprinzip (SEO, GEO, Barrierefreiheit, KPI, Leads) mit konfigurierbarer Autonomie
- Modulare Abrechnung (Pauschale, Zeit, Speicher, Nutzer, Token)
- Eine KI-Instanz mit zwei getrennten Zugängen (Agentur/Kunde)

## Festgelegte Entscheidungen
- **Additive-Only-Schema:** Module fügen nur hinzu, Deaktivieren blendet aus, kein Datenverlust
- Multi-Tenant-Cluster für Starter/Business, dedizierte Instanzen für Enterprise
- Next.js für das Agentursystem; Astro oder Next.js als Präsentationsschicht beim Kunden
- CMS-Empfehlung: Directus (Alternative Payload); Sanity/Storyblok nur optional (Cloud-only)
- E-Commerce: Shopify und Shopware priorisiert, WooCommerce nur Import
- Integration-Marktplatz nur agentur-kuratiert; Whitelabel als kostenpflichtiges Add-on

## Stand
`02a_Kundenverwaltung.md` (CRM-Modul) neu; `01_Projektvision_und_Zielgruppen.md` mit 17 Navigationskategorien in 6 Gruppen.

## Offene Fragen
Kapazität des Suffix-ID-Schemas · 14-Tage-Hard-Delete vs. gesetzliche Aufbewahrung · Export-Verbot bei Connector-Syncs · Plugin-API-Erweiterungspunkte (`06_Technische_Architektur.md`) · Marktplatz intern oder extern
