# ee-arch-example1

Battery electric vehicle architecture example modeled with Arction (Schema 1.2).

## GitHub Pages Deployment

This repository publishes its interactive Arction Web Architecture Explorer via `.github/workflows/deploy-pages.yml`, which calls the reusable workflow `auto-ee-arch/arction/.github/workflows/reusable-deploy-pages.yml`.

Before the first deployment:

1. Ensure `ghcr.io/auto-ee-arch/arction-pages:latest` has been published from `auto-ee-arch/arction` (via a `v*` release tag or manual dispatch of `publish-pages-image.yml`).
2. In this repository's GitHub settings, set **Settings -> Pages -> Source** to **GitHub Actions**.
3. In **Settings -> Environments -> `github-pages`**, allow both `main` and `v*` tags to deploy.
