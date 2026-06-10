# Tomlin Agency Mobile CRM

This is the standalone mobile CRM app for GitHub Pages.

## Files

- `index.html` - the app
- `tomlin-mobile-crm.webmanifest` - install metadata for phones
- `tomlin-mobile-crm-sw.js` - offline support
- `tomlin-crm-icon.svg` - home screen icon

## Publish With GitHub Pages

1. Go to [github.com](https://github.com).
2. Create a new repository.
3. Name it something like `tomlin-mobile-crm`.
4. Keep it **Public** if you want free GitHub Pages hosting.
5. Click **Create repository**.
6. Upload these files into the repo:
   - `index.html`
   - `tomlin-mobile-crm.webmanifest`
   - `tomlin-mobile-crm-sw.js`
   - `tomlin-crm-icon.svg`
7. Commit the files.
8. Go to **Settings**.
9. Go to **Pages**.
10. Under **Build and deployment**, choose:
    - Source: `Deploy from a branch`
    - Branch: `main`
    - Folder: `/root`
11. Click **Save**.

GitHub will give you a live app link like:

`https://YOUR-USERNAME.github.io/tomlin-mobile-crm/`

## Install On Phone

If you already installed an older version that opens a 404 page, delete that home-screen icon first.

On iPhone:

1. Open the GitHub Pages link in Safari.
2. Tap the share button.
3. Tap **Add to Home Screen**.
4. Name it `Tomlin CRM`.

On Android:

1. Open the GitHub Pages link in Chrome.
2. Tap the three-dot menu.
3. Tap **Install app** or **Add to Home screen**.

## Data

This app stores CRM data on the phone/browser using local storage.

Use **Export Backup** inside the app to save a JSON backup of your CRM data.

## Fix For 404 After Installing

The app must be opened from the exact GitHub Pages URL, usually:

`https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

The files must sit at the top level of the repo:

- `index.html`
- `tomlin-mobile-crm.webmanifest`
- `tomlin-mobile-crm-sw.js`
- `tomlin-crm-icon.svg`
- `README.md`

After replacing files in GitHub, wait 2-5 minutes, delete the old phone home-screen icon, then open the GitHub Pages URL again and add it back to the home screen.
