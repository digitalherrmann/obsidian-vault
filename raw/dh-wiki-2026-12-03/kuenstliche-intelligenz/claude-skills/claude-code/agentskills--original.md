---
titel: "AgentSkills"
buch: "Künstliche Intelligenz"
id: "cmu8a1y0v000y24dacrorps86"
slug: "agentskills"
erstellt: "2026-09-19T11:01:36.511Z"
geaendert: "2026-09-19T11:02:09.886Z"
entwurf: false
archiviert: null
---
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