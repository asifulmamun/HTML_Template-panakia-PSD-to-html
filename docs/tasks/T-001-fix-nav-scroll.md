# T-001 Fix navigation scrolling
**Goal:** Every nav link scrolls smoothly to its section with no JS error.
**Context:** `js/nav.min.js` uses easing `easeInOutExpo`, but the jQuery Easing plugin is not loaded, so clicks throw an error. The Home link points to `#top`, which doesn't exist (header id is `page-top`).
**Steps:** Add jQuery Easing (user downloads it) before `nav.min.js`, or change easing to built-in `swing`; point Home to `#page-top`.
**Acceptance criteria:** No console errors; all nav links scroll to the right section.
**Related files:** `index.html` L39, L224-L233, `js/nav.min.js`
