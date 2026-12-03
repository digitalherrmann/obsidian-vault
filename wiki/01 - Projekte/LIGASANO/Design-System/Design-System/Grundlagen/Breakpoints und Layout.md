---
ds: ligasano
typ: "grundlage"
---
| Name | Wert | Rolle |
|---|---|---|
| phone | 360px | kleine Smartphones |
| phone-landscape | 480px | Smartphone quer |
| tablet | 600px | 2 Spalten, Suche im Header |
| tablet-large | 900px | 3 Spalten, Sidebar |
| desktop | 1200px | 4 Spalten, Container-Maximum, Desktop-Navigation |
| desktop-large | 1440px |  |
| desktop-wide | 1920px |  |

- Mobile-first mit `bp-up`; `bp-down` = `max-width: X − 0.02px`; außerdem `bp-between`, `bp-min`, `bp-max`.
- Container und Formular max. 1200px, Seitenrand mobil 5.55556 %.
- Boxen als CSS-Grid mit 1–6 Spalten; Spaltenraster mit Gutter 1/13; Footer bis 10 Spalten.
