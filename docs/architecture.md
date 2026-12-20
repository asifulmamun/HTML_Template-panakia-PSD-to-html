# Architecture

## Files
| Path | Role |
|---|---|
| `index.html` | The only page. |
| `Panakeia.jpg` | PSD design preview (reference only, not used by the page). |
| `css/style.css` | Theme CSS. |
| `css/nav.css` | Navbar styles from the Start Bootstrap Agency template (partly overridden by `style.css`). |
| `css/animate.css` | animate.css 3.5.2 (used through WOW.js). |
| `css/bootstrap.min.css`, `js/bootstrap.min.js` | Bootstrap 3.3.7. |
| `css/font-awesome.min.css`, `fonts/` | Font Awesome 4.7.0 (only `fa-bars` used). |
| `js/jquery.min.js` | jQuery 3.2.1. |
| `js/wow.js` | WOW.js 1.1.3. |
| `js/nav.min.js` | Agency template script: smooth scroll, scrollspy, affix. |
| `js/custom.js` | `new WOW().init();` |
| `images/` | All images used by the page. |

## Load order (`index.html`)
1. `<head>` CSS: bootstrap → font-awesome → animate → nav → style (theme last).
2. End of `<body>`: jquery → bootstrap → wow → nav.min → custom.

## Sections
| Order | Id | Purpose | Background |
|---|---|---|---|
| 1 | `header#page-top` / `nav#mainNav` | Fixed-top navbar, logo `images/logo.png` | transparent, white after scroll (`.affix`) |
| 2 | `#product` | Hero title + 3 food items (`images/fd1-3.png`) | `images/head-bg.png`, fixed |
| 3 | `#news` | 3 news cards (`images/work1-3.png`) | white |
| 4 | `#newslatter` | Email sign-up (not wired) | `images/food-bg.png` |
| 5 | `#service` | Two text/image rows (`images/asifulmamun.jpg` twice) | white |
| 6 | `#list` | Three lists | `#D75D0E` |
| 7 | `footer#footer` | One paragraph | `images/footer-bg.png` |

## Scripts behavior (`js/nav.min.js`)
- `a.page-scroll` click → animated scroll to `href` target minus 50px, easing `easeInOutExpo` (plugin missing, see T-001).
- `body.scrollspy` targets `.navbar-fixed-top`, offset 51.
- Clicking a nav link closes the mobile menu.
- `#mainNav.affix` after 100px scroll.

## Data flow
None. No API calls, no forms submit anywhere.

## Environments
- Local: open `index.html`, or the user runs a static server.
- Production: unknown; any static host. No env variables.
