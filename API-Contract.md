# API Contract

**This page is the seam between the two developers.** Freeze it in hour 0-2,
before either side writes real code.

Dev A implements `/api/mock/*` returning fixture JSON in exactly these shapes
within the first two hours. Dev B builds the entire frontend against those
fixtures and **never blocks on the backend**. Later, the real pipeline is swapped
in behind identical shapes and the frontend does not change.

Without this, a two-person split serializes and the frontend idles for 20 hours.

> **Changing a response shape is a contract change. Announce it.** Do not push a
> renamed field and let the other person find out from a runtime error.

Base URL `http://localhost:8000`. All timestamps ISO 8601 UTC. All ids strings.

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

`ws://localhost:8000/ws`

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

Every endpoint above is mirrored under `/api/mock/*` with static fixtures, and
the WebSocket accepts `?mock=1` to replay a canned event sequence on a loop.

The frontend reads its base path from one constant:

```ts
export const API = import.meta.env.VITE_API_URL + (import.meta.env.VITE_MOCK ? "/api/mock" : "/api");
```

Switching the whole frontend from fixtures to live data is one environment
variable. That is the point.

---

## Conventions

- `null` means "not known yet", never `""` or `0`.
- Errors: `{"error": "message"}` with a real HTTP status.
- No pagination beyond `limit` — a 36-hour demo does not need cursors.
- Payloads stay small: no embeddings, no base64 frames, no full detection
  history over WebSocket. The WebSocket carries deltas, REST carries history.
