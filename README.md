# materials-csds

[![lite-badge](https://jupyterlite.rtfd.io/en/latest/_static/badge.svg)](https://ucb-dsus-adopters.github.io/materials-csds/)

Data C88C public materials, runnable in the browser with JupyterLite + Xeus Python.

## What is included

- Labs: `lab/` (served at the root of the JupyterLite file browser as `lab00/`, `lab01/`, …)
- Landing page with lecture videos, slides, and labs by module: `.github/landing/index.html`
- Local filesystem access via `jupyterlab-filesystem-access` (sidebar folder icon; Chromium-based browsers only)

## How it is built

- `.github/kernel-environment.yml`: the in-browser kernel (xeus-python + `otter-grader-base`). `sqlite3`, used in Lab 11, is
  part of the kernel's Python build.
- `.github/build-environment.yml`: the conda environment CI builds the site with. Frontend extensions go here.
- `.github/workflows/deploy.yml`: builds on every push to `main` and deploys to GitHub Pages.

Site files live under `.github/` so students who nbgitpuller this repo onto a hub only see `lab/`.

The workflow deploys with GitHub Actions, so the repo's Pages source must be set to **GitHub Actions**
(Settings → Pages).

## Run locally

From a clean environment created from `.github/build-environment.yml`, plus `micromamba`:

```bash
jupyter lite build --contents lab --output-dir dist --XeusAddon.environment_file=.github/kernel-environment.yml
cp .github/landing/{index.html,cs88-logo.png,data88c-banner.png} dist/
python -m http.server --directory dist 8000
```

Then visit `http://127.0.0.1:8000/`.
