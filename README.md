# Mosaic Puzzle Game

Mosaic is a responsive, installable image-puzzle game for desktop and mobile. Choose an artwork from the built-in gallery or upload your own JPG, PNG, or WebP photo, then put the picture back together.

## Live demo

Play Mosaic here: [https://puzzle-xi-five.vercel.app/](https://puzzle-xi-five.vercel.app/)

## About the game

- **Sliding Puzzle:** Move tiles into the empty space to restore the image. Use the arrow keys on a keyboard or tap adjacent tiles on a phone.
- **Swap / Drag:** Drag tiles into place, or click/tap two tiles to swap them.
- **Choose a challenge:** Play on Easy (3×3), Medium (4×4), or Hard (5×5) grids.
- **Track your game:** See your move count and elapsed time, and shuffle the board to start a new round.
- **Use helpful options:** Preview the reference image, toggle position hints and tile numbers, and turn sound effects on or off.
- **Play your way:** The layout supports touchscreens and desktop browsers, and the app can be installed on supported phones as a Progressive Web App (PWA).

## How to deploy and install

Vercel is recommended for hosting this static app.

1. Put the project files together in one folder, keeping `index.html`, `manifest.json`, and `sw.js` at the project root and the icons in the `icons` folder.
2. Make sure the app icons are available at `icons/icon-192.png` (192×192) and `icons/icon-512.png` (512×512). These icon files are included in this repository.
3. Upload the project to a GitHub repository.
4. In Vercel, choose **Add New → Project** and import the GitHub repository.
5. Deploy the site over HTTPS. This is a static site, so no build command is needed; serve the project root as the output directory.
6. Open the deployed HTTPS URL on your phone and install it:
   - **Android:** Open the URL in Chrome, tap the menu, then choose **Install app** (or **Add to Home screen**, depending on the device).
   - **iPhone:** Open the URL in Safari, tap **Share**, then choose **Add to Home Screen**.

## Run locally

Open `index.html` in a browser to try the game locally. For service-worker and PWA behavior, serve the project through a local web server or HTTPS; browsers do not enable these features for every `file://` page.
