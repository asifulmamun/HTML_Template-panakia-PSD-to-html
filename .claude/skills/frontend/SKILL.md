---
name: frontend
description: Use when editing index.html markup, css/style.css, css/nav.css or js/custom.js, to follow existing conventions.
---
# Frontend conventions

## Markup (`index.html`)
- Bootstrap 3 grid: `.container > .row > .col-md-*`. Put a `.row` between nested columns (existing `#service`/`#list` skip it; tracked in T-005).
- Each section is `<section id="...">` with an HTML comment above it, e.g. `<!-- our news -->`.
- Images: `images/`, with `img-responsive` and `mycenter` where centered.
- Nav links use `class="page-scroll"` and `href="#section-id"`.

## CSS (`css/style.css`)
- Global helpers at the top (`.btn-theme`, `.mycenter`, `.delay`), then one block per section in page order.
- Mobile/tablet overrides go in the `@media screen and (max-width: 990px)` block.
- Navbar overrides live in `style.css`; don't add new navbar rules to `nav.css`.

## JS
- `js/custom.js` only initializes WOW. Add new custom JS there, after the vendor scripts.

## Don't
- Don't edit vendored files.
- Don't use Bootstrap 4/5 classes (`d-flex`, `col-*` without size); this is Bootstrap 3.
