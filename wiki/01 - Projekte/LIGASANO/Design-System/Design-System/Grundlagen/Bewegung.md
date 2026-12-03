---
ds: ligasano
typ: "grundlage"
---
| Zweck | Dauer | Easing |
|---|---|---|
| Buttons, Farbwechsel | .2s | ease / ease-in-out |
| Karten-Anheben (Link-Boxen, News) | .25s | cubic-bezier(.33, 1, .68, 1) |
| Floating-Link | .25s | ease |
| News-Overlay | .3s | ease |
| Bild-Zoom Hero-Karte | .35s | ease |
| Aufklapp-Inhalt | .35s | cubic-bezier(.4, 0, .2, 1) |
| Bild-Zoom (US) | .2s | cubic-bezier(.2, 0, 0, 1) |

Anheben: `translate(3px, −3px)` (Boxen, News), `translateY(−2px)` (CTA-Chips, Tageskarten), `translateY(−3px)` (Event-Archiv). Bei `prefers-reduced-motion: reduce` entfallen Bewegung und Zoom in den meisten Komponenten.
