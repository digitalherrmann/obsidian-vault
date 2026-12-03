---
titel: "Modal Element"
aliases: ["Modal Element"]
typ: wissen
tags: ["contao"]
thema: "CMS-Templates und Bausteine"
quelle: "[[raw/dh-wiki-2026-12-03/contao/modal-element--original]]"
geaendert: "2026-08-26"
aktualisiert: "2026-12-03"
kategorie: webentwicklung
status: aktiv
stand: 2026-12-03
---
> [[Contao]]

# Modal Element

**Kurz:** Drei Wege zum Modal in Contao: natives `<dialog>`, GLightbox, iframe/AJAX.

## Inhalt

**1. Natives `<dialog>`-Element (kein Plugin nötig, mein Favorit)**

Inhaltselement per Insert-Tag in ein verstecktes Dialog-Element rendern, Button öffnet es:

html

```
<!-- z.B. in einem HTML-Element oder eigenen Template -->
<button data-dialog="ce-modal">Mehr erfahren</button>

<dialog id="ce-modal">
  {{insert_content::123}}
  <button data-close>Schließen</button>
</dialog>

<script>
document.querySelectorAll('[data-dialog]').forEach(btn => {
  btn.addEventListener('click', () => {
    document.getElementById(btn.dataset.dialog).showModal();
  });
});
document.querySelectorAll('dialog [data-close]').forEach(btn => {
  btn.addEventListener('click', () => btn.closest('dialog').close());
});
</script>
```

`{{insert_content::123}}` rendert das Inhaltselement mit ID 123, `{{insert_article::…}}` einen ganzen Artikel. Styling über `dialog::backdrop` und normale CSS-Regeln. Vorteil: kein externes Script, ESC-Taste und Fokus-Handling macht der Browser.

**2. GLightbox mit Inline-Content**

Wenn du ohnehin eine Lightbox für Bilder einsetzt (GLightbox ist der übliche Ersatz für Colorbox in Contao 5):

html

```
<a href="#ce-inline" class="glightbox" data-glightbox="width: 800px;">Öffnen</a>
<div id="ce-inline" style="display:none">
  {{insert_content::123}}
</div>
```

**3. Per iframe/AJAX nachladen**

Wenn der Inhalt nicht initial im DOM stecken soll: eine eigene Seite mit reduziertem Seitenlayout (nur Artikel, ohne Header/Footer) anlegen und die in der Lightbox als iframe laden (`class="glightbox"` mit `data-type="iframe"`). Sinnvoll bei schweren Inhalten wie Formularen oder Videos.

Für die meisten Fälle reicht Variante 1 — der Inhalt ist zwar immer im Quelltext (SEO-relevant, kann je nach Inhalt gewollt oder ungewollt sein), aber es gibt null Abhängigkeiten. Soll das Modal-Markup wiederverwendbar sein, kannst du dir dafür auch ein eigenes Content-Element-Template (`content_element/…`) bauen, das Button + Dialog kapselt.

## Verwandt

- [[CMS-Templates und Bausteine]]
- [[accordion_content html twig|accordion_content.html.twig]]
