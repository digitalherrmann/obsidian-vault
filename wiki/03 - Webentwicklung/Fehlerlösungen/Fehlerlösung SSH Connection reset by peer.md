---
typ: fehlerloesung
symptom: "SSH/SSHFS: „Connection reset by peer“, Mount verschwindet"
bereich: SSH
status: gelöst
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - fehlerloesung
  - fehlerloesung
---

# SSH Connection reset by peer

## Symptom
SSH/SSHFS: „Connection reset by peer“, Mount verschwindet

## Ursache
Kein Key im SSH-Agent (`ssh-add -l`: no identities), nach Reboot keine Keychain im LaunchAgent; zusätzlich sshd `MaxStartups` und Spotlight-Indexierung

## Lösung
Eigener passphrase-loser Key für den Automount; `MaxStartups 30:50:100`; `.metadata_never_index` im Mount.
