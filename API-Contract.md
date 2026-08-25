# API Contract

**This page is the seam between the two developers, and it is already frozen.**

The authoritative version is **`src/contract.ts`** — zod schemas for every
response below, every WebSocket message, and the Python sidecar's JSON events.
All TypeScript types are inferred from it, so the mock, the real route handlers,
the ingest worker and the dashboard cannot drift apart without a compile error.
This page is the human-readable rendering; the file is the source of truth.

`src/server/mock.ts` already serves all of it from seeded fixtures, so the
dashboard developer is unblocked from minute one and never waits on the CV
pipeline. Each real route replaces a mock one behind an identical shape.

```bash
npm run dev         # UI + /api + /ws on :3000
npm run selfcheck   # validates every fixture against src/contract.ts
npm run check       # tsc --noEmit
```

> **Changing a schema in `src/contract.ts` is a contract change. Announce it.**
> The type error will find the other developer eventually; a sentence finds them
> now.

Base URL `http://localhost:3000`. All timestamps ISO 8601 UTC. All ids strings.

---

## REST

### `GET /api/cameras`

Static topology. Fetched once at app load; drives the map's `IconLayer` and the
grid layout.

```json
[
  {
    "id": "CAM1",
    "name": "MG Road Junction",
    "lat": 12.9752, "lon": 77.6068,
    "heading_deg": 90,
    "status": "online",
    "stream_url": "/api/stream/CAM1"
  }
]
```

`status` is one of `online | offline | degraded`.

### `GET /api/cameras/links`

The road graph. Also what Module C's layer 3 reads.

```json
[
  {"from": "CAM1", "to": "CAM3", "distance_m": 1400, "travel_time_s": 168}
]
```

### `GET /api/tracks?camera=CAM1&since=<iso>&limit=100`

```json
[
  {
    "id": "8811",
    "camera_id": "CAM1",
    "track_id": "CAM1_T42",
    "plate_text": "KA01MB1234",
    "plate_conf": 0.97,
    "vehicle_type": "car",
    "color": "white",
    "entry_time": "2026-08-24T10:00:01Z",
    "exit_time": "2026-08-24T10:00:08Z"
  }
]
```

`plate_text` and `plate_conf` are `null` when OCR failed — the frontend must
render that case (the vehicle is still tracked via Re-ID). `exit_time` is
`null` while the vehicle is still in frame.

Embeddings are **never** sent to the frontend. 512 floats × every track would
dominate the payload and the UI has no use for them.

### `GET /api/trajectories?since=<iso>&limit=50`

Feeds the map's `TripsLayer`. `path` is `[lon, lat, timestamp_seconds]` triples,
which is the format `TripsLayer` consumes directly.

```json
[
  {
    "id": "TRJ-1029",
    "plate_text": "KA01MB1234",
    "vehicle_type": "car",
    "started_at": "2026-08-24T10:00:01Z",
    "ended_at": "2026-08-24T10:07:15Z",
    "path": [[77.6068, 12.9752, 0], [77.6101, 12.9788, 134]],
    "hops": [
      {
        "from_camera": "CAM1", "to_camera": "CAM3",
        "method": "plate", "confidence": 0.99, "travel_time_s": 134
      }
    ]
  }
]
```

`method` is `plate | reid | spatial_temporal` — the frontend colours the hop by
which layer confirmed it, which is how the judge *sees* the differentiator.

### `GET /api/search?plate=KA01MB1234`

Powers vehicle search. Returns the same trajectory objects plus a flat sighting
list.

```json
{
  "plate_text": "KA01MB1234",
  "trajectories": ["…as above…"],
  "sightings": [
    {"camera_id": "CAM1", "ts": "2026-08-24T10:00:01Z", "confidence": 0.97}
  ],
  "last_seen": {"camera_id": "CAM3", "ts": "2026-08-24T10:07:15Z"}
}
```

Empty result is `200` with empty arrays, **not** `404`. "No such plate" is a
normal answer, not an error.

### `GET /api/analytics?camera=CAM1&window=1h&bucket=5m`

```json
{
  "camera_id": "CAM1",
  "series": [
    {
      "ts": "2026-08-24T10:00:00Z",
      "vehicle_count": 87,
      "avg_speed_kmh": 24.5,
      "congestion_score": 62.0,
      "by_type": {"car": 61, "bus": 4, "truck": 9, "motorcycle": 13}
    }
  ],
  "totals": {"vehicle_count": 1044, "avg_speed_kmh": 26.1}
}
```

Omit `camera` for city-wide totals. `congestion_score` is 0-100.

### `GET /api/alerts?acked=false`

```json
[
  {
    "id": "A-77",
    "ts": "2026-08-24T10:05:00Z",
    "camera_id": "CAM2",
    "kind": "stationary",
    "severity": "warn",
    "plate_text": "MH04AQ5678",
    "detail": "Stationary for 7m 12s",
    "acked": false
  }
]
```

`kind`: `stationary | wrong_way | volume_spike | watchlist`.
`severity`: `info | warn | critical`.

### `POST /api/alerts/{id}/ack` → `{"ok": true}`

### `GET /api/stream/{camera_id}`

MJPEG stream with detection overlays already drawn server-side. Consumed by the
grid as a plain `<img src>`.

> Server-side overlay drawing is deliberate: it keeps the frontend from needing
> to synchronise box coordinates against video frame timing, which is a
> notorious time sink. The cost is that the frontend cannot restyle boxes.
> Acceptable for a 36-hour build.

---

## WebSocket

`ws://localhost:3000/ws`

Every message is `{"type": ..., "data": ...}`. The frontend switches on `type`
and ignores unknown types — that rule lets Dev A add message types without
breaking Dev B.

### `detection` — ~5/s per camera

```json
{"type": "detection", "data": {
  "camera_id": "CAM1", "track_id": "CAM1_T42",
  "bbox": [412, 220, 566, 341],
  "vehicle_type": "car", "plate_text": "KA01MB1234", "conf": 0.97
}}
```

### `match` — the money message

Fires when Module C confirms a cross-camera match. This is what drives the
"🔗 MATCH" banner in [[Demo-Script]] Act 2.

```json
{"type": "match", "data": {
  "trajectory_id": "TRJ-1029",
  "plate_text": "KA01MB1234",
  "from_camera": "CAM1", "to_camera": "CAM3",
  "method": "plate", "confidence": 0.99, "travel_time_s": 134
}}
```

### `trajectory_update` — a new or extended path for `TripsLayer`

```json
{"type": "trajectory_update", "data": {
  "id": "TRJ-1029",
  "path": [[77.6068, 12.9752, 0], [77.6101, 12.9788, 134]]
}}
```

### `analytics` — every 5 s

```json
{"type": "analytics", "data": {
  "ts": "2026-08-24T10:05:00Z",
  "per_camera": {"CAM1": {"vehicle_count": 87, "congestion_score": 62.0}},
  "city": {"vehicle_count": 302, "avg_speed_kmh": 25.8}
}}
```

### `alert`

Same object as `GET /api/alerts`, pushed on creation.

---

## Mock mode

Every route above is mirrored under `/api/mock/*` by
`src/app/api/mock/[...path]/route.ts` — a catch-all, because the routes are a
flat dispatch table and a folder per route buys nothing. The WebSocket at `/ws`
replays a canned event sequence while `MOCK` is not `0`.

The dashboard uses the typed client and nothing else:

```ts
// src/lib/api.ts -- the ONLY place API paths are constructed
const BASE = process.env.NEXT_PUBLIC_MOCK === "1" ? "/api/mock" : "/api";
```

Switching the whole app from fixtures to live data is one environment variable.
Hardcode a path anywhere else and that stops working.

### The fixtures include the cases that break naive UIs

Not edge cases — these are the demo:

- **~15% of tracks have `plate_text: null`** and `plate_conf: null`. Those
  vehicles are still tracked, via Re-ID. Exactly what Act 2 shows off.
- **`/search` on an unknown plate returns 200 with empty arrays**, never 404.
- **One camera reports `status: "degraded"`.**
- **Hops carry `method`** of `plate` / `reid` / `spatial_temporal`, so the map
  can colour each leg by which matching layer confirmed it.
- **`KA05MR7821`** is a known-good plate search always finds — use it in
  rehearsal.

Fixtures are seeded, so reloads give identical data. A chart that reshuffles on
refresh makes it impossible to tell a UI bug from new data.

---

## Sidecar events — the Python boundary

`ml/sidecar.py` emits newline-delimited JSON on stdout; `worker/ingest.ts`
validates each line with `SidecarEvent.safeParse`. **This is the only place
Python and TypeScript meet.** Python cannot be type-checked from TypeScript, so
that runtime parse is where a Python-side shape change gets caught instead of
corrupting the database.

```json
{"event":"ready","camera_id":"CAM1","fps":5}
{"event":"detection","camera_id":"CAM1","track_id":"T42","ts":"...",
 "bbox":[412,220,566,341],"conf":0.91,"vehicle_type":"car"}
{"event":"track_closed","camera_id":"CAM1","track_id":"T42",
 "entry_time":"...","exit_time":"...","vehicle_type":"car","color":"white",
 "plate_text":"KA01MB1234","plate_conf":0.97,
 "embedding":["...512 floats..."],"color_hist":["..."]}
{"event":"error","camera_id":"CAM1","detail":"..."}
```

Diagnostics go to **stderr**. Anything non-JSON on stdout is a bug.

---

## Conventions

- `null` means "not known yet", never `""` or `0`.
- Errors: `{"error": "message"}` with a real HTTP status.
- No pagination beyond `limit` — a 36-hour demo does not need cursors.
- Payloads stay small: no embeddings, no base64 frames, no full detection
  history over WebSocket. The WebSocket carries deltas, REST carries history.
