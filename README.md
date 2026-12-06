# Crossword Dimensions v1.0 — classroom pilot

## Play online
After GitHub Pages is enabled, the intended game URL is https://jkramer-cloud.github.io/crossword-dimensions/. Return to [PlayForge](https://jkramer-cloud.github.io/) from the top of the game.

## Run
Open `index.html` in Chrome. The game is self-contained and requires no network connection, libraries, account or installation. The Back to PlayForge link is external. Spoken clues depend on the device's browser voices and may require network access for some voices.

## Pilot
Choose a grade (3–12), subject, and cube size. Select a clue and type into the answer field. Use Unfold cube if a flat board is preferred. The Accessibility & save backups panel provides large text, high-contrast tiles and reduced motion. Daily challenges remain deterministic; practice and review are additional modes. Grades and clues are provisional, not an independently validated curriculum.

## Save and transfer
Browser local storage keeps progress when available. Export a JSON backup from Accessibility & save backups before moving files, clearing browser data or switching devices. Import **replaces** existing Crossword Dimensions progress, not merges it. It does not modify unrelated browser storage keys. If browser storage is unavailable, export may contain only current-session data. A backup is not encrypted. Keep it private; do not enter student identifiers. Imports validate supported key names and data structures, but are not tamper-proof. A quota failure triggers a best-effort rollback. Other browsers do not sync automatically. Same-origin v0.6 saves remain compatible; file:// storage behavior varies by browser. Archived daily puzzle saves remain accessible by date; a new day may open today's cube instead of an older saved daily challenge.

## Included files
- `index.html`: complete standalone game.
- `vocabulary-review.csv`: teacher reference (4,152 grade-assigned entries; 2,094 distinct term/clue combinations; 1,576 answer spellings, as reported for v0.6).
- `preview.png`: actual Chromium gameplay screenshot, using synthetic test progress.
- `TESTING.md`: test scope and remaining pilot checks.

The PlayForge card and homepage/catalog update are distributed separately. This repository contains the standalone game and teacher reference. The HTML contains all gameplay code and vocabulary; no other file is required to play.
