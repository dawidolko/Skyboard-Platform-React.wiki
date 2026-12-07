# Architecture

A React single-page app whose routes are also prerendered to static HTML at build time. Data is bundled from committed JSON snapshots; the browser makes no calls to outside APIs (the CSP sets `connect-src 'self'`).

## Folder structure

```text
Skyboard-Platform-React/
├── .docs/               architecture, data sources, roadmap, TODO
├── .github/workflows/   deploy.yml, refresh-data.yml
├── data/                airports, names-pl, weather, taf, trend, summary, aircraft (JSON)
├── lang/                pl.json, en.json
├── public/              fonts, geo outlines, images, credits.json, a11y panel
├── scripts/
│   ├── fetch/           airports.mjs, names-pl.mjs, weather.mjs, opensky.mjs, lib/ (CSV, validation)
│   ├── build/           one-off image, geometry and brand scripts
│   ├── postbuild.mjs    per-route HTML, SEO tags, redirects, 404, sitemap, CSP, CNAME
│   └── check-secrets.mjs
├── src/
│   ├── pages/           Home, Board, Airports, Airport, Weather, Map, Sources, Support, Accessibility, NotFound
│   ├── components/      FlapBoard, AirportMap, MapInteractive, TafForecast, TrendChart, StatTile, ...
│   ├── hooks/           focus, motion, scrollspy
│   ├── lib/             router, routes.json, data (TanStack Query), metar, taf, i18n, meta
│   ├── main.tsx         client entry
│   └── entry-prerender.tsx  SSR entry used by postbuild
└── tests/               Vitest unit tests, Playwright e2e and SEO specs, Lighthouse
```

## Data flow

```mermaid
flowchart LR
  OA[OurAirports CSV] --> J[scripts/fetch/*.mjs]
  WD[Wikidata SPARQL] --> J
  AW[aviationweather.gov METAR/TAF] --> J
  OS[OpenSky states/all, Poland box] --> J
  J --> D[(data/*.json)]
  D -->|commit + gh workflow run| B[deploy.yml]
  B --> V[vite build + SSR prerender + postbuild]
  D -->|dynamic import via TanStack Query| V
  V --> P[GitHub Pages]
```

## Notes

- `src/lib/data.ts` loads snapshots with dynamic `import()` inside TanStack Query, so they become hashed build assets.
- A snapshot is labelled stale when older than `REFRESH_HOURS * STALE_FACTOR` = 3 x 3 = 9 hours (`src/lib/config.ts`).
- Every upstream record is validated (`scripts/fetch/lib/validate.mjs`); a changed shape fails the job. `weather.mjs` retries 5xx and network errors three times.
- `postbuild.mjs` writes one HTML file per route and language with content prerendered into `#root`, plus title, canonical, hreflang, Open Graph and JSON-LD, redirect pages for old Polish slugs (`/tablica/`, `/lotniska/`, ...), `404.html`, `sitemap.xml` and a CSP meta with the inline theme script's hash.

More: [.docs/architecture.md](https://github.com/dawidolko/Skyboard-Platform-React/blob/main/.docs/architecture.md).
