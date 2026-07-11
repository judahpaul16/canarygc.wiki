# Configuration

The app reads its configuration from environment variables. A template lives at
`compose/svelte-kit/.env.example`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATABASE_PATH` | `./src/data.db` | Path to the SQLite database file. The schema is created on first boot, so the path only needs to be writable. In the production image this is `/app/src/data.db`. |
| `OPENAIP_API_KEY` | unset | [OpenAIP](https://www.openaip.net) key for worldwide airspace overlays and no-fly-zone safety checks. Server-side only. When unset, `/api/airspace` falls back to the FAA's keyless public layers (US coverage); see [[Mission Planning]]. |
| `VITE_ALTITUDE_ANGEL_API_KEY` | unset | Key for the Altitude Angel airspace endpoint. |
| `NODE_ENV` | set by compose | `production` uses the serial link at `/dev/ttyACM0`; `development` uses the SITL TCP link. |

## Airspace data

The server route `/api/airspace` supplies both the map overlay and the
pre-flight airspace checks. It reads two providers:

- **OpenAIP** (worldwide) when `OPENAIP_API_KEY` is set. Create a free account at
  [openaip.net](https://www.openaip.net), generate an API key, and set the
  variable. The key is read only on the server, so it never reaches the browser.
- **FAA public airspace layers** (US) as a keyless fallback when the key is unset
  or OpenAIP returns nothing. No account or key is required.

See **[[Mission Planning]]** for how the zones drive the overlay and the
pre-flight checks.

## Map tiles

The 2D map picks its basemap per view from settings resolved by
`/api/map-config`. A **MapTiler API key** (Integrations, or `MAPTILER_KEY`)
selects MapTiler's rich dark basemap and a labeled hybrid satellite; without a
key the map falls back to OpenStreetMap, CARTO Dark Matter, and Google hybrid.
Each mode (light, dark, satellite) accepts a custom XYZ tile URL override, chosen
from a preset dropdown of free sources or typed in. The map swaps between the
light and dark basemap when the theme toggles, and satellite is the default view.
