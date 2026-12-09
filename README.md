# Atomic — Minimalist Habit & Glow Up Tracker

A zero-dependency, single-file habit tracker inspired by the core principles of *Atomic Habits*. It includes a dedicated Glow Up mode, synthesized sound effects, and celebratory animations.

## Live demo

After enabling GitHub Pages, your site will be available at:

`https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`

Replace the placeholders with your GitHub username and repository name.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. No installation, build step, server, or internet connection is required.

## Features

- **Today tracker:** Complete a habit (+15 points), use the Two-Minute Rule starter (+8 points), resist a habit urge (+15 points), and view the seven-day consistency chain.
- **Glow Up mode:** Track daily glow-up habits (+20 points), one-time action tasks (+25 points), progress, and milestones.
- **Four Laws habit designer:** Design good habits using Obvious, Attractive, Easy, and Satisfying; redesign unwanted habits using the inverted laws.
- **Identity votes and rewards:** Customize your identity statement and redeem points for rewards.
- **Interactive feedback:** Web Audio API sound effects, floating point animations, confetti, and congratulations dialogs.
- **Local saving:** Progress is stored in the browser's local storage on the device/browser where you use the app.

## Publish with GitHub Pages

1. Create a new repository on GitHub.
2. Upload **the contents of this folder** to the repository's top level. Make sure `index.html` is in the repository root, alongside this `README.md`.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment to finish. Open the URL shown in **Settings → Pages**.

**Important:** GitHub Pages needs `index.html` in the published folder. Do not put it inside an extra nested folder, and do not rename it to `README.html`.

## Notes

- This is a static website; no backend or environment variables are required.
- Data is stored locally in your browser. It does not automatically sync between devices or browsers. Clearing browser site data may remove saved progress, so use the app's data controls carefully.
- Sound effects may require a user interaction before the browser allows audio playback.

## App icons

The package includes `icon-192.png` and `icon-512.png`, plus `manifest.json`. The HTML links to these assets for browser/app icon support. Keep all files together in the published repository root.
