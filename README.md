# Study Casino

A mobile-friendly learning game with virtual play coins, a slot machine and roulette. **The coins have no real-world value.** The app does not accept deposits or pay out money.

## What's included

- `index.html` — the complete Study Casino app.
- `manifest.webmanifest` — installable-app metadata.
- `sw.js` — service worker for offline app-shell caching.
- `icons/` — app icons for browsers and iOS Home Screen.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing.

## Publish it with GitHub Pages (free)

1. Create a new repository on GitHub, for example `study-casino`.
2. Upload **all files and the `icons` folder**, keeping the folder structure unchanged.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then press **Save**.
6. Wait for GitHub Pages to publish. Your app URL will look like:
   `https://YOUR-USERNAME.github.io/study-casino/`

You do not need to run a build command. This is a static website/PWA.

## Install on iPhone

1. Open the published HTTPS URL in Safari.
2. Tap **Share**.
3. Choose **Add to Home Screen**.
4. Confirm with **Add**.

On Android, open the site in a supported browser and use **Install app** or **Add to Home screen**.

## Local testing

A service worker requires `localhost` or HTTPS. Opening `index.html` directly as a `file://` URL will not enable offline installation.

For local testing with Python installed, run this from the project folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Data and privacy

Progress is stored in the browser's `localStorage` on the device. There is no account system or server-side database. Clearing browser/site data can erase progress. Data is not automatically synchronized between devices.

The app loads the Bricolage Grotesque font from Google Fonts when online; system fonts are used if it cannot load.

## Updating the app

After changing files, commit and push them to GitHub. The service worker uses the cache name `study-casino-v1`. If you make a release that changes cached files, increment that name in `sw.js` (for example, `study-casino-v2`) so existing installations fetch the update.

## Important note

This is a Progressive Web App, not a native iOS App Store or Google Play Store package. Publishing to those stores requires a separate native packaging and review process.
