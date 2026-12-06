# Deployment

The site is static and runs on GitHub Pages at https://rent.dawidolko.pl (custom domain in [`CNAME`](https://github.com/dawidolko/Rent-App-Vue/blob/main/CNAME)).

## GitHub Actions: `Deploy to GitHub Pages`

File: [`.github/workflows/deploy.yml`](https://github.com/dawidolko/Rent-App-Vue/blob/main/.github/workflows/deploy.yml)

**Triggers**

- `push` to `main` or `master`
- `pull_request` targeting `main` or `master`
- `workflow_dispatch` (manual run)

**Jobs**

1. `build` (ubuntu-latest): checkout, Node 18 with npm cache, `npm ci`, `npm run build` (Vite build plus prerender), then upload `./dist` as the Pages artifact.
2. `deploy`: needs `build`, publishes the artifact with `actions/deploy-pages@v4` to the `github-pages` environment.

Permissions: `contents: read`, `pages: write`, `id-token: write`. Concurrency group `pages`, runs are not cancelled.

## Manual alternative

```bash
npm run deploy
```

This builds and pushes `dist/` to the `gh-pages` branch with the `gh-pages` package. It is a separate path from the Actions workflow; which one the live site uses depends on the repository's Pages source setting.

## Environment variables

| Name | Used in | Purpose |
| --- | --- | --- |
| `CHROME_PATH` | `scripts/prerender.mjs` | Optional path to the Chrome binary used for prerendering. Without it the installed `chrome` channel is used. |

The app itself reads no environment variables and the workflow uses no secrets.
