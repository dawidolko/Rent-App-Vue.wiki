# FAQ

### Why does the list not change when I move a slider?

The filters only drive the chips. `Filter.vue` always renders the same two `FlatCard`s and a hard-coded "963 apartments found" label. There is no data set to filter; it is a UI demo.

### `npm run build` fails with a browser error. Why?

The build runs `scripts/prerender.mjs`, which launches Chrome through `playwright-core`. It does not download a browser. Install Google Chrome or point `CHROME_PATH` at a Chrome/Chromium binary. `npm run dev` does not need a browser.

### The build fails with "has N h1 elements". What does that mean?

The prerender step checks that each route renders exactly one `<h1>` and exits with code 1 if not. Keep a single `<h1>` on the page when you change components.

### Which port does the dev server use?

Port 8080 with `host: true` (set in `vite.config.js`), so it is also reachable from other devices on your network. `npm run preview` uses port 4173.

### Does `npm run lint` change my files?

Yes. The script passes `--fix`, so ESLint and the Prettier config rewrite files in place.

### Which Node version should I use?

The README says Node.js 18 or newer and the workflow builds on Node 18. There is no `engines` field or `.nvmrc`.

### Does the deploy workflow run on pull requests?

Yes. It triggers on `pull_request` to `main`/`master` as well as on push, and the `deploy` job has no branch condition.

### Can I load external images or scripts?

Not without editing `index.html`. A Content-Security-Policy meta tag limits scripts, images, fonts and connections to `'self'` (plus `data:` for images and fonts).

### Where do I change the page title or description?

In `scripts/routes.mjs`. The prerender step writes those values into the built `index.html`, replacing the ones in the source `index.html`.
