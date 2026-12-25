# Rent App

![Rent App: a picture of the project above a band with its logo, its name and rent.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Rent-App-Vue/images/banner.jpg)

Rent App is a demonstration of choosing a flat on the building itself, made with Vue 3 and TypeScript. Click a floor and the ones above it lift off, click a flat and see its plan, price and state.

The building, its address, the 36 flats, their prices and states are invented, and every page says so. Nothing can be bought, rented or booked. What is counted is real: areas, plans, the drawing, prices and hours of sun come from one data set in metres, see [[Building Data|Building-Data]].

**Live demo:** https://rent.dawidolko.pl (English) and https://rent.dawidolko.pl/pl/ (Polish)

**Version described here:** 2.0.0, see the [changelog](https://github.com/dawidolko/Rent-App-Vue/blob/main/CHANGELOG.md).

## Features

- Interactive building with seven floors: lit windows for free flats, a view from two corners, light and shadow by hour and season; everything also works from buttons beside it
- A page for every flat: plan with sizes, rooms, hours of sun, costs, similar flats, a version for the printer
- Filters by offer, price, area, rooms, floor, side of the world, outdoor space and condition; the address keeps them
- Saved flats and a comparison of up to three flats with plans at one scale
- Mortgage calculator with equal and falling instalments, extra payments, a schedule by year and the formula; the visitor types the rate, and the site knows no bank
- One-time costs of buying a flat in Poland, with links to the acts, and four guides
- English and Polish, light and dark theme, an accessibility panel, web app manifest and service worker

![The third floor open, with the plan and the price of flat 3.02](https://raw.githubusercontent.com/dawidolko/Rent-App-Vue/main/docs/screenshots/floor.webp)

![The list of flats with filters](https://raw.githubusercontent.com/dawidolko/Rent-App-Vue/main/docs/screenshots/flats.webp)

![Three flats next to each other at one scale](https://raw.githubusercontent.com/dawidolko/Rent-App-Vue/main/docs/screenshots/compare.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/Rent-App-Vue/blob/main/package.json):

| Area | Packages |
| --- | --- |
| Framework | Vue 3.5, `@vue/server-renderer` |
| Build | Vite 8, `@vitejs/plugin-vue`, TypeScript 5.9 |
| Guides, during the build only | `marked` |
| Checks | `vue-tsc`, ESLint 10, `eslint-plugin-vue`, `typescript-eslint`, the test runner of Node.js |
| Styles and controls | Plain CSS with variables, own components in `src/components/ui` |
| Hosting | GitHub Actions and GitHub Pages |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Building Data|Building-Data]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT. The font and the icons keep their own licences, see [`CREDITS.md`](https://github.com/dawidolko/Rent-App-Vue/blob/main/CREDITS.md).
