# Mosaic Puzzle

A responsive sliding and image-swap puzzle. Choose from six generated artworks or upload a JPG, PNG, or WebP photo. Play on 3×3, 4×4, or 5×5 boards.

## Run locally

There is no build step or package installation. Open `index.html` in a browser to play. To test the install prompt and service worker, serve the folder from `localhost` (service workers are disabled for `file://` pages), or deploy it to an HTTPS host.

## Deploy to Vercel

1. Import this folder's Git repository in Vercel.
2. Use the project root as the output directory. No build command is required.
3. Deploy. The site is a static application and Vercel provides HTTPS automatically.

## Install

- **Android / desktop Chromium:** Open the deployed site and use the browser's Install option. Where the browser exposes the install prompt, Mosaic also shows an Install button.
- **iPhone / iPad:** Open the site in Safari, tap **Share**, then **Add to Home Screen**.

The manifest and supplied 192×192 and 512×512 icons are in the project root and `icons/`. The service worker caches the app shell and displays `offline.html` when navigation cannot reach the network. Styling and the Inter font currently load from Tailwind CDN and Google Fonts, so the full game is **not guaranteed to work offline**.
