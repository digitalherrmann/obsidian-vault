---
typ: projekt
projekt: ls-we (Contao-Kopie)
kategorie: webentwicklung
framework: Contao 5.3
hosting: Coding-VPS
datenbank: MariaDB (offen)
status: Einrichtung
domain: ls-we.digitalherrmann.org
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - webentwicklung
  - contao
  - projekt
---

# ls-we (Contao-5.3-Testinstanz auf dem Coding-VPS)

- Subdomain `ls-we.digitalherrmann.org` → `/var/www/ls-we` (Document Root `public/`), nginx-vHost, HTTPS per Let's Encrypt
- Arbeit als User `devuser`, Claude Code mit Workspace `/var/www`
- Projekt stammt aus dem LIGASANO-System (Contao-Manager-Pakete, Lizenz-ZIPs)
- PHP 8.4 (ondrej-PPA), `composer install` erledigt

## Offen
- `contao-setup` scheitert an Rechten in `var/cache` → neu anlegen, `chown devuser`, ACL für `www-data`
- MariaDB installieren, DB `ls_we` anlegen, neues Passwort + `APP_SECRET` in `.env.local`, Dump einspielen oder `contao:migrate`
- Basic-Auth wie bei ha-de einrichten
- **Alte DB-Zugangsdaten und APP_SECRET waren im Chat sichtbar → ersetzen**

Siehe [[Coding-VPS]], [[LIGASANO Website]].
