---
titel: "Claude Code - VSC - Settings"
aliases: ["Claude Code - VSC - Settings"]
typ: wissen
tags: ["kuenstliche-intelligenz"]
thema: "Claude Code"
quelle: "[[raw/dh-wiki-2026-12-03/kuenstliche-intelligenz/claude-code-vsc-settings--original]]"
geaendert: "2026-09-19"
aktualisiert: "2026-12-03"
kategorie: ki
status: aktiv
stand: 2026-12-03
---
> [[Künstliche Intelligenz]]

# Claude Code - VSC - Settings

**Kurz:** `.claude/settings.json` und `settings.local.json` mit Berechtigungen im Modus `bypassPermissions`.

> [!note] Hinweis zur Aufbereitung
> Mit `bypassPermissions` und `skipDangerousModePermissionPrompt` führt Claude Code Aktionen ohne Rückfrage aus. Die Einträge in `settings.local.json` sind projektspezifisch (`active-lan.de`).

## Inhalt

- .claude
  - settings.json
  - settings.local.json

#### Settings.json



```json
{
  "permissions": {
    "allow": [
      "Bash",
      "Read",
      "Edit",
      "Write",
      "Glob",
      "Grep",
      "WebFetch",
      "WebSearch",
      "Skill",
      "Agent"
    ],
    "defaultMode": "bypassPermissions"
  },
  "skipDangerousModePermissionPrompt": true,
  "language": "german"
}
```

#### Settings.local.json



```json
{
  "permissions": {
    "allow": [
      "Bash(ls -la /var/www/vhosts/active-lan.de/nextjs/dev 2>&1 | head -50; echo \"---\"; ls /var/www/vhosts/active-lan.de/nextjs/ 2>&1)",
      "Read(//var/www/vhosts/active-lan.de/nextjs/**)",
      "Bash(systemctl list-units *)",
      "Bash(pm2 list *)",
      "Bash(pm2 logs *)",
      "Bash(curl -s -o /dev/null -w \"live 4341: %{http_code}\\\\n\" -m 10 http://127.0.0.1:4341/)",
      "Bash(curl -s -o /dev/null -w \"dev 4342: %{http_code}\\\\n\" -m 20 http://127.0.0.1:4342/)",
      "Bash(curl -sk -o /dev/null -w \"https://active-lan.de: %{http_code}\\\\n\" -m 15 https://active-lan.de/)",
      "Read(//var/www/vhosts/active-lan.de/logs/**)",
      "Read(//var/www/vhosts/system/active-lan.de/conf/**)",
      "Bash(systemctl is-active *)",
      "Bash(sudo -n true)",
      "Bash(curl -sk -m 15 -D - https://active-lan.de/ -o /dev/null)",
      "Bash(curl -sk -m 15 https://active-lan.de/)",
      "Bash(curl -s -m 15 -H \"Host: active-lan.de\" -o /dev/null -w \"apache 7080 http: %{http_code}\\\\n\" http://127.0.0.1:7080/)",
      "Bash(curl -sk -m 15 -H \"Host: active-lan.de\" -o /dev/null -w \"apache 7081 https: %{http_code}\\\\n\" https://127.0.0.1:7081/)",
      "Read(//etc/php/**)",
      "Bash(systemctl status *)",
      "Bash(ls -la /var/www/vhosts/active-lan.de/ 2>&1 | head -30; echo \"=== httpdocs:\"; ls -la /var/www/vhosts/active-lan.de/httpdocs/ 2>&1 | head -20)",
      "Read(//var/www/vhosts/active-lan.de/**)",
      "Read(//var/www/vhosts/active-lan.de/httpdocs/**)",
      "Read(//etc/apache2/plesk.conf.d/vhosts/**)",
      "Read(//var/log/apache2/**)",
      "Bash(journalctl -u apache2 --since \"13:00\" --no-pager)",
      "Bash(echo \"EXIT:$?\")",
      "Bash(sort -t: -k2 -rn)",
      "Bash(tee /tmp/claude-10002/-var-www-vhosts-active-lan-de-nextjs-dev/90743424-7144-413f-848f-61e4f9ece7e6/scratchpad/emerald-files.txt)",
      "Bash(xargs -a /tmp/claude-10002/-var-www-vhosts-active-lan-de-nextjs-dev/90743424-7144-413f-848f-61e4f9ece7e6/scratchpad/emerald-files.txt sed -i 's/emerald-/wine-/g')",
      "Skill(update-config)",
      "Skill(update-config:*)",
      "Bash(node -p \"require\\('/var/www/vhosts/active-lan.de/nextjs/dev/node_modules/next/package.json'\\).version\")",
      "Bash(find /var/www/vhosts/active-lan.de/nextjs/dev/node_modules/next/dist/docs -ipath *metadata* -name *.md)",
      "Bash(curl -s -m 20 http://127.0.0.1:4342/login)",
      "Bash(ls -la /var/www/vhosts/digitalherrmann.net/net2026/.claude/projects/ 2>&1 | head; echo \"=== CLAUDE.md ===\"; cat /var/www/vhosts/digitalherrmann.net/net2026/CLAUDE.md 2>&1 | head -60)",
      "Read(//var/www/vhosts/digitalherrmann.net/net2026/.claude/projects/**)",
      "Read(//var/www/vhosts/digitalherrmann.net/net2026/**)"
    ],
    "defaultMode": "bypassPermissions"
  },
  "language": "german",
  "skipDangerousModePermissionPrompt": true
}

```

## Verwandt

- [[Claude Code|Claude Code und Coding-Agenten]]
