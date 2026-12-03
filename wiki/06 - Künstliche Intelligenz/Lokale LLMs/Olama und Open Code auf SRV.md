---
titel: "Olama und Open Code auf SRV"
aliases: ["Olama und Open Code auf SRV"]
typ: wissen
tags: ["srv-llm"]
thema: "Lokale LLMs Ollama"
quelle: "[[raw/dh-wiki-2026-12-03/srv-llm/olama-und-open-code-auf-srv--original]]"
geaendert: "2026-09-18"
aktualisiert: "2026-12-03"
kategorie: ki
status: aktiv
stand: 2026-12-03
---
> [[Lokale LLMs Ollama|SRV LLM]]

# Olama und Open Code auf SRV

**Kurz:** Bash-Skript: Ollama samt Modell offline vom MacBook auf einen Ubuntu-Server übertragen.

> [!note] Hinweis zur Aufbereitung
> Das Skript setzt `OLLAMA_HOST=0.0.0.0:11434`. Ollama hat keine eigene Anmeldung, der Port sollte also nur im vertrauenswürdigen Netz erreichbar sein. IP und Benutzer vor dem Ausführen prüfen.

## Inhalt

```text
#!/usr/bin/env bash
#
# install-ollama-offline.sh
#
# Installiert Ollama + ein Modell auf einem Ubuntu-Server OHNE Internetzugang.
# Läuft auf deinem MacBook (das Internetzugang hat) und macht alles per SSH/SCP.
#
# Voraussetzung: Passwortloser SSH-Zugriff auf den Server (SSH-Key), oder du
# wirst mehrfach nach dem Passwort gefragt.
#
# Nutzung:
#   ./install-ollama-offline.sh
#
# Vorher unten die Variablen anpassen.

set -euo pipefail

# ─── Konfiguration ──────────────────────────────────────────────────────────
SERVER_USER="dominus"              # SSH-Benutzername auf dem Server
SERVER_HOST="192.168.178.100"      # IP oder Hostname des Servers (SSH-Alias geht auch) — BITTE PRÜFEN, ob das stimmt
MODEL="qwen2.5-coder:7b"           # Ollama-Modell, das übertragen werden soll
OLLAMA_MODELS_DIR="/opt/ollama/models"   # Zielverzeichnis für Modelle auf dem Server
WORKDIR="$(mktemp -d)"             # temporäres Arbeitsverzeichnis lokal
# ─────────────────────────────────────────────────────────────────────────────

SERVER="${SERVER_USER}@${SERVER_HOST}"

log() { echo -e "\n>>> $*\n"; }

cleanup() { rm -rf "$WORKDIR"; }
trap cleanup EXIT

# ── 1. Architektur des Servers ermitteln ────────────────────────────────────
log "Ermittle Architektur von $SERVER_HOST ..."
REMOTE_ARCH="$(ssh "$SERVER" 'uname -m')"

case "$REMOTE_ARCH" in
  x86_64)  OLLAMA_ARCH="amd64" ;;
  aarch64|arm64) OLLAMA_ARCH="arm64" ;;
  *) echo "Unbekannte Architektur: $REMOTE_ARCH — bitte manuell prüfen." >&2; exit 1 ;;
esac
log "Server-Architektur: $REMOTE_ARCH -> Ollama-Paket: linux-${OLLAMA_ARCH}"

# ── 2. Ollama-Binary lokal herunterladen (aktuelle Ollama-Releases sind .tar.zst) ─
log "Prüfe verfügbares Paketformat für linux-${OLLAMA_ARCH} ..."
BASE_URL="https://ollama.com/download/ollama-linux-${OLLAMA_ARCH}"
OLLAMA_LOCAL_TGZ="${WORKDIR}/ollama-linux-${OLLAMA_ARCH}.tar.gz"

if curl --fail --silent --head --location "${BASE_URL}.tar.zst" >/dev/null 2>&1; then
  log "Format: .tar.zst — lade und wandle in .tar.gz um (zstd wird ggf. installiert) ..."
  if ! command -v zstd >/dev/null 2>&1; then
    if command -v brew >/dev/null 2>&1; then
      brew install zstd
    else
      echo "zstd fehlt und Homebrew ist nicht installiert. Bitte 'brew install zstd' manuell ausführen." >&2
      exit 1
    fi
  fi
  curl -fL --progress-bar "${BASE_URL}.tar.zst" -o "${WORKDIR}/pkg.tar.zst"
  mkdir -p "${WORKDIR}/extracted"
  zstd -d -c "${WORKDIR}/pkg.tar.zst" | tar -xf - -C "${WORKDIR}/extracted"
  tar czf "$OLLAMA_LOCAL_TGZ" -C "${WORKDIR}/extracted" .
elif curl --fail --silent --head --location "${BASE_URL}.tgz" >/dev/null 2>&1; then
  log "Format: .tgz (ältere Version) — lade direkt ..."
  curl -fL --progress-bar "${BASE_URL}.tgz" -o "$OLLAMA_LOCAL_TGZ"
else
  echo "Konnte weder .tar.zst noch .tgz für linux-${OLLAMA_ARCH} finden. Bitte https://ollama.com/download manuell prüfen." >&2
  exit 1
fi

# ── 3. Binary auf den Server übertragen und installieren ────────────────────
log "Übertrage Binary auf den Server ..."
scp "$OLLAMA_LOCAL_TGZ" "${SERVER}:/tmp/ollama-linux.tar.gz"

log "Installiere Ollama auf dem Server ..."
ssh -tt "$SERVER" bash -s <<EOF
set -euo pipefail
sudo tar -C /usr/local -xzf /tmp/ollama-linux.tar.gz
rm /tmp/ollama-linux.tar.gz
sudo mkdir -p ${OLLAMA_MODELS_DIR}
sudo useradd -r -s /bin/false -m -d /usr/share/ollama ollama 2>/dev/null || true
sudo chown -R ollama:ollama ${OLLAMA_MODELS_DIR}
/usr/local/bin/ollama --version
EOF

# ── 4. systemd-Service anlegen (mit eigenem Modellpfad) ─────────────────────
log "Richte systemd-Service ein ..."
ssh -tt "$SERVER" bash -s <<EOF
set -euo pipefail
sudo tee /etc/systemd/system/ollama.service > /dev/null <<'UNIT'
[Unit]
Description=Ollama Server
After=network.target

[Service]
Type=simple
User=ollama
Group=ollama
Environment="OLLAMA_MODELS=${OLLAMA_MODELS_DIR}"
Environment="OLLAMA_HOST=0.0.0.0:11434"
ExecStart=/usr/local/bin/ollama serve
Restart=on-failure

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload
sudo systemctl enable --now ollama
sleep 2
sudo systemctl status ollama --no-pager
EOF

# ── 5. Modell lokal auf dem Mac herunterladen ────────────────────────────────
log "Lade Modell '$MODEL' lokal herunter (falls nicht schon vorhanden) ..."
if ! command -v ollama >/dev/null 2>&1; then
  echo "Ollama ist auf diesem Mac nicht installiert. Bitte zuerst installieren:"
  echo "  curl -fsSL https://ollama.ai/install.sh | sh"
  exit 1
fi
ollama pull "$MODEL"

# ── 6. Modell-Verzeichnis packen und übertragen ──────────────────────────────
log "Packe Modell-Verzeichnis ..."
LOCAL_OLLAMA_DIR="${HOME}/.ollama"
tar czf "${WORKDIR}/ollama-models.tar.gz" -C "$LOCAL_OLLAMA_DIR" models

log "Übertrage Modell auf den Server (kann je nach Größe dauern) ..."
scp "${WORKDIR}/ollama-models.tar.gz" "${SERVER}:/tmp/ollama-models.tar.gz"

# ── 7. Modell auf dem Server entpacken ───────────────────────────────────────
log "Entpacke Modell auf dem Server ..."
ssh -tt "$SERVER" bash -s <<EOF
set -euo pipefail
sudo tar xzf /tmp/ollama-models.tar.gz -C ${OLLAMA_MODELS_DIR}
rm /tmp/ollama-models.tar.gz
sudo chown -R ollama:ollama ${OLLAMA_MODELS_DIR}
sudo systemctl restart ollama
sleep 2
/usr/local/bin/ollama list
EOF

log "Fertig. Test von deinem Mac aus (falls Ollama remote erreichbar sein soll):"
echo "  curl http://${SERVER_HOST}:11434/api/tags"
log "OpenCode-Konfiguration (opencode.json) auf http://${SERVER_HOST}:11434/v1 zeigen lassen."
```

## Verwandt

- [[Lokale LLMs Ollama|Lokale LLMs]]
- [[Claude Code]]
