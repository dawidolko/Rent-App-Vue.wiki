# Deployment

The site is static and runs on GitHub Pages at https://rent.dawidolko.pl (custom domain in [`public/CNAME`](https://github.com/dawidolko/Rent-App-Vue/blob/main/public/CNAME), which the build copies into `dist/`).

## GitHub Actions: `Deploy to GitHub Pages`

File: [`.github/workflows/deploy.yml`](https://github.com/dawidolko/Rent-App-Vue/blob/main/.github/workflows/deploy.yml)

**Triggers**

- `push` to `main`
- `pull_request`
- `workflow_dispatch` (manual run)

**Jobs**

1. `build` (ubuntu-latest): checkout, Node 24 with npm cache, `npm ci`, `npm run verify` (types, lint, tests, build, check of the built pages), then upload `dist` as the Pages artifact.
2. `deploy`: needs `build`, publishes the artifact with `actions/deploy-pages@v5` to the `github-pages` environment.

A pull request runs only the checks; nothing is uploaded or published. When a check fails, the site stays as it was. The browser checks (`npm run test:browser`) are not part of the workflow and are run locally.

Permissions: `contents: read` for the workflow, `pages: write` and `id-token: write` only for `deploy`. Concurrency: one group for each branch or pull request, and a newer run cancels the older one.

The repository's Pages source must be set to **GitHub Actions** (Settings > Pages > Source).

## Environment variables

The build reads no environment variables and the workflow uses no secrets. The variables of the local browser tools are listed in [[Getting Started|Getting-Started]].

## After a release

The service worker fetches pages from the network first, so a new version appears without clearing the cache. To drop all old caches, raise `VERSION` in [`public/sw.js`](https://github.com/dawidolko/Rent-App-Vue/blob/main/public/sw.js).
