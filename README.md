# Ring Fit Quick Play — Routine Builder

A single-page web app for **Ring Fit Adventure** (Nintendo Switch) that lets you preview all 15 Quick Play sets and build today's workout — no game console required.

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

## Tech

- Vanilla HTML/CSS/JS in a single file
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- No framework, no build tooling

## Credits

Exercise names, set structure, and images are from *Ring Fit Adventure* by Nintendo. Image URLs and the exercise list are documented in [docs/ring-fit-exercise-images.md](docs/ring-fit-exercise-images.md).
