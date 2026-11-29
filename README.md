# OpenClaims

A public registry of verified AI evaluation claims.

Live at [openclaims.global](https://openclaims.global). Today the site is a single placeholder page in `public/`.

## Deploy

Every push to `main` deploys `public/` to the Cloudflare Pages project `openclaims` (`.github/workflows/deploy.yml`):

- **build** has no secrets and uploads `public/` as an artifact.
- **deploy** runs on `main` only, in the `production` environment. It installs nothing from the repo except wrangler, pinned exactly in `.github/deploy-tools/` and installed with `--ignore-scripts`. It refuses a site that would run code on Cloudflare (`_worker.js`, `_routes.json`, `functions/`, symlinks). `CLOUDFLARE_API_TOKEN` is the environment's secret, and only the deploy step sees it.

Nothing deploys from a laptop. Changes go through pull requests, and `.github/CODEOWNERS` requires a review from `@OpenMined/web-publish-owners`.
