# Python 3.15.0 Docs Home: a design study

A single-page, reference-manual style homepage for the Python 3.15.0 documentation. It is dense, text-first and developer-oriented: white surfaces, a strong Python blue identity, a small yellow accent, square corners and thin dividers instead of shadows.

> **Unofficial.** This is a front-end design exercise, not the official Python website and not affiliated with the Python Software Foundation. Every link opens the real page on [docs.python.org](https://docs.python.org/3.15/).

**Live demo:** https://fabianoseara.github.io/python-docs-home/

![Screenshot of the homepage in light theme](images/screenshot-light.png)

| Light | Dark |
|---|---|
| ![Light theme](images/screenshot-light.png) | ![Dark theme](images/screenshot-dark.png) |

---

## Contents

- [What it is](#what-it-is)
- [Features](#features)
- [Design system](#design-system)
- [Page structure](#page-structure)
- [Accessibility](#accessibility)
- [Responsive behavior](#responsive-behavior)
- [Run it locally](#run-it-locally)
- [Deploy with GitHub Pages](#deploy-with-github-pages)
- [Project structure](#project-structure)
- [Customizing](#customizing)
- [Browser support](#browser-support)
- [What I learned](#what-i-learned)
- [Roadmap](#roadmap)
- [Credits and trademarks](#credits-and-trademarks)
- [License](#license)

---

## What it is

Documentation sites are tools people use under time pressure. This project explores what a documentation **home page** looks like when it is designed as a reference manual instead of a marketing page:

- the first screen answers *"where do I find X?"*, not *"why should I care?"*
- sections are a structured list with short descriptions and direct sub-links
- the content is dense but scannable, with clear hierarchy and no decoration for its own sake

It is one HTML file with embedded CSS and a small amount of JavaScript. There is no build step, no framework and no external request except the links you click.

## Features

**Navigation and tools**
- Header with a logo mark, "Python 3.15.0 documentation" title, **version menu** (dev, 3.15 down to 3.9, all versions) with status tags (stable, bugfix, security, end of life)
- **Language menu** with 11 locales (English, Spanish, French, Italian, Japanese, Korean, Polish, Brazilian Portuguese, Turkish, Simplified and Traditional Chinese)
- **Theme switcher**: Auto (follows the system), Light, Dark. The choice is remembered in the browser
- Breadcrumb strip with quick links to Index, Modules, Glossary and Search
- **Quick search** box that opens the official 3.15 search page with your query
- Menus open and close with a click, close on outside click, and close with **Esc**

**Content**
- Introduction to Python 3.15.0 with a link to *What's new*
- Eight key sections, each with a description and direct sub-links: Tutorial, Library Reference, Language Reference, Built-ins, Python Setup and Usage, HOWTOs, FAQs, Deprecations
- Packages and extensions: Installing, Distributing, Extending and Embedding, Python/C API
- **Quick reference** table of commonly used modules, grouped by task (data types, files and OS, concurrency, testing and tooling)
- Indices and tables: module index, general index, glossary, search, full table of contents
- Project information: reporting issues, contributing to docs, download, about, license, copyright
- Right rail with search, download, other versions and related sites (PEPs, PyPI, Developer's Guide)

## Design system

The visual rules follow the published design system for docs.python.org, adapted where the source gave no value.

| Token | Value | Use |
|---|---|---|
| Brand blue | `#0072AA` | Headings, links, top rule, primary button |
| Accent yellow | `#E6DB74` | Title bar, link underline, hover highlight |
| Background | `#FFFFFF` | Page surface |
| Divider | `#D9D9D9` | Thin borders instead of shadows |
| Status green | `#008000` | Used sparingly for status cues |
| Radius | `0` | No rounded corners anywhere |
| Spacing | 4px base | Multiples of 4 |
| Font | Avenir Next, falling back to Avenir, Segoe UI, system-ui | Headings and body |
| Mono font | `ui-monospace`, Menlo, Consolas | Inline code |

**Decisions made beyond the source** (it did not specify these):
- The dark theme palette (deep blue-gray surfaces, lighter blue for links, the same yellow accent)
- Surface tint for the breadcrumb strip and sidebar headers
- Focus ring style
- Code and monospace styling

**Contrast note.** Yellow on white has low contrast, so it is never used for text. It appears as an underline, a highlight behind hovered links (with dark text on top) and as a decorative bar.

## Page structure

```
Top rule (4px brand blue)
Header         logo mark, title, Version menu, Language menu, Theme switcher
Breadcrumb     Python > 3.15.0 Documentation > Contents    Index | Modules | Glossary | Search
Main (two columns)
  Left         Intro -> Documentation (8 sections) -> Packages and extensions
               -> Quick reference -> Indices and tables -> Project information
  Right rail   Quick search | Download | Other versions | Related
Footer         Unofficial notice and trademark note
```

## Accessibility

- Semantic landmarks: `header`, `nav`, `main`, `aside`, `footer`
- One `h1`, then `h2` and `h3` in order
- Visible keyboard focus on links, buttons, menu summaries and the search input
- Menus use native `<details>` and `<summary>`, so they work without JavaScript and with the keyboard
- Theme buttons use `aria-pressed`; the search input has an `aria-label`
- The theme respects `prefers-color-scheme` and `prefers-reduced-motion`
- Color is never the only signal: version status is written as text

This is a good-faith baseline, not a formal audit. A screen reader pass and an automated check (axe or Lighthouse) are on the roadmap.

## Responsive behavior

| Width | Layout |
|---|---|
| Above 860px | Two columns: content and a 250px right rail |
| 860px and below | Single column, rail moves under the content |
| 620px and below | Section lists become one column, menus align to the left edge |

The page never scrolls sideways; long link rows wrap.

## Run it locally

No install needed.

**Option 1: open the file.** Double-click `index.html`.

**Option 2: a local server** (closer to how GitHub Pages serves it):

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy with GitHub Pages

1. Push this repository to GitHub (branch `main`).
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then **Save**.
5. After about a minute the site is available at `https://<your-user>.github.io/python-docs-home/`.

## Project structure

```
python-docs-home/
├── index.html      The whole page: markup, CSS and JavaScript
├── README.md       This file
└── images/         Screenshots used in this README
    ├── screenshot-light.png
    └── screenshot-dark.png
```

## Customizing

All colors, fonts and the font stack are CSS custom properties at the top of the `<style>` block:

```css
:root {
  --brand: #0072AA;
  --accent: #E6DB74;
  --line: #D9D9D9;
  --font: "Avenir Next", "Avenir", "Segoe UI", system-ui, sans-serif;
}
```

- **Change the colors:** edit the variables. The dark theme has its own block below the light one.
- **Point to another version:** replace `/3.15/` in the links with another version (for example `/3.14/`).
- **Change the logo:** the mark is an inline SVG in the header. Replace it with your own.

## Browser support

Current versions of Chrome, Edge, Firefox and Safari. The page uses CSS custom properties, grid, flexbox and `<details>`. Avenir Next is used when installed (macOS and iOS); other systems fall back to Segoe UI or the system font.

## What I learned

- Building a layout from a written design system: turning tokens into CSS variables, and deciding what to do where the system is silent
- Designing a light and dark theme with the same variables, including contrast problems (yellow on white)
- Using native `<details>` for menus instead of a script
- Making a dense page readable on a phone
- Publishing a static site with GitHub Pages

This project was built with the help of Claude (an AI assistant) as part of my learning path in software development, and I reviewed and adapted the result.

## Roadmap

- [ ] Add real screenshots (light, dark, mobile) to `images/`
- [ ] Run Lighthouse and axe, and fix what they report
- [ ] Add a skip-to-content link
- [ ] Keyboard arrow navigation inside menus
- [ ] Client-side filter for the quick reference table
- [ ] Optional print stylesheet

## Credits and trademarks

- Content structure and link targets are based on the public Python documentation at [docs.python.org](https://docs.python.org/3.15/).
- Visual direction is based on the docs.python.org design system.
- **Python** and the Python logos are trademarks of the [Python Software Foundation](https://www.python.org/psf-landing/). This project uses a neutral placeholder mark and does not include the Python logo. It is not endorsed by or affiliated with the PSF.

## License

The code in this repository is released under the [MIT License](https://opensource.org/license/mit). Add a `LICENSE` file with your name and the year before publishing if you want it to apply formally. The Python documentation and trademarks remain the property of their owners.

---

Made by [Fabiano Seára](https://github.com/FabianoSeara)
