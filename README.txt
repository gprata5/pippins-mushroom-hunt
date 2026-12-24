Pippin's Mushroom Hunt - installable web app
=============================================

A Christmas present for Vicky (and Pippin), from Gem.

Files (all at the top level, upload them together):
  index.html             the game
  manifest.webmanifest   app name, colours and icons
  sw.js                  service worker that saves everything for offline play
  icon-192.png, icon-512.png, icon-maskable-512.png   home-screen icons
  apple-touch-icon.png   iPhone/iPad home-screen icon
  README.txt             this file

Hosting on GitHub Pages:
  1. Create a new public repository (suggested name: pippins-mushroom-hunt).
  2. Add file > Upload files, select all the files above (not the folder), Commit changes.
  3. Settings > Pages > Deploy from a branch > main, /(root) > Save.
  4. After a minute or two it is live at
     https://YOUR-USERNAME.github.io/pippins-mushroom-hunt/

Installing:
  iPhone/iPad (Safari): Share > Add to Home Screen.
  Android (Chrome): tap Install on the banner.
  Once opened once, it works offline.

Updating later:
  Upload the changed files (same names), then open sw.js and change
  VERSION = 'v1' to 'v2' (and so on) so installed copies pick up the update.

Progress (walks, field guide, latte scores) is saved on each device.
