# Time Voyage

The web version of Time Voyage, the boat and time-travel history game: the same game as the Android
tablet app, built as a web page that installs like an app (on a tablet or a computer) and plays
without internet.

**Play it at https://amdelaney95-ux.github.io/Time-Voyage/**

It's hosted the same way as Captain's Count, Witchy Words, Rummikub and Hand & Foot: GitHub Pages,
from the `main` branch, with `index.html` at the top of the repo. Nothing here is written by hand:
it's all built from the game's project folder (`time-voyage`), so change the project, not this repo.

This is v0.47.0, with 1181 of your recordings.

---

## Install it

- **Android tablet or phone (Chrome):** open the address above, then the menu (⋮) → **Install
  app** (or **Add to Home screen**). Or: Grown-ups → *The web app* → **Install Time Voyage**.
- **Computer (Chrome or Edge):** open the address and click the install icon at the right end of
  the address bar (or find *Install* in the browser menu). It gets its own window and a Start menu
  icon; **F11** makes it full screen.
- **iPad (Safari):** open the address, tap **Share** → **Add to Home Screen**.

Open it once with internet after installing. It saves the game and all the recordings (about
68 MB) on the device, and from then on it plays without internet. Grown-ups → *The web
app* shows how far the saving has got.

## Updating it

Double-click **`build-pwa.bat`** in the `time-voyage` project folder. It builds the game into the
`Time Voyage PWA` folder next to the project (a copy of this repository; the first run downloads
it), shows what changed and asks before uploading. The website updates a minute or two later, and
an installed copy picks up the new version the next time it's opened with internet. New
recordings in the project's `public\assets\audio` folder are included automatically.

## Things to know

- **Progress is saved in the browser** on that device. It's separate from the Android app's progress.
- **Sound:** browsers don't allow sound until the screen has been tapped (or clicked) once, so the
  very first line may be silent. Lines without a recording use the device's own voice.
- **The back button** (or back swipe) steps back one screen; on the title screen it leaves the game.
- **The screen stays on** while the game is showing, like the tablet app.

---

## How it's built

| File | What it is |
|---|---|
| `index.html` | The whole game apart from the recordings: code, drawings, words and sources. Built by `scripts/build-www.mjs` and `scripts/build-pwa.mjs` in the project |
| `assets/audio/` | The recordings. The game asks for each one with `?v=` and a fingerprint of the file, so a new take is downloaded again and an unchanged one never is |
| `assets/fonts/` | Baloo 2 and Nunito, so it looks right without internet |
| `sw.js` | Offline support (the notes at its top say how). Built from `src/pwa/sw.js` |
| `manifest.webmanifest`, `icons/` | Name, colours and icons for installing. It has no `id` on purpose: on the shared amdelaney95-ux.github.io address, `"id": "./"` would give every app there the same one |
| `.nojekyll`, `.gitattributes` | GitHub Pages serves the files as they are, and Git keeps them byte for byte |
