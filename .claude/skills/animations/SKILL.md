---
name: animations
description: Use when adding or changing scroll animations or hover effects (WOW.js and animate.css).
---
# Animations

- WOW.js is initialized in `js/custom.js` (`new WOW().init();`).
- To animate on scroll, add `wow` plus an animate.css class: `class="wow bounceInDown"`. Without `wow` the class does nothing (see `index.html` L86, T-005).
- Classes in use: `flip`, `flipInX`, `flipInY`, `zoomIn`, `jello`, `bounceInDown/Up/Left/Right`, `slideInLeft/Right/Up`, `rubberBand`, `swing`.
- Hover zoom pattern: wrapper with `overflow: hidden`, image `:hover { transform: scale(1.08,1.08); }` plus `.delay` for the transition.
- Don't add new animation libraries. Consider `prefers-reduced-motion` (T-003).
