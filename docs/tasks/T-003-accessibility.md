# T-003 Accessibility fixes
**Goal:** Page meets basic WCAG checks.
**Context:** Alt texts like "food1"/"news1"; nav label "Contact" points to a list section; many animations with no reduced-motion option; white text over images may lack contrast.
**Steps:** Real alt text, accurate nav labels, `@media (prefers-reduced-motion: reduce)` to disable WOW/hover zoom, check contrast.
**Acceptance criteria:** No errors in axe/Lighthouse accessibility audit.
**Related files:** `index.html`, `css/style.css`
