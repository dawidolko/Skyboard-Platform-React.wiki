# Getting Started

## Prerequisites

- Node.js 22 or newer (`engines.node` `>=22.0.0`). The README and CI use Node 24.
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/Skyboard-Platform-React.git
cd Skyboard-Platform-React
npm install
```

## Run and build

```bash
npm run dev       # vite dev server
npm run build     # vite build, SSR build of src/entry-prerender.tsx into dist-ssr/, then scripts/postbuild.mjs
npm run preview   # vite preview
```

## Data

```bash
npm run fetch:all        # airports, names, weather, aircraft in that order
npm run fetch:airports   # OurAirports CSV -> data/airports.json
npm run fetch:names      # Wikidata -> data/names-pl.json
npm run fetch:weather    # METAR + TAF -> weather.json, taf.json, trend.json, summary.json
npm run fetch:aircraft   # OpenSky -> data/aircraft.json
```

No keys are needed.

## Quality checks

```bash
npm run check:secrets
npm run typecheck      # tsc --noEmit
npm run lint
npm run format
npm run format:check
npm run test:unit      # vitest run
npm run verify         # check:secrets, typecheck, lint, format:check, test:unit, build, test:seo
```

## Browser tests

```bash
npm run build
npx playwright install chromium
npm run test:e2e       # starts its own static server for dist/ (tests/helpers/server.mjs)
npm run test:seo
npm run lighthouse
```

`npm test` runs `test:unit` and `test:e2e`, so it needs a build first.
