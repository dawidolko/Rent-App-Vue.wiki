# Rent App

Rent App is a one-page flat-finder built with Vue 3: a project slider, an apartment filter panel, project cards and an "about" section. Floor, area and price are range sliders; project, finishing standard and completion deadline are dropdowns. Every active criterion shows up as a labelled chip that can be cleared on its own, or all at once with "Clear All".

It is a frontend-only demo. There is no backend: the apartment cards, project cards and counts are written directly into the components.

**Live demo:** https://rent.dawidolko.pl

## Features

- Range sliders for floor (1-16), area (24-160 m²) and price, built on `@vueform/slider` (noUiSlider underneath)
- Dropdowns for project, finishing standard and deadline (`vue-select`)
- Active-filter chips with a per-chip clear and a "Clear All" button; the mobile "Filter" button shows how many filters are on
- An "Advanced Filter" toggle that hides the less common controls
- Reusable cards: `FlatCard` for apartments, `ProjectCard` for projects
- SVG icons imported as files from `src/components/icons`
- A build step that prerenders the page to static HTML and writes `sitemap.xml`
- Skip link, focus outlines, reduced-motion support and an accessibility panel (`public/a11y/`)

## Tech stack

From [`package.json`](https://github.com/dawidolko/Rent-App-Vue/blob/main/package.json):

| Area | Packages |
| --- | --- |
| Framework | Vue 3 (`^3.2.38`) |
| Build | Vite 3, `@vitejs/plugin-vue`, Sass |
| UI controls | `@vueform/slider`, `nouislider`, `vue-select` 4 beta |
| Prerender | `playwright-core` (drives an installed Chrome) |
| Lint / format | ESLint 8, `eslint-plugin-vue`, Prettier |
| Publishing | GitHub Actions Pages workflow, `gh-pages` |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT. The DM Sans font keeps its own SIL OFL licence, see [`CREDITS.md`](https://github.com/dawidolko/Rent-App-Vue/blob/main/CREDITS.md).
