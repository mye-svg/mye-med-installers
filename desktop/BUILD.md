# MYE_N Windows build - recovered source (v9.0.23)

Recovered from the shipped installer (resources/app.asar) on 2026-12-04.
Contains: main.js, preload.js, package.json, assets/ (icons), node_modules (runtime deps).

## Not present in the asar (supplied here / must be reviewed)
- devDependencies (electron + electron-builder) - added to package.json.
- electron-builder config - reconstructed as the "build" section of package.json
  (appId com.myemed.desktop comes from the shortcut code in main.js; nsis target;
  icon assets/icon.ico). The original config file was not shipped inside the app.

## Build
    npm install
    npx electron-builder --win --x64

## Update feed
main.js hardcodes the feed URL via autoUpdater.setFeedURL:
    https://github.com/mye-svg/mye-med/releases/download/win-latest
Change it (and the publish block) to the new installers repo before building:
    https://github.com/mye-svg/mye-med-installers/releases/download/win-latest
