# T-006 Optimize images
**Goal:** Faster load.
**Context:** `images/head-bg.png` ~844 KB, `food-bg.png` ~328 KB, `footer-bg.png` ~324 KB; `Panakeia.jpg` ~932 KB is only a design reference.
**Steps:** Compress/convert to JPG or WebP; consider moving `Panakeia.jpg` to `docs/` or out of the deploy.
**Acceptance criteria:** Much smaller page weight, no visible quality loss.
**Related files:** `images/`, `Panakeia.jpg`
