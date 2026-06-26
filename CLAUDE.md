# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"Turning Feedback Into Medicine" — an interactive Nonviolent Communication (NVC) training tool with 6 modules. Built as a single-file React app with no build step.

## Architecture

Everything lives in **`index.html`** — a self-contained HTML file with inline JSX:

- **React 18** + **ReactDOM** via unpkg CDN (UMD builds)
- **Babel standalone** (pinned to v7.24.0) for in-browser JSX transpilation (`<script type="text/babel">`)
- **Tailwind CSS** via CDN
- **Lucide React** icons via unpkg UMD bundle (pinned to v0.263.1). Exposed as `LucideReact` global; requires `window.react = window.React` alias set before loading.
- Single root component `NVCTrainingSystem` rendered into `<div id="root">`

There is no `package.json`, no build step, no bundler. To develop, edit `index.html` and open it in a browser.

## Deployment

- **GitHub Pages** (legacy mode): deploys from `main` branch, root `/`
- **Live URL**: https://jackdancy.github.io/nvc-training/
- Push to `main` triggers automatic deployment

## Other Files

- `NVC Artifact.html` — original artifact from colleague (reference only, not deployed)
- `extracted_code.jsx` — intermediate extraction used during initial setup (not deployed)
- Only `index.html` is tracked in git

## CDN Dependency Notes

Pin CDN dependencies to specific versions to avoid breakage. Unpinned versions have caused site outages twice: Lucide removed their UMD bundle, and a newer Babel standalone broke in-browser transpilation with import statement errors.
