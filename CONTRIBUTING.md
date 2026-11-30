# Contributing to HedgeFox Engine

Thanks for helping! HedgeFox is plain modern JavaScript with no runtime dependencies.

1. `npm install`, then `npm run dev` (rebuilds `dist/` when you change `src/`).
2. Open `dist/index.html`, or run `npm start` for the desktop app.
3. Keep features usable with **both** mouse/keyboard and gamepad. Every UI widget uses pointer events, so the imp can drive it.
4. New gadgets go in `src/gadgets/*.js` via `defineGadget(...)`. Run `npm run docs` to refresh `docs/GADGETS.md`.
5. Tests live in `tests/`. Each one drives the editor in a headless browser with Playwright (`npm install`, then `npx playwright install chromium`). Run them from the main folder, e.g. `node tests/run-logic.mjs`. `run-flow.mjs` needs `node tests/make-assets.mjs` first, and the launcher tests (`run-launcher*.mjs`, `run-library-launcher.mjs`, `run-creations-click.mjs`, `run-rename-launcher.mjs`) need Go and run on Linux or macOS.
6. Please describe how you tested your change in your pull request.

Ideas we'd love help with: a music sequencer, better physics (convex hulls), Draco support, VR, and multiplayer.
