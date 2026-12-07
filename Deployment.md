# Deployment

Hosted on GitHub Pages at https://skyboard.dawidolko.pl (root `CNAME`, copied into `dist/` by `postbuild.mjs`).

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/Skyboard-Platform-React/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`, and `gh workflow run deploy.yml` from the data workflow.

**Job `verify-and-build`** (Node 24, 15 min): `npm ci`, `npm run verify` (secrets, typecheck, lint, format check, unit tests, build, SEO spec), Chromium install, `npm run test:e2e`, upload `dist/`.

**Job `deploy`**: `actions/deploy-pages@v4`. Concurrency group `pages`.

## Workflow: `refresh-data.yml`

File: [.github/workflows/refresh-data.yml](https://github.com/dawidolko/Skyboard-Platform-React/blob/main/.github/workflows/refresh-data.yml)

**Triggers**

- `schedule`: `cron: '23 */3 * * *'` (every three hours at minute 23, UTC)
- `workflow_dispatch`

**Job** (Node 24, 10 min, concurrency group `refresh-data`): `npm run fetch:all`, which runs in order:

| Script | Source | Output |
| --- | --- | --- |
| `fetch:airports` | `davidmegginson.github.io/ourairports-data/airports.csv` and `runways.csv` | `data/airports.json` |
| `fetch:names` | `query.wikidata.org/sparql` | `data/names-pl.json` |
| `fetch:weather` | `aviationweather.gov/api/data/metar` and `/taf` | `data/weather.json`, `taf.json`, `trend.json`, `summary.json` |
| `fetch:aircraft` | `opensky-network.org/api/states/all` (anonymous, Poland bounding box) | `data/aircraft.json` |

If `data/` changed, the job commits the seven snapshot files (`chore(data): refresh airport, weather and aircraft snapshots`), pushes, and runs `gh workflow run deploy.yml --ref main`. Permissions: `contents: write`, `actions: write`; `GH_TOKEN` from `github.token`.

## Environment variables

`.env.example` lists none: every source is keyless. No repository secrets are used. `GH_TOKEN` is set from `github.token` in the data workflow.
