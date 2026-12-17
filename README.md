# SajiloSite — Smart Architectural Site Analysis & Design Assistant

**Understand Your Site. Develop Better Architecture.**

SajiloSite is a browser-based workspace for architecture students and design learners to move from site observations to presentation boards: project management, site information, interactive mapping, environmental analysis, SWOT, design responses, concept development, bubble diagrams, A2/A3 presentation boards, and PDF export.

Built by [Prakash Saud](https://www.saudprakash.com.np), B.Arch. student at Far-Western University, Mahendranagar, Nepal.

## Features

- **Projects** — create, rename, duplicate, delete, search and sort projects; autosaved in browser LocalStorage, with JSON import/export.
- **Site Information** — geometry, context and technical fields with live area conversions (m², sq.ft, ropani, kattha) and frontage × depth cross-check.
- **Site Mapping** — Leaflet + OpenStreetMap, place search, draggable centre/boundary markers, approximate polygon area. Boundaries are approximate and are **not** a cadastral survey.
- **Environmental Analysis** — NOAA-based sun-path approximation (labelled with limitations), wind, noise, views, accessibility, level/drainage and vegetation observations. No meteorological data is invented; wind/noise entries are user observations.
- **SWOT + Design Response** — editable SWOT linked to Observation → Design Implication → Proposed Design Response chains.
- **Concept Development** — concept statements, strategies, multiple versions, and a draggable shape/label canvas.
- **Bubble Diagram Editor** — drag, resize, rename, categorise, connect with Strong/Moderate/Weak relationships, zoom/pan, SVG/PNG export.
- **Presentation Board Editor** — A2/A3, portrait/landscape, 3 templates, reorderable content blocks, north arrow, scale note, sources.
- **Export Center** — paginated PDF sheets/reports and JSON backup.

## Demo data

The optional **“Community Learning Centre — Nepal”** project is fictional demonstration data, labelled **DEMO DATA** throughout. It is not a real survey or verified site study.

## Run locally

No build step and no paid APIs. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

Internet is needed for OpenStreetMap tiles/search, Leaflet, jsPDF and fonts (CDN). If those fail to load, the app shows fallback panels and keeps saved project data usable.

## Deploy on Vercel

Import this repository in Vercel as a static site — no framework preset, no build command, output/root directory is the repository root. `vercel.json` is included.

## Data & privacy

Projects are stored only in the visitor's own browser LocalStorage (`sajilosite_projects_v1`). Nothing is uploaded to a server by this app. Export JSON regularly for backup; clearing browser site data deletes local projects.

## Data sources, methodology & limitations

- **Solar:** NOAA fractional-year equations with explicit UTC offset (Nepal +5:45); azimuth/altitude, sunrise/sunset, solar noon, day length, hourly + seasonal sun paths. Geometric position only — local shading/horizon not included.
- **Maps/context:** Leaflet + OpenStreetMap, Nominatim geocoding (cached, throttled), Overpass radius context. © OpenStreetMap contributors. Coverage is incomplete in places; missing data is shown as Unavailable, never invented. Drawn boundaries are approximate, not cadastral.
- **Climate:** Open-Meteo (keyless) — Historical, Current and Forecast kept strictly separate, with provider/coords/range/retrieval/units shown. Weather-model data, not station observations.
- **Terrain:** Open-Meteo DEM elevation (≈90 m Copernicus, disclosed) for slope/aspect/profile estimation, plus user survey CSV import. DEM is not a plot survey and must not be used for foundation design.
- **Drainage:** Rational Method Q = C × I × A, preliminary only, requires user-sourced rainfall intensity.
- **Noise/accessibility/regulations:** user-observed vs measured (dB + instrument required) vs modelled kept separate; accessibility/regulation checks are configurable with citation fields — no unverified code values are hardcoded and no legal compliance is claimed from incomplete input.
- **Provenance:** every data module carries SOURCE badges (User supplied / Calculated / Live API / Historical dataset / Estimated / Demonstration / Unavailable) and a Data Information panel. The in-app **Data & Audit** tab holds Reports A–H.

## Audit status (17 Dec 2026)

Functionality 82 · UI/UX 84 · Responsiveness 80 · Accessibility 78 · Performance 85 · Data reliability 88 · Code quality 72.
Master data validation suite 32/32 pass, including Kathmandu & Bhimdatta/Mahendranagar sunrise/sunset within 0–4 min of published references (tolerance ±6 min), noon altitude within 0.2°, 10,000 sq.ft = 929.03 m², polygon area, self-intersection detection, slope, runoff, coverage and FAR. Live Nominatim/Overpass/Open-Meteo/Leaflet calls were NOT TESTED in the CDN-blocked audit sandbox; cache/timeout/Unavailable paths are implemented — verify live API behaviour in a normal browser.

## Tech

Single-file HTML/CSS/JavaScript, Leaflet/OpenStreetMap, SVG diagrams, jsPDF, LocalStorage.
