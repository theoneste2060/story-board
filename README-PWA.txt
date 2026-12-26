Sticky Story Board - PWA version for story-boardme.netlify.app
===============================================================
Installable app: works offline, installed from the browser home-screen /
desktop with its own icon and window (standalone, no address bar).

WHAT'S INSIDE
  index.html            the board + PWA meta tags + service-worker registration
  manifest.webmanifest  app name/icons/display (installability)
  sw.js                 offline cache (service worker, cache: story-board-v1)
  icons/                app icons 192 / 512 / maskable-512 (pinned sticky note)

DEPLOY THE UPDATE TO THE SAME NETLIFY SITE (keep the same URL)
  1. Download story-board-pwa.zip (this file's zip).
  2. Open https://app.netlify.com -> Sites -> story-boardme -> Deploys.
  3. Drag story-board-pwa.zip onto the manual-deploy drop area on that page.
     (Do NOT use the Netlify Drop home page - that creates a brand-new site.)
  4. Wait for "Published", then hard-refresh the site once (Ctrl+Shift+R).
  Your existing stickies are saved in the browser for this site address,
  so a redeploy does not erase them.

INSTALL IT AS AN APP
  - Desktop Chrome/Edge: install icon in the address bar, or menu -> Install
  - Android Chrome: menu -> Install app (or "Add to Home screen")
  - iPhone/iPad Safari: Share -> Add to Home Screen

NOTES
  - First visit needs internet once (to cache the offline shell).
  - Notes always save on the device (localStorage) - offline included.
  - Sync to your home TrackGuard server still uses the board's Sync settings;
    browsers block an HTTPS page calling an http://192.168... server, so for
    sync from the installed PWA the server needs a public HTTPS address
    (e.g. Cloudflare Tunnel). On home Wi-Fi the desktop/mobile apps sync as before.
