# World Poets in Persian — شاعران جهان به فارسی

A simple, RTL Persian library of world poetry in fresh Persian translation.
Navigation is poet → books → poems inside each book, with a daily poem
(«شعر امروز») on the main page, the full alphabetical poets list, a
scroll-down roadmap / translation / copyright story, and a planet Earth
(«سیاره») tab with poets placed in their countries.

## Current state (16 December 2026)

- **121 poets** in the plan, listed alphabetically
- **19 poets** on the site in some form
- **11 poets complete**: Baudelaire, Rimbaud, Cavafy, Rilke, Dickinson,
  Pessoa (1,900/1,910 readable), Yeats, Keats, Shakespeare,
  Pushkin (873/873), Lorca (521 readable poems and texts — complete
  against the poetry catalogue of the open *Obras completas ilustradas*
  transcription on Archive.org, duplicates cross-referenced and not
  recounted; plays, prose and letters are outside that count)
- **8,283 readable poems**
- **0 poets in progress**; 7 starter poets; Neruda catalogue-only
  (copyright)
- Day/night mode and browser-local favorites (no login yet)

Translations are literary but faithful to the public-domain originals —
nothing added, nothing removed. Poets still in copyright are catalogued
with their books rather than published in full; the site's roadmap section
explains the approach and the copyright limits.

## Structure

```
index.html          entry page (loads the assets below)
assets/
  app.css           styles
  app.js            application code
  data-poems-*.js   poem catalogue (metadata for all readable poems)
  globe-land.js     land data for the planet Earth view
  texts-01.js …     poem texts, lazy-loaded in chunks as you read
  *.jpg             poet portraits
```

Plain static HTML/CSS/JavaScript. No build step, no dependencies,
no server, no database. Fonts load from Google Fonts.

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, **Add New → Project** and import the repository.
3. Framework Preset: **Other** (static).
4. Build Command: leave empty / none.
5. Output Directory: leave as the repository root (`.`).
6. Deploy.

No `vercel.json` is needed: Vercel serves `index.html` at the root and
everything under `assets/` as static files, which is exactly how the
site loads its lazy text chunks.

## Run locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```
