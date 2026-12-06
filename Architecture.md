# Architecture

## Folder structure

```text
Rent-App-Vue/
├── index.html              # HTML shell, CSP meta tag, loads the a11y panel
├── vite.config.js          # alias @ -> /src, dev server on port 8080
├── public/                 # copied as-is: a11y panel, images, robots.txt, llms.txt, 404.html
├── scripts/
│   ├── prerender.mjs       # renders the built page in headless Chrome, writes static HTML + sitemap.xml
│   └── routes.mjs          # site origin, route list, titles, descriptions, JSON-LD
└── src/
    ├── main.js             # creates the app, registers <v-select>, loads main.scss
    ├── App.vue             # skip link, Header, Main, footer
    ├── components/
    │   ├── Header.vue      # navigation, opens SideMenu
    │   ├── Main.vue        # <main>: Slider, Filter, Projects, About
    │   ├── Slider.vue      # hero gallery
    │   ├── Filter.vue      # sliders, dropdowns, filter chips, flat list
    │   ├── Projects.vue    # project cards
    │   ├── About.vue
    │   ├── subforms/       # FlatCard, ProjectCard, SideMenu
    │   └── icons/          # SVG icons
    └── assets/             # images, DM Sans font, SCSS (base, main, select, slider, checkboxes)
```

## Main modules

- **`Filter.vue`** holds all filter state in `data()`: `selected` (project, finish, deadline), `sliderValue` (floor, area, price) and `checkedFlats`. Before each update, `getFilters()` turns every non-default value into a chip (`{ name, value }`). `clearValue(name)` resets one criterion to its default and `clearValues()` resets all of them.
- **`FlatCard.vue`** and **`ProjectCard.vue`** are presentational cards that take props (`text`, `color`, `flats` and so on).
- **`Header.vue` / `SideMenu.vue`** handle the navigation and the side menu.

The filter state is not connected to the list: `Filter.vue` renders two fixed `FlatCard`s and a fixed "963 apartments found" label, whatever the filters are set to.

## Build flow

```mermaid
flowchart LR
  A[src/ Vue SFCs] -->|vite build| B[dist/ client bundle]
  B -->|scripts/prerender.mjs| C[headless Chrome renders /]
  C --> D[dist/index.html with real markup + head tags]
  C --> E[dist/sitemap.xml]
  D --> F[GitHub Pages]
  E --> F
```

`prerender.mjs` serves `dist/` on a random local port and blocks every request to other origins. For each route in `routes.mjs` it scrolls the page once, then saves the rendered HTML and inline CSS together with the title, description, canonical, Open Graph, Twitter and JSON-LD tags. The build fails if a route does not have exactly one `<h1>`. `routes.mjs` lists only `/`, and `notFound` is `null`, so no `404.html` is generated (the static `public/404.html` is copied instead).
