# Design system (extracted)

A copy of what exists in `css/style.css`, `css/nav.css` and `index.html`. Bootstrap 3.3.7 defaults apply elsewhere. Visual reference: `Panakeia.jpg`.

## Colors
| Token (informal) | Value | Used in |
|---|---|---|
| Primary orange-red | `#DD4B2B` | `.btn-theme`, nav hover/active, sign-up hover |
| Dark accent border | `#541b0f` | nav link hover border |
| List section bg | `#D75D0E` | `#list` |
| Heading text | `#444` / `#333` | `#news h2`, `.servicecon h2` |
| Body text | `#444` | `#news p`, `.servicecon p` |
| White | `#fff` | text on image backgrounds, button text |
| Light shadow | `#f4f4f4` | `.btn-theme:hover` box-shadow |
| Footer overlay | `rgba(70,70,80,0.3333)` | `.ft` |

No CSS variables; colors are hard-coded.

## Typography
- Font family: Bootstrap 3 default (`"Helvetica Neue", Helvetica, Arial, sans-serif`). No custom fonts.
- Nav links: 23px.
- Hero `h1` weight 500 (300 and 25px ≤990px); `h4` weight 200.
- Section `h2`: weight 700 (`#news`, `.newslattercon`).
- Body paragraphs: line-height 28-30px; food text 18px line-height, weight 300.
- Lists in `#list`: 18px, line-height 35px.

## Spacing
- Sections: `padding: 50px 0` (`#news`, `#newslatter`, `#service`, `#list`, `footer`).
- Hero: `padding: 100px 0`, `margin-top: 105px` (115px ≤990px), title `padding-top: 270px`.

## Radius and shadows
- Pill `border-radius: 25px`: buttons, nav links, email box.
- `5px`: footer overlay `.ft`.
- Shadow: `2px 2px 8px #f4f4f4` on button hover; `text-shadow: 0 -4px 3px #000` on newsletter paragraph.

## Breakpoints
- Bootstrap 3: 768 / 992 / 1200. Grid uses `col-md-*`.
- Custom: `max-width: 990px` (main mobile/tablet overrides), `min-width: 768px` and `768-990px` (navbar).

## Components
| Component | Markup | Notes |
|---|---|---|
| Theme button | `button.btn.btn-theme.delay` | `.delay` adds 0.3s transition. (`byn-default` is a typo, no effect.) |
| Centered block | `.mycenter` | `display:block; margin:0 auto`. |
| Food item | `.col-md-4.text-center.food > img + h3 + p` | White text on hero bg. |
| News card | `.col-md-4.text-center.nesh > img.img-responsive.mycenter + h4 + p + button` | Image zooms on hover. |
| Email box | `.emlin.mycenter > input.elmin-1 + input[type=submit]` | Pill, 480px (100% ≤990px). |
| Service row | `.servicecon` + `.serviceimg` (each `.col-md-6`) | Image zooms on hover. |

## Motion
- WOW.js + animate.css on scroll: `flip`, `flipInX/Y`, `zoomIn`, `jello`, `bounceInDown/Up/Left/Right`, `slideInLeft/Right/Up`, `rubberBand`, `swing`.
- Hover: `transform: scale(1.08)` on news and service images.

## Icons
Font Awesome 4.7 (`fa fa-bars` only).

## Dark mode
None.
