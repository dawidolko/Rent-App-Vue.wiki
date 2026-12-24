# Getting Started

## Prerequisites

- Node.js 22.18 or newer (`engines` in `package.json`); the workflow uses Node.js 24
- npm

A browser is needed only for `npm run test:browser` and `npm run images`.

## Clone and install

```bash
git clone https://github.com/dawidolko/Rent-App-Vue.git
cd Rent-App-Vue
npm install
npm run dev       # http://localhost:5173
```

## Scripts

From [`package.json`](https://github.com/dawidolko/Rent-App-Vue/blob/main/package.json):

| Command | What it does |
| --- | --- |
| `npm run dev` | Vite development server; pages are drawn on every request |
| `npm run build` | Client build, server build, then `scripts/prerender.mjs`; output in `dist/` |
| `npm run preview` | Serves `dist/` on http://localhost:4173 |
| `npm run typecheck` | Types, `vue-tsc --noEmit` |
| `npm run lint` | ESLint for `src`, `scripts` and `tests` |
| `npm test` | Unit tests with the test runner of Node.js |
| `npm run test:export` | Reads the built pages in `dist/`: titles, links, languages, structured data, sitemap |
| `npm run verify` | Types, lint, tests, build and the check of the built pages, in this order |
| `npm run test:browser` | Clicks through the built site and runs axe |
| `npm run images` | Draws the share pictures, icons and screenshots again |

Run `npm run verify` before a pull request. The workflow runs the same command.

## Tools for the browser checks and pictures

`test:browser` and `images` read their tools from the environment, because the site itself does not depend on them:

| Name | Value |
| --- | --- |
| `PLAYWRIGHT` | Path to `playwright-core/index.mjs` |
| `CHROME` | Path to a Chrome or Chromium binary |
| `AXE` | Path to `axe.min.js`, for `test:browser` |
| `PYTHON` | Python with Pillow, for `images` |

```bash
npm run build
PLAYWRIGHT=/path/to/playwright-core/index.mjs CHROME=/path/to/chrome AXE=/path/to/axe.min.js npm run test:browser
```
