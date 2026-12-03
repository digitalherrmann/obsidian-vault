---
titel: "AgentSkills"
aliases: ["AgentSkills"]
typ: wissen
tags: ["kuenstliche-intelligenz"]
thema: "Claude Code"
quelle: "[[raw/dh-wiki-2026-12-03/kuenstliche-intelligenz/claude-skills/claude-code/agentskills--original]]"
geaendert: "2026-09-19"
aktualisiert: "2026-12-03"
kategorie: ki
status: aktiv
stand: 2026-12-03
---
> [[Künstliche Intelligenz]] › [[Claude Skills]] › [[Claude Code]]

# AgentSkills

**Kurz:** Engineering-Skills in 7 Phasen: Spec, Plan, Build, Test, Review, Simplify, Ship.

## Inhalt

## Agent Skills

**Engineering-Fähigkeiten auf Produktionsniveau für KI-Coding-Agents.**

Skills bilden die **Workflows, Qualitätsprüfungen und Best Practices** ab, die erfahrene Softwareentwickler beim Erstellen von Software verwenden.

Diese Fähigkeiten werden so bereitgestellt, dass **KI-Agents sie in jeder Phase der Entwicklung konsistent anwenden können.**

**GitHub Trending**
🏆 **#1 Repository of the Day**

***



# Agent Skills

Das dargestellte System besteht aus **7 klaren Arbeitsphasen**:

| Phase    | Bedeutung                                |
| -------- | ---------------------------------------- |
| Spec     | Anforderungen / Spezifikation definieren |
| Plan     | Umsetzung planen                         |
| Build    | Software entwickeln                      |
| Test     | Funktion und Qualität prüfen             |
| Review   | Ergebnis kontrollieren                   |
| Simplify | Lösung vereinfachen und optimieren       |
| Ship     | Veröffentlichen / produktiv setzen       |



## Der eigentliche Agenten-Workflow

```
DEFINE            PLAN             BUILD            VERIFY           REVIEW           SHIP

┌───────────┐     ┌───────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐
│   Idea    │  →  │   Spec    │ →  │   Code    │ →  │   Test    │ →  │    QA     │ →  │    Go     │
│  Refine   │     │   PRD     │    │   Impl    │    │   Debug   │    │   Gate    │    │   Live    │
└───────────┘     └───────────┘    └───────────┘    └───────────┘    └───────────┘    └───────────┘

   /spec             /plan            /build            /test            /review           /ship
```

Auf Deutsch:

```
DEFINIEREN         PLANEN           ENTWICKELN        PRÜFEN           REVIEW           VERÖFFENTLICHEN

Idee              Spezifikation     Code              Test             Qualität         Produktiv
verfeinern    →    PRD          →   implementieren →  Debugging    →   prüfen       →   schalten

/spec              /plan            /build            /test            /review           /ship
```

Der entscheidende Punkt ist also: **Jede Entwicklungsphase besitzt einen eigenen Skill bzw. Slash-Befehl.** Der Coding-Agent soll nicht sofort Code erzeugen, sondern einen strukturierten Softwareentwicklungsprozess durchlaufen:

**Idee → Spezifikation → Planung → Implementierung → Test → Qualitätsprüfung → Deployment.**

## Verwandt

- [[Claude Code|Claude Code und Coding-Agenten]]
