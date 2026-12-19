# Wheelburrow Wattage Worker Outerer

A campervan 12V power planner. Plain HTML, no build step.

## Put it online with GitHub Pages
1. Create a new public repository on GitHub.
2. Upload every file in this folder to the top level of the repository (Add file > Upload files).
3. Go to Settings > Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. After a minute your app is at `https://YOUR-NAME.github.io/YOUR-REPO/`.

## Install on Android
Open that address in Chrome, then menu (three dots) > "Install app" (or "Add to Home screen").
It works offline after the first visit.

## Make a real APK (optional)
Go to https://www.pwabuilder.com, enter your GitHub Pages address, and choose Android.
PWABuilder gives you a package you can install or share.

## Updating
If you change any file, change `CACHE = 'wwwo-v1'` in `sw.js` to a new name (for example `wwwo-v2`)
so phones fetch the new version.

## Moving your data
Each phone keeps its own data. Use the Save tab to save a file, or copy the data, then load it on the other phone.
