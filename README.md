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

## Audit status (17 Dec 2026)

Functionality 82 · UI/UX 84 · Responsiveness 80 · Accessibility 78 · Performance 85 · Data reliability 88 · Code quality 72.
Logic tests 21/21 pass, including 10,000 sq.ft = 929.03 m² and Mahendranagar solstice sun times. Live map tiles/search and generated-PDF inspection still need verification in a normal browser because the audit sandbox blocked those CDNs.

## Tech

Single-file HTML/CSS/JavaScript, Leaflet/OpenStreetMap, SVG diagrams, jsPDF, LocalStorage.
