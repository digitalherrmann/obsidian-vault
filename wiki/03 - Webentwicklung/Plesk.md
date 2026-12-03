---
typ: wissen
kategorie: it-infrastruktur
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - plesk
  - wissen
---

# Plesk
Verwaltung des [[IONOS VPS]]; Zugriff `https://85.215.154.222:8443`. Apache-Configs unter `/etc/apache2/plesk.conf.d/vhosts/`, eigene Proxy-Configs über `/var/www/vhosts/system/<domain>/conf/vhost_ssl.conf`; Neuladen: `/usr/local/psa/admin/sbin/httpdmng --reconfigure-domain <domain>`.
