---
name: page-sections
description: Use when adding, removing, renaming, or reordering a section on index.html, or changing its nav link.
---
# Page sections

Current sections and ids are listed in `docs/architecture.md`.

## Steps
1. Add `<section id="new-id">` with a comment above, in page order.
2. Add a nav `<li><a class="page-scroll" href="#new-id">Label</a></li>` inside `#bs-example-navbar-collapse-1 ul`.
3. Add a `/* new section */` block in `css/style.css` in page order, with `padding: 50px 0`.
4. Add mobile overrides in the `max-width: 990px` block.
5. Check every nav `href` matches an existing id (the Home link `#top` currently doesn't; T-001).
