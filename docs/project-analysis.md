# Project analysis

_Generated 2026-12-20 by an AI setup session. Grounded in the files listed; verify before relying on it._

## Stack summary
- Static single-page practice template ("Panakeia"), converted from a PSD in 2017 (per `README.md`: LEDP, JTM batch Kishoreganj; "just for practice").
- No build step, package manager, backend, tests, or CI.
- Entry point: `index.html` (234 lines). Design reference: `Panakeia.jpg` (the PSD preview, ~932 KB).
- Vendored libraries:
  - Bootstrap **3.3.7** — `css/bootstrap.min.css`, `js/bootstrap.min.js`
  - jQuery **3.2.1** — `js/jquery.min.js`
  - Font Awesome **4.7.0** — `css/font-awesome.min.css` + `fonts/`
  - animate.css **3.5.2** — `css/animate.css`
  - WOW.js **1.1.3** — `js/wow.js`
  - Start Bootstrap Agency nav script **3.3.7+1** — `js/nav.min.js` + `css/nav.css`
- Custom code: `css/style.css` (theme, 380 lines), `js/custom.js` (only `new WOW().init();`).

## Architecture overview
Fixed-top Bootstrap 3 navbar (`#mainNav`) with scroll links to sections `#product`, `#news`, `#newslatter`, `#service`, `#list`, then `#footer`. `nav.min.js` handles smooth scroll, scrollspy and `affix` (navbar shrinks after 100px). WOW.js triggers animate.css classes on scroll. See `docs/architecture.md`.

## Strengths
- Simple, opens directly in a browser.
- Theme CSS grouped by section with comments; consistent button style (`.btn-theme`).
- Responsive overrides exist for ≤990px.

## Problems
| Problem | File | Task |
|---|---|---|
| Smooth scroll calls easing `"easeInOutExpo"` but the jQuery Easing plugin is not included, so nav link clicks throw a JS error | `js/nav.min.js`, `index.html` L224-L233 | T-001 |
| "Home" links to `#top`, which does not exist (the header id is `page-top`) | `index.html` L39 | T-001 |
| Newsletter is not a form: no `<form>`, input `type="textarea"` (invalid type), no action | `index.html` L134-L137 | T-002 |
| All "Read More"/"Sign Up" are `<button>`s with no action; class typo `byn-default` | `index.html` | T-002 |
| Placeholder lorem ipsum content; title "First Psd"; typos "Newslatter", "awsome", "desgners" | `index.html` | T-008 |
| Invalid/nested grid: `.col-md-6` directly inside `.col-md-12` without a `.row` | `index.html` L147-L168, L177-L208 | T-005 |
| CSS issues: empty `.logo{}` rules, invalid `-marker-transition`, duplicate navbar rules in `nav.css` and `style.css`, `overflow: scroll` on `#product` (shows scrollbars) | `css/style.css`, `css/nav.css` | T-005 |
| Fixed background + `overflow: scroll` + heavy images: `head-bg.png` ~844 KB, `Panakeia.jpg` ~932 KB | `images/`, root | T-006 |
| Third food heading uses `zoomIn` without `wow`, so it never animates | `index.html` L86 | T-005 |
| Accessibility: alt text like "food1", "news1"; lists in `#list` labelled "Contact" in nav; heavy motion with no reduced-motion option | `index.html`, `css/style.css` | T-003 |

## Tech debt
- Bootstrap 3 and Font Awesome 4 are both end-of-life.
- Navbar styles are defined twice (`css/nav.css` and `css/style.css`) with conflicting `affix` backgrounds.
- Unused/empty selectors and a commented-out media block.

## Missing tests
- No HTML/CSS validation, link check, JS error check, or accessibility check. See T-007.

## Security risks
| Risk | Severity | File | Task |
|---|---|---|---|
| jQuery 3.2.1: CVE-2019-11358 (prototype pollution), CVE-2020-11022/11023 (XSS in `htmlPrefilter`) | Medium (low exposure: no user input reaches jQuery) | `js/jquery.min.js` | T-004 |
| Bootstrap 3.3.7: CVE-2018-14040/14041/14042, CVE-2019-8331 (XSS via data attributes); Bootstrap 3 is EOL | Medium (low exposure: no user-controlled attributes) | `js/bootstrap.min.js` | T-004 |
| No Content-Security-Policy (depends on hosting) | Low | hosting | T-004 |
| Secrets in repo | None found | — | — |
| Backend auth/validation, CORS, SQL injection, mass assignment, debug mode | Not applicable (no backend) | — | — |
