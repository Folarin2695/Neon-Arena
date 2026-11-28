# Neon Arena — Android/PWA package

This package turns the supplied Neon Arena HTML game into an installable Progressive Web App (PWA).
It supports standalone launch and offline caching after the first successful load.

## Test it on your Android tablet
1. Upload the contents of this folder to a secure HTTPS host (for example, a static website host).
2. Open the hosted address in Chrome on Android.
3. Use Chrome's menu > Install app (or Add to Home screen, depending on the browser).
4. Open Neon Arena from the new home-screen icon and test both modes, score saving, and the bomb button.

A PWA must be served from HTTPS (or localhost) for installation/service workers. Opening index.html directly as a file will not enable full PWA installation/offline behavior.

## Preparing a Google Play release
This ZIP is the web app source package, NOT a signed Android App Bundle (AAB).
To create a Play Store upload file, use PWABuilder (https://www.pwabuilder.com/) with the HTTPS address of your hosted app, choose the Android package option, and follow its current signing/build steps. A parent or guardian should manage the Play Console developer account, identity checks, signing credentials, age-related requirements, and final submission.

Before publishing:
- Test on real Android devices and different screen sizes.
- Add a privacy policy if required by the Play Console declarations or any data practices.
- Complete the Play Console Data safety, content rating, target audience, and app access declarations truthfully.
- Check current Google Play testing and account requirements.
- Do not claim the app has been approved or published until Google confirms it.

## Included
- index.html — Neon Arena game
- manifest.webmanifest — installable app metadata
- service-worker.js — offline cache
- icons/ — app icons
