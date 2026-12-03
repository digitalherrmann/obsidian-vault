---
typ: referenz
kategorie: it-infrastruktur
status: aktiv
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - it-infrastruktur
  - ssh
  - referenz
---

# SSH-Tunnel und SSHFS-Mounts (Mac)

## Tunnel (LaunchAgents, `RunAtLoad` + `KeepAlive`)
`de.digitalherrmann.vps3002-tunnel`, `vps3004-tunnel`, `vps4322-tunnel`, `vps4341-tunnel` (Forwards 4341/4210/4211/4212); Config in `~/.ssh/config` (Hosts u. a. `dh2026-tunnel`, `dh-net-3004`, `ah2026-4322-tunnel`, `ha2026-4341-tunnel`, `al-de`). Muster für neue Projekte: SSH-Host + LaunchAgent nach gleichem Schema.

## SSHFS-Mounts (fuse-t)
Skript `~/bin/mount-all.sh` + LaunchAgent `com.andre.mount-all`, Basis `~/mounts`:
`DH_de_VPS` (dh2026/dev) · `AH_de_VPS` (ah2026/dev) · `DH_net_VPS` (net2026) · `AL_de_VPS` (nextjs/dev) · `HA_de_VPS` (ha2026) · `FIN_loc_SRV`, `Root_loc_SRV` ([[herrmannsrv]]) · `SRV-Live` (`liveuser@VPS:/var/www`, eigener passphrase-loser Key `id_ed25519_srv-live`).
Gelernt: absoluter sshfs-Pfad nötig (LaunchAgents ohne `/usr/local/bin` im PATH); Spotlight/mdworker indexierte den Kimai-Cache → `touch ~/SRV-Live/.metadata_never_index`; Fehlerbild „Connection reset“: [[Fehlerlösung SSH Connection reset by peer]].

Intel-Mac: [[Intel MacBook]]. Ports: [[Ports-Übersicht]].
