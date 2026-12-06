# Ring Fit Quick Play — Routine Builder

A single-page web app for **Ring Fit Adventure** (Nintendo Switch) that lets you preview all 15 Quick Play sets and build today's workout — no game console required.

**Live:** https://ring-fit-workout-set.web.app

## Features

- **Browse the 15 Quick Play sets** — Aerobic, Core, Trapezius, Lower Body, Stamina, Flexibility, Chest, Glutes, Upper Arms, Waist, Legs, Abs, Posture, Shoulders, Back
- **Preview exercises per set** — all 43 Quick Play exercises with official images and their target body parts
- **Build a workout** — select any combination of sets and see a summary of every body part you'll work
- **Balance check** — body parts hit by 2+ selected sets are highlighted, so you can spot overdone or neglected areas

## Getting started

No build step, no dependencies to install. Just open `index.html` in any modern browser.

## Project structure

```
├── index.html                  # The entire app: data + UI + logic (vanilla JS, Tailwind via CDN)
├── firebase.json               # Firebase Hosting config (deploys the repo root)
├── .firebaserc                 # Maps this repo to the Firebase project
├── .github/workflows/          # Auto-deploy to Firebase Hosting on push / PR
├── img/
│   ├── <code>.png              # Local copies of the 43 exercise images
│   └── exercises.json          # Raw exercise data (Nintendo's setmenu.json)
└── docs/
    └── ring-fit-exercise-images.md   # Image sources, full URL list, YouTube links per exercise
```

## How the data works

- Each exercise has a `code` (its image filename), a `name`, and a list of `targets` (body parts it works).
- An exercise belongs to a set when its targets include that set's name — the same logic as the `effect_1..15` filters on Nintendo's page.
- Images load with a fallback chain: local copy in `./img` → Nintendo's CDN → generated SVG placeholder, so the app works fully offline.

All data lives in the `DATA` block at the top of the `<script>` in `index.html` — edit it to change sets, exercises, or image sources.

## Deployment — Firebase Hosting

The app is hosted on [Firebase Hosting](https://firebase.google.com/products/hosting) and deploys automatically via GitHub Actions.

- **Live site:** https://ring-fit-workout-set.web.app (also available at `ring-fit-workout-set.firebaseapp.com`)
- **Firebase project:** `ring-fit-workout-set` (see `.firebaserc`)

| Trigger | What happens |
|---|---|
| Push to `main` | Deploys to the live site — [`.github/workflows/firebase-hosting-merge.yml`](.github/workflows/firebase-hosting-merge.yml) |
| Pull request | Creates a temporary preview deploy with a shareable URL — [`.github/workflows/firebase-hosting-pull-request.yml`](.github/workflows/firebase-hosting-pull-request.yml) |

- `firebase.json` deploys the repo root (the app is a single `index.html`, so no build step is needed) and rewrites all routes to `/index.html`.
- The workflows authenticate with the `FIREBASE_SERVICE_ACCOUNT_RING_FIT_WORKOUT_SET` secret in the repo's GitHub settings.

To deploy manually instead: `npm i -g firebase-tools`, then `firebase login && firebase deploy --only hosting`.

## Tech

- Vanilla HTML/CSS/JS in a single file
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- No framework, no build tooling

## Credits

Exercise names, set structure, and images are from *Ring Fit Adventure* by Nintendo. Image URLs and the exercise list are documented in [docs/ring-fit-exercise-images.md](docs/ring-fit-exercise-images.md).
