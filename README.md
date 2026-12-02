# DealDesk

A lightweight toolkit for independent creators and UGC creators.

## Features
- Creator rate estimator with content, production-effort, usage-rights and exclusivity inputs.
- Brand quote builder with a live preview and text download.
- Personalised brand outreach email draft generator.
- Local deal tracker with CSV export.

## Run locally
Open `index.html` in a modern browser. No build step or external runtime dependencies are required.

## Privacy and limitations
The deal tracker stores entries in the current browser's local storage. Data is not synced between devices and can be lost if browser data is cleared. Export a CSV backup regularly. The pricing calculator provides illustrative estimates only; it is not a market-rate guarantee. Users should agree scope, rights, exclusivity and payment terms in writing.

## Deploy
A GitHub Actions workflow deploys the site to GitHub Pages on pushes to `main`. In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions** if it is not already configured. Confirm the deployment in the Actions tab before sharing the Pages URL.
