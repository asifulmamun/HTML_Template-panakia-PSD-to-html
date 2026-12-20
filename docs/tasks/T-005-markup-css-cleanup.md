# T-005 Clean markup and CSS
**Goal:** Valid HTML/CSS with the same look.
**Context:** `.col-md-6` nested in `.col-md-12` without `.row` (`#service`, `#list`); `zoomIn` without `wow` (L86); empty `.logo{}` rules; invalid `-marker-transition`; navbar rules duplicated between `nav.css` and `style.css`; `overflow: scroll` on `#product`.
**Steps:** Fix each item without changing visible output (compare to `Panakeia.jpg`).
**Acceptance criteria:** `npx html-validate index.html` passes; page looks the same.
**Related files:** `index.html`, `css/style.css`, `css/nav.css`
