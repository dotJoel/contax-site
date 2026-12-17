# Contax teaser

A one-page introduction to Contax. The feed is illustrative and uses fictional posts. This repository contains only the teaser; it does not build or connect to the app.

## Preview locally

Open `docs/index.html` in a browser. No install, build, or network access is required. To preview over HTTP instead, run `python3 -m http.server 8000 --bind 127.0.0.1 --directory docs` and open <http://127.0.0.1:8000/>.

## Publish

In **Settings → Pages**, use **Deploy from a branch** with `main` and `/docs`. The empty `docs/.nojekyll` file tells GitHub Pages to serve the files as-is. Changes merged into `main` are published to <https://dotjoel.github.io/contax-site/>.
