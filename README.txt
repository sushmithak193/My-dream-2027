MY DREAM 2027 — PWA PACKAGE

This is a Progressive Web App package. It must be hosted on an HTTPS website before Chrome can offer a proper Install app option.

Files:
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline app-shell cache
- icons/: app icons

After hosting the folder contents at the root of an HTTPS site, open that URL in Android Chrome, open the three-dot menu, and choose Install app (or Add to Home screen if Install app is not shown).

Note: this service worker enables app-shell/offline loading. It does not provide reliable push notifications while the app is closed. That requires a push service and server-side setup.
