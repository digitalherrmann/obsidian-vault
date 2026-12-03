---
typ: server
hostname: herrmannsrv
os: Ubuntu 24.04
rolle: Lokaler Heimserver
ip: 192.168.178.100
cpu: AMD Opteron X3216 (2 Kerne)
ram: 7,2 GB
status: aktiv
standort: lokal
stand: 2026-11-28
quelle: Claude-Gedächtnis (Projekte und Chats), Stand 2026-11-28
tags:
  - it-infrastruktur
  - server
---

# herrmannsrv (lokaler Server)

- SSH-User `dominus` (Root-Login per Key möglich); SSH-Alias `fin-loc`
- Docker: PostgreSQL 16 (DMS), `fin-db` (Finanzplattform), File Browser (Port 8082), Nginx UI (Port 9091); Cockpit (Port 9090)
- Samba: Freigabe `[share]` → `/srv/share` (Gruppe `srvuser`, Bind-Mounts für Paperless in fstab); Obsidian-Vault liegt auf dieser Freigabe
- Ollama (offline installiert, `/opt/ollama/models`, Modell `qwen2.5-coder:7b`)
- Brother QL-570 per USB/IP (VirtualHere) freigegeben
- Hardware reicht nicht für lokale LLMs (keine NVIDIA-GPU) → [[Lokale LLMs und Hardware]]
- Projekte: [[DMS]], [[fin-platform]]
- Geplant: Umbau zu AM5-Linux-Home-Server (Ryzen 9, später 1–2 RTX 5090, 128 GB DDR5)
