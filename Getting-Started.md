# Getting Started

## Prerequisites

- Node.js and npm. The README asks for Node.js 18 or newer, and the deploy workflow builds on Node 18. `package.json` has no `engines` field.
- Google Chrome installed locally, or a browser path in `CHROME_PATH`. `npm run build` runs a prerender step that launches Chrome through `playwright-core` (no browser is downloaded).

## Clone and install

```bash
git clone https://github.com/dawidolko/Rent-App-Vue.git
cd Rent-App-Vue
npm install
```

## Scripts

From [`package.json`](https://github.com/dawidolko/Rent-App-Vue/blob/main/package.json):

```bash
npm run dev       # Vite dev server (port 8080, listens on all interfaces)
npm run build     # vite build, then node scripts/prerender.mjs
npm run preview   # serve the build on port 4173
npm run lint      # ESLint over .vue/.js/.jsx/.cjs/.mjs, with --fix
npm run deploy    # build, then publish dist/ with gh-pages
```

There is no test script.

## Using a specific browser for the build

```bash
CHROME_PATH="/path/to/chrome" npm run build
```

Without `CHROME_PATH`, the prerender script asks Playwright for the installed `chrome` channel.
