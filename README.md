# Exon11 website

Static site for Exon11, hosted on GitHub Pages.

Downloads: https://sourceforge.net/projects/exon11/

## Deploy
1. Push these files to the `main` branch of a GitHub repo.
2. Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` publishes the site on every push.

## Edit links
Links live in the `ISO` and `BUILDER` variables near the bottom of `index.html`.
