# Panakeia - PSD to HTML

A one-page food website template called "Panakeia".
It was made from a PSD design using HTML, CSS and Bootstrap 3.

## Background

- This was made in 2017 in the LEDP program, in the JTM batch at Kishoreganj.
- It is a PSD to HTML template.
- **This is only for front-end practice. It is not a professional or finished project.**

## Preview

The original PSD design:

![Panakeia design](Panakeia.jpg)

## Page sections

- Fixed top menu (turns white when you scroll)
- Hero with title and 3 food items
- News with 3 cards
- Newsletter sign-up
- Services with two text and image rows
- Three lists on an orange background
- Footer

Elements fade and move in as you scroll (WOW.js and animate.css).

## Tech stack

All libraries are saved in the repo. There is no build step and no package manager.

- HTML5 and CSS3
- Bootstrap 3.3.7
- jQuery 3.2.1
- Font Awesome 4.7.0
- animate.css 3.5.2
- WOW.js 1.1.3
- Start Bootstrap Agency menu script (`js/nav.min.js`, `css/nav.css`)
- Custom code: `css/style.css` and `js/custom.js`

## Project structure

```
.
├── index.html       # the only page
├── Panakeia.jpg     # PSD design preview
├── css/             # bootstrap, font-awesome, animate, nav, style
├── js/              # jquery, bootstrap, wow, nav.min, custom
├── fonts/           # Font Awesome fonts
├── images/          # page images
└── docs/            # project docs and tasks
```

## Getting started

You do not need to install or build anything.

1. Download or clone this repo.
2. Open `index.html` in your browser.

Or run a small local server in the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Known issues

- Clicking menu links gives a JavaScript error, because the jQuery Easing plugin is missing.
- The "Home" link points to `#top`, which does not exist.
- The newsletter box is not a real form, and the buttons do nothing.
- jQuery 3.2.1 and Bootstrap 3.3.7 are old and have known security issues.

See the full list in [docs/tasks/index.md](docs/tasks/index.md).

## AI / Agent docs

- [AGENTS.md](AGENTS.md) - rules and quick guide for AI assistants
- [docs/index.md](docs/index.md) - project documentation

## License

This repo has no LICENSE file, so no license is given for the custom code.
The included libraries keep their own licenses, as written in their file headers.
