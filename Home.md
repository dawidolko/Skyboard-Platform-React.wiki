# Skyboard

![Skyboard: a picture of the project above a band with its logo, its name and skyboard.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Skyboard-Platform-React/images/banner.jpg)

Skyboard answers "what is it like at the airport right now?": current METAR weather, TAF forecasts, runways and a map of about 380 airports in Poland and Europe, plus the aircraft over Poland from the latest OpenSky snapshot. Every number shows its source and time. Polish is at `/`, English at `/en/`.

It is a static React 19 site served by GitHub Pages. A scheduled GitHub Actions job fetches open data every three hours, commits JSON snapshots to `data/` and triggers a deploy. There is no server and no API key.

**Live site:** https://skyboard.dawidolko.pl

## Features

- Home hero with a split-flap board of the main Polish airports and stat tiles (airports reporting, restricted conditions, mean temperature with a 24-hour sparkline, strongest wind).
- Airports: search, country filter and pagination kept in the URL; an airport page with codes, runways, latest METAR, 24-hour temperature chart and the five nearest airports.
- METAR weather with flight categories (VFR, MVFR, IFR, LIFR) explained, a 24-hour Polish trend and a sortable table.
- Map with country outlines (Natural Earth) and a marker shape per flight category; a static preview loads the interactive map on click; table alternative.
- Board: every Polish airport, a TAF decoded into plain words, and aircraft over Poland with a followed callsign.
- Dark and light themes, WCAG 2.2 AA checked with axe-core, redirects from old Polish slugs.

![Skyboard home page in light theme](https://raw.githubusercontent.com/dawidolko/Skyboard-Platform-React/main/docs/readme/home-light.png)

![Skyboard airport page in light theme](https://raw.githubusercontent.com/dawidolko/Skyboard-Platform-React/main/docs/readme/airport-light.png)

## Data sources

OurAirports (airports, runways), aviationweather.gov Data API (METAR, TAF), OpenSky Network REST API (anonymous), Wikidata SPARQL (Polish names) and Natural Earth (outlines). Terms: [.docs/data-sources.md](https://github.com/dawidolko/Skyboard-Platform-React/blob/main/.docs/data-sources.md).

![Skyboard map page in dark theme](https://raw.githubusercontent.com/dawidolko/Skyboard-Platform-React/main/docs/readme/map-dark.png)

## Tech stack

From [package.json](https://github.com/dawidolko/Skyboard-Platform-React/blob/main/package.json):

- React ^19.1.0, React DOM ^19.1.0, TanStack Query ^5.71.1, a small History API router (`src/lib/router.tsx`)
- Vite ^6.2.6 with `@vitejs/plugin-react`, TypeScript ^5.8.2, SSR prerender bundle (`src/entry-prerender.tsx`)
- Self-hosted IBM Plex Sans and Mono (`@fontsource`) and Barlow Semi Condensed
- Vitest 3, Playwright with `@axe-core/playwright`, Lighthouse, ESLint 9, Prettier 3
- Node >= 22 (`engines`); CI and data jobs use Node 24

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT. Hero and closing photographs by Gary Houston, CC0 (Wikimedia Commons).
