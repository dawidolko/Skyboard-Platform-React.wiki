# FAQ

### Is this a live departures board with delays?

No. The GitHub description and `AGENTS.md` still mention departures, delays and AeroDataBox, but the code does not use them: [.docs/data-sources.md](https://github.com/dawidolko/Skyboard-Platform-React/blob/main/.docs/data-sources.md) states AeroDataBox is not used because it needs a key. The "Board" shows airport conditions, TAF and aircraft positions from OpenSky. An earlier Cloudflare Worker for those feeds appears only in the CHANGELOG; there is no `worker/` folder in the repo now.

### How fresh is the data?

Snapshots refresh every three hours (`cron: '23 */3 * * *'`). The UI labels a snapshot stale after nine hours. Aircraft positions are one snapshot per run, not live tracking.

### Do I need API keys?

No. OurAirports, aviationweather.gov, Wikidata and OpenSky anonymous access are keyless.

### Can I use the OpenSky data commercially?

No. OpenSky's terms allow non-commercial and research use only. Skyboard has no ads or paid features, and the Sources page says so.

### Which Node version?

`engines` allows Node 22+, but the README, CI and data jobs use Node 24. Use 24 to match CI.

### `npm test` fails right after cloning.

`npm test` includes `test:e2e`, which tests the built `dist/` in headless Chromium. Run `npm run build` and `npx playwright install chromium` first, or run `npm run test:unit` alone.

### Why is there page content in the HTML before JavaScript runs?

`postbuild.mjs` prerenders each route with the SSR bundle in `dist-ssr/`, so headings, text and links are in the HTML for search engines and slow devices. Interactive parts (map, filters, query state) still need JavaScript.

### What if an upstream source changes its format?

Every record is validated; a changed shape fails the job and nothing is committed. OpenSky failures keep the previous `aircraft.json`.
