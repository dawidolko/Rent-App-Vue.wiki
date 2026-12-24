# Architecture

A static site built with Vite and Vue. Every page is written as HTML in both languages during the build, and a client script takes it over in the browser.

## Folder structure

```text
Rent-App-Vue/
├── vite.config.ts          # development server that draws pages on request, client and server builds
├── public/                 # copied as it is: font, icons, share pictures, a11y and support widgets, sw.js, CNAME
├── scripts/
│   ├── prerender.mjs       # writes every page, sitemap.xml, robots.txt and llms.txt
│   ├── serve.mjs           # serves dist/ the way GitHub Pages does
│   ├── check-export.mjs    # reads the built pages and fails when one breaks a rule
│   ├── check-browser.mjs   # clicks through the built site in a local Chrome, with axe
│   ├── render-images.mjs   # share pictures, icons and screenshots
│   └── fonts.py            # makes the font subset
├── src/
│   ├── client.ts           # entry point in the browser
│   ├── App.vue             # header, note about the demonstration, page, footer
│   ├── lib/                # logic without a page
│   ├── content/            # en.ts, pl.ts and the guides in Markdown
│   ├── components/         # building, plan, cards, filters, chart; controls are in ui/
│   ├── pages/              # one component for each kind of page
│   ├── server/             # used only during the build: page list, titles, structured data
│   └── styles/             # plain CSS with variables for both themes
└── tests/                  # building, numbers, list, content
```

## Main modules

| File in `src/lib` | What it does |
| --- | --- |
| [`building.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/building.ts) | The flats as rooms in metres; areas, prices, windows, furniture |
| [`view.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/view.ts) | Turns metres into SVG paths of the house, open floors and the shadow |
| [`sun.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/sun.ts) | Position of the sun and the hours it reaches a window |
| [`label.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/label.ts) | Places room names away from furniture and doors |
| [`loan.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/loan.ts) | Instalments, schedule and one-time costs of buying |
| [`list.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/list.ts) | Filters, order and their form in the address |
| [`routes.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/routes.ts) | Every address in both languages |
| [`store.ts`](https://github.com/dawidolko/Rent-App-Vue/blob/main/src/lib/store.ts) | Saved flats, comparison and theme in local storage |

How the first three work together is described in [[Building Data|Building-Data]].

## Build flow

```mermaid
flowchart LR
  L[src/lib<br>building, view, sun, loan] --> V[src/pages<br>src/components]
  T[src/content<br>texts and guides] --> V
  V -->|vite build| B[dist/assets<br>scripts and styles]
  V -->|vite build --ssr| R[.ssr/index.js]
  B --> P[scripts/prerender.mjs]
  R --> P
  P --> O[dist/<br>HTML, sitemap.xml, robots.txt, llms.txt]
  O --> G[GitHub Pages]
```

No browser is needed for the build. The browser loads the code of one kind of page and the texts of one language.

## Addresses

English pages start at `/`, Polish ones at `/pl/`. A flat has the address `/flats/3-02/` or `/pl/mieszkania/3-02/`. On the home page `#floor-3` opens a floor and `#3-02` a flat. A comparison can be sent as `/compare/?flats=3-02.4-01`.

Pages of single flats and of saved flats are marked `noindex` and are not in the sitemap, because the flats are not real offers.
