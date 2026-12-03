---
ds: ligasano
typ: "grundlage"
---
Kompakte Token-Datei zur Übernahme in andere Werkzeuge. Hinweis: `--space-*` ist hier ein Ableitungs-Vorschlag; im Theme heißen die Variablen `--padding-*` und `--margin-*`.

```css
:root {
  /* Primitive Farben */
  --col-g-050: #f6f6f7;
  --col-g-100: #f8f8f8;
  --col-g-200: #e0e1e2;
  --col-g-300: #c7c9cc;
  --col-g-400: #afb2b6;
  --col-g-500: #969ba0;
  --col-g-600: #7e8389;
  --col-g-700: #666c73;
  --col-g-800: #4d545d;
  --col-g-900: #353d47;
  --col-g-950: #2c2d2e;
  --col-p-050: #eefcfc;
  --col-p-100: #9eecec;
  --col-p-200: #76dedd;
  --col-p-300: #53cfcc;
  --col-p-400: #38c1be;
  --col-p-500: #00bcb3;
  --col-p-600: #14988a;
  --col-p-700: #118073;
  --col-p-800: #0e665b;
  --col-p-900: #0c4d44;
  --col-p-950: #0a342f;
  --col-o-050: #f3e3d8;
  --col-o-100: #f3d8c5;
  --col-o-200: #f3c3a0;
  --col-o-300: #f3ac7a;
  --col-o-400: #f39755;
  --col-o-500: #f38538;
  --col-o-600: #ef7d1a;
  --col-o-700: #c26a23;
  --col-o-800: #995522;
  --col-o-900: #70421f;
  --col-o-950: #472e1b;
  --white: #ffffff;
  --black: #000000;
  /* Rollen */
  --brand: var(--col-p-600);
  --brand-hover: var(--col-p-700);
  --brand-active: var(--col-p-800);
  --brand-emphasis: var(--col-p-900);
  --brand-subtle: var(--col-p-100);
  --brand-subtle-hover: var(--col-p-200);
  --on-brand: var(--col-p-050);
  --accent: var(--col-o-600);
  --accent-hover: var(--col-o-700);
  --accent-active: var(--col-o-800);
  --accent-subtle: var(--col-o-100);
  --on-accent: var(--col-o-950);
  --text: var(--col-g-900);
  --text-muted: var(--col-g-700);
  --text-subtle: var(--col-g-500);
  --text-inverse: var(--col-g-050);
  --text-brand: var(--col-p-700);
  --text-link: var(--col-p-600);
  --text-link-hover: var(--col-p-700);
  --bg: var(--col-g-050);
  --bg-subtle: var(--col-g-100);
  --bg-muted: var(--col-g-200);
  --bg-inverse: var(--col-g-900);
  --surface: var(--col-g-050);
  --surface-brand: var(--col-p-050);
  --surface-accent: var(--col-o-050);
  --border: var(--col-g-200);
  --border-strong: var(--col-g-300);
  --border-subtle: var(--col-g-100);
  --border-brand: var(--col-p-600);
  --border-focus: var(--col-p-500);
  /* Schrift */
  --font-base: 'Frutiger', sans-serif;
  --font-title: 'Frutiger', sans-serif;
  --font-hand: 'Segoe Print', cursive, sans-serif;
  --font-liga: 'Ligamed Hand', cursive, sans-serif;
  --font-us: 'Cormorant Garamond', cursive, sans-serif;
  --fontsize-xxs: .625em;
  --fontsize-xs: .75em;
  --fontsize-s: .875em;
  --fontsize-m: 1em;
  --fontsize-l: 1.125em;
  --fontsize-xl: 1.25em;
  --fontsize-xxl: 1.5em;
  --fontsize-3xl: 1.75em;
  --fontsize-4xl: 2em;
  --fontsize-5xl: 2.25em;
  --fontsize-6xl: 2.5em;
  --fontsize-7xl: 2.8em;
  --h1-size: 1.58rem;
  --h2-size: 1.42rem;
  --h3-size: 1.12rem;
  --h4-size: 1.00rem;
  --h5-size: 0.98rem;
  --h6-size: 0.90rem;
  /* Abstand */
  --space-0: 0;
  --space-025: 0.25em;
  --space-05: 0.5em;
  --space-075: 0.75em;
  --space-1: 1em;
  --space-15: 1.5em;
  --space-2: 2em;
  --space-3: 3em;
  --space-4: 4em;
  --space-5: 5em;
  --space-6: 6em;
  /* Radius */
  --radius-2: 2px;
  --radius-4: 4px;
  --radius-6: 6px;
  --radius-8: 8px;
  --radius-12: 12px;
  --radius-18: 18px;
  --radius-24: 24px;
  --radius-32: 32px;
  --btn-radius: 9.6px;
  /* Schatten */
  --shadow-none: none;
  --shadow-s: 0 8px 26px rgba(0, 0, 0, .08);
  --shadow-s-hover: 0 8px 26px rgba(0, 0, 0, .14);
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, .10), 0 6px 14px -2px rgba(0, 0, 0, .20);
  --shadow-sm-hover: 0 1px 2px rgba(0, 0, 0, .15), 0 6px 14px -2px rgba(0, 0, 0, .30);
  --shadow-m: 0 2px 4px rgba(0, 0, 0, .10), 0 14px 30px -8px rgba(0, 0, 0, .30);
  --shadow-m-hover: 0 2px 4px rgba(0, 0, 0, .16), 0 14px 30px -8px rgba(0, 0, 0, .42);
  --shadow-l: 0 2px 5px rgba(0, 0, 0, .12), 0 16px 34px -10px rgba(0, 0, 0, .34);
  --shadow-l-hover: 0 2px 5px rgba(0, 0, 0, .18), 0 16px 34px -10px rgba(0, 0, 0, .46);
}

@media (min-width: 600px) { :root { --h1-size: 2.03rem; --h2-size: 1.70rem; --h3-size: 1.40rem; --h4-size: 1.15rem; --h5-size: 1.10rem; --h6-size: 0.98rem; } }
@media (min-width: 1200px) { :root { --h1-size: 2.70rem; --h2-size: 2.40rem; --h3-size: 1.70rem; --h4-size: 1.40rem; --h5-size: 1.25rem; --h6-size: 1.08rem; } }
```
