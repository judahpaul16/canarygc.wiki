# Architecture

## Stack

CanaryGC is a single SvelteKit application. The front end is Svelte 5 (runes)
with TypeScript and Tailwind; the server routes run on the Node adapter
(`@sveltejs/adapter-node`).

| Concern | Technology |
| --- | --- |
| App framework | SvelteKit 2, Svelte 5 runes |
| Build | Vite |
| 2D map | Leaflet |
| 3D map | MapLibre GL |
| MAVLink | `node-mavlink` (`common` + `ardupilotmega` dialects) |
| Serial / TCP link | `serialport`, Node `net` |
| Auth | Lucia v3 |
| Database | SQLite via `@libsql/client` |
| Camera | MediaMTX (WebRTC) |

## Server and client split

The browser never speaks MAVLink directly. All MAVLink and database access lives
in server routes and `src/lib/server`, and the front end talks to those routes
over HTTP:

```
browser (Svelte components, stores)
        |  fetch /api/*
SvelteKit server routes (+server.ts)
        |
   src/lib/server/mavlink.ts  -> autopilot over serial or TCP
   src/lib/server/db.ts       -> SQLite
   src/lib/server/auth.ts     -> Lucia sessions
```

`src/lib/server/mavlink.ts` holds the single open link and the running telemetry
state. The front end polls `/api/mavlink/heartbeat`, which opens the link on
first call and returns buffered log lines on later calls. See **[[HTTP API]]**.

## MAVLink transport

The link target depends on the environment:

- **Production**: a serial port at `/dev/ttyACM0`, 115200 baud.
- **Development**: a TCP connection to the ArduPilot SITL container at
  `sitl:5760`.

Incoming bytes are piped through `MavLinkPacketSplitter` and
`MavLinkPacketParser`. The server requests telemetry messages (global position,
GPS, mission current, battery, attitude) and caches the latest values for the
front end.

## Authentication

Auth uses Lucia sessions backed by SQLite. `src/hooks.server.ts` gates every
request:

- Public pages: `/`, `/login`, `/register`.
- Public API prefix: `/api/auth/`.
- Any other page without a valid session redirects to `/login`.
- Any other API route without a valid session returns `401`.

A session cookie is set on login and register and invalidated on logout. The
first registered account is the only account: register returns `403` once a user
exists, which makes the station single-operator by default.

## Database schema

`src/lib/server/db.ts` creates the schema on first boot, so a fresh deployment
needs only a writable directory for the database file (`DATABASE_PATH`).

```sql
CREATE TABLE user (
    id TEXT NOT NULL PRIMARY KEY,
    username TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL
);

CREATE TABLE session (
    id TEXT NOT NULL PRIMARY KEY,
    expires_at INTEGER NOT NULL,
    user_id TEXT NOT NULL
);

CREATE TABLE mission (
    id TEXT NOT NULL PRIMARY KEY,
    title TEXT NOT NULL,
    actions TEXT NOT NULL,
    isLoaded BOOLEAN NOT NULL
);
```

The `mission.actions` column stores the waypoint list as JSON.

## Pages

| Route | Purpose |
| --- | --- |
| `/` | Landing / dashboard entry |
| `/dashboard` | Telemetry widgets, controls, camera feed |
| `/mission-planner` | Map, waypoint editor, path optimization, safety |
| `/parameters` | Read and write autopilot parameters |
| `/event-log` | MAVLink log stream |
| `/notifications` | Notification history |
| `/login`, `/register` | Auth |
| `/version` | Build info (release tag, commit, build time) |

## Front-end state

Svelte stores under `src/stores` hold shared client state: `authStore`,
`mavlinkStore` (telemetry), `mapStore`, `missionPlanStore`, `safetyStore`
(limits, airspace zones, overlay toggle), `notificationCountStore`, and
`customizationStore` (theme colors, dark mode).

Shared client logic lives in `src/lib`: `flight-modes.ts` (**[[Autopilot
Support]]**), `mavlink-client.ts` (command wrappers), `path-planning.ts`,
`safety.ts`, `preflight.ts`, `airspace.ts` (airspace popup and colors), and
`geo.ts` (**[[Mission Planning]]**). Modals and notifications are created through
the `overlays.ts` factory rather than per-component instances.

`callouts.ts` subscribes to the telemetry stores and speaks short standardized
phrases on flight-state transitions (arm and disarm, mode changes, battery, GPS,
failsafe, link) over the Web Speech API. The audio toggle in the navigation
gates it and persists to local storage, defaulting on.
