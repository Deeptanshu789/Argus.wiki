# Architecture

**The stack is TypeScript. Python is quarantined to `ml/`.**

---

## System

```
┌──────────────────────────────────────────────────────────────┐
│  ml/sidecar.py  — one process per camera                      │
│  THE ONLY PYTHON THAT RUNS AT APPLICATION RUNTIME             │
│                                                               │
│  decode @5 FPS → YOLOv8 (OpenVINO int8) → ByteTrack           │
│                → PaddleOCR + correct_plate() → OSNet (on exit)│
│                                                               │
│  stdout: newline-delimited JSON                               │
│    {"event":"detection"|"track_closed"|"ready"|"error", …}    │
└────────────────────────────┬─────────────────────────────────┘
                             │  the only Python↔TS boundary
┌────────────────────────────▼─────────────────────────────────┐
│  worker/ingest.ts        (Node, separate process)             │
│  spawns + restarts sidecars, validates every line against     │
│  SidecarEvent in src/contract.ts, writes DB, publishes Redis  │
└────────────────────────────┬─────────────────────────────────┘
                             │  Redis pub/sub
┌────────────────────────────▼─────────────────────────────────┐
│  server.ts — ONE Next.js process                              │
│    src/app/(dashboard)   Module E — 4 views  (Dev B)          │
│    src/app/api/**        REST route handlers (Dev A)          │
│    /ws                   WebSocket upgrade + hub              │
│    src/server/association.ts   Module C ★ 3-layer matching    │
│    src/server/analytics.ts     Module D                       │
│    BullMQ                periodic analytics rollups           │
└────────────────────────────┬─────────────────────────────────┘
                             ▼
        PostgreSQL 16 + TimescaleDB  ·  Redis 7
```

★ = the differentiator. See [[Home]].

### Why the processes split this way

**The sidecar is a separate process** because decoding video and running YOLO
pins a CPU core. Inside the Next.js process, a slow frame would stall the
dashboard — exactly what a live demo cannot afford.

**The WebSocket lives in `server.ts`, not a separate service.** Next's App
Router has no native WebSocket support, so `/ws` is attached to the underlying
HTTP server. That keeps UI, REST and sockets in one process and one deploy.
`next dev` on its own boots the UI but **not** `/ws` — always `npm run dev`.

**Python talks JSON over stdout, not HTTP.** No serialization framework, no port
to manage, no service discovery. The supervisor reads lines; a crash is an
`exit` event and an automatic restart.

---

## The contract is the architecture

`src/contract.ts` holds zod schemas for every REST response, every WebSocket
message, and every sidecar event. **All TypeScript types are inferred from it.**

That means the mock, the real route handlers, the ingest worker and the
dashboard all derive from one definition, and a shape cannot drift between them
without a compile error. With two developers building against this boundary in
parallel and no code review, that property is worth more than any amount of
documentation.

The worker additionally validates sidecar output at **runtime** with
`SidecarEvent.safeParse` — Python cannot be type-checked from TypeScript, so
that line is where a Python-side shape change gets caught instead of corrupting
the database.

---

## Module A — ANPR (`ml/sidecar.py`)

| Stage | Technology | Notes |
|---|---|---|
| Vehicle detection | YOLOv8n, stock COCO | car / bus / truck / motorcycle. No training needed. |
| Plate detection | YOLOv8n, **fine-tuned** | Single class, within the vehicle crop. The only model trained — see [[Model-Training]]. |
| OCR | PaddleOCR | Beats EasyOCR on Indian plates |
| Correction | `correct_plate()` | Positional character classes: `XX 00 XX 0000`. Fixes `O↔0`, `I↔1`, `B↔8`, validates the state code, and returns a penalty so a heavily-corrected read cannot masquerade as a confident one. |
| Preprocessing | CLAHE + upscaling | Night and blur |

Runs on a track's **first few frames and its best crop only** — not per-frame.

## Module B — Within-camera tracking (`ml/sidecar.py`)

ByteTrack for frame-to-frame association; pretrained OSNet-x1.0 (`torchreid`)
for a 512-dim Re-ID embedding computed **on track exit only** — the sole moment
Module C needs it, and the cheapest place to spend that CPU.

Emits a `track_closed` event carrying the embedding, colour histogram, plate,
and entry/exit times.

## Module C — Cross-camera association ★ (`src/server/association.ts`)

**Plain TypeScript.** Cosine similarity over 512 floats and a graph lookup — it
is business logic, not ML, which is why it belongs on the TS side.

```
Layer 1 — HARD MATCH (plate text)
  exact OCR match, both sides confident  →  confidence 0.99
  covers 60-70%

Layer 2 — SOFT MATCH (appearance Re-ID)
  cosine similarity of 512-dim embeddings > 0.75
  colour histogram similarity as a secondary signal
  covers 20-25% — occluded or unreadable plates

Layer 3 — SPATIAL-TEMPORAL FEASIBILITY
  camera_links gives expected travel time between two cameras
  accept only if  0.5 × expected ≤ actual ≤ 2.0 × expected
  rejects the physically impossible; disambiguates layer 2
```

Combined score when layer 1 does not fire:
`0.6 × reid_sim + 0.2 × colour_sim + 0.2 × time_score`.

**A match is confirmed only when 2 of the 3 layers agree.** That rule is the
defence against false trajectories — the most damaging thing a judge can see.

The road graph is the `camera_links` table: authored by Dev B as data alongside
the map that visualizes it, consumed by Dev A as code. One source of truth.

## Module D — Analytics (`src/server/analytics.ts`)

Counts, classification breakdown, speed, congestion score (density × inverse
speed, 0-100), flow direction, anomalies (stationary > 5 min, wrong-way, volume
spike), origin-destination aggregation. Periodic rollups run on **BullMQ**, not
a Python scheduler.

## Module E — Dashboard (`src/app/(dashboard)`)

1. **Camera grid** — 2×2 MJPEG feeds with server-drawn overlays, live detection
   sidebar, track-state colouring.
2. **City map** *(hero view)* — deck.gl `TripsLayer` for self-drawing
   trajectories, `HeatmapLayer` for congestion, `IconLayer` for cameras. Hops
   coloured by which matching layer confirmed them.
3. **Analytics** — Recharts: counts, speed distribution, congestion trend, type
   breakdown, busiest-intersection leaderboard.
4. **Vehicle search** — plate in, full trajectory and every sighting out.

---

## Tech stack

| Layer | Technology | Purpose |
|---|---|---|
| **App** | Next.js 15 (App Router) | UI, REST route handlers, one process |
| | TypeScript 5.6, strict | `noUncheckedIndexedAccess` on |
| | zod | The contract — schemas and inferred types |
| | `ws` | WebSocket, attached to the custom server |
| | deck.gl 9 · MapLibre GL 4 | GPU-accelerated map, no API key |
| | Recharts 2 | Analytics charts |
| | Drizzle ORM · `postgres` | Raw-SQL-friendly, which TimescaleDB needs |
| | BullMQ · ioredis | Queues and pub/sub |
| **Data** | PostgreSQL 16 + TimescaleDB | Storage + time-series |
| | Redis 7 | Live state, pub/sub |
| **CV (Python, `ml/` only)** | Ultralytics YOLOv8 | Vehicle + plate detection |
| | PaddleOCR | Plate text |
| | OSNet (torchreid) | Re-ID embeddings |
| | ByteTrack · OpenCV | Tracking, video |
| | **OpenVINO** | **CPU inference, int8 — 2-3× over stock torch** |
| **Infra** | Docker Compose · Node 22 | |

Absent on purpose: no FastAPI, no Flask, no Celery, no TensorRT, no CUDA.

### Why Drizzle rather than Prisma

TimescaleDB hypertables, `time_bucket()`, and continuous aggregates are raw SQL.
Drizzle passes SQL through; Prisma fights it. The schema lives in `db/schema.sql`
as the source of truth, with Drizzle types mirroring it.

---

## Repository layout

```
Argus/
├── CLAUDE.md · WORKFLOW.md · PROJECT-PLAN.md
├── package.json · tsconfig.json · next.config.ts
├── server.ts                      # Next + /api + /ws, one process
├── src/
│   ├── contract.ts                # ★ zod schemas — single source of truth
│   ├── lib/api.ts                 # the ONLY place API paths are built
│   ├── server/
│   │   ├── mock.ts                # fixtures (the unblocker)
│   │   ├── mock.selfcheck.ts      # npm run selfcheck
│   │   ├── association.ts         # Module C ★      (Dev A)
│   │   └── analytics.ts           # Module D        (Dev A)
│   └── app/
│       ├── api/mock/[...path]/    # catch-all mock routes
│       ├── api/**                 # real routes     (Dev A)
│       └── (dashboard)/**         # Module E        (Dev B)
├── worker/
│   ├── ingest.ts                  # sidecar supervisor (Dev A)
│   └── Dockerfile                 # Node + Python co-located
├── ml/                            # ← ALL the Python
│   ├── sidecar.py                 # inference, emits JSON
│   ├── train_plate.py             # Kaggle GPU / --cpu fallback
│   ├── prepare_dataset.py · export_onnx.py · kaggle_train.ipynb
│   └── requirements.txt
├── db/schema.sql
└── docker-compose.yml
```

---

## Database

Full DDL in `db/schema.sql`.

| Table | Holds | Notes |
|---|---|---|
| `cameras` | id, name, lat/lon, heading, source URI | Authored by Dev B |
| `camera_links` | Directed links with `distance_m`, `travel_time_s` | **Layer 3's data** |
| `tracks` | Per-camera track: plate, type, colour, 512-dim embedding, entry/exit | Written by the ingest worker |
| `detections` | Per-frame boxes | **TimescaleDB hypertable**, 1 h chunks |
| `matches` | Confirmed cross-camera pairs, `method` + `confidence` | Module C output |
| `trajectories` | Stitched journeys as ordered track arrays | Feeds the map |
| `analytics` | Counts, speed, congestion, type breakdown | **Hypertable**, 1 d chunks |
| `alerts` | Stationary, wrong-way, volume spike, watchlist | |

`detections` and `analytics` are hypertables because they are the two
high-volume time-series tables — the entire reason TimescaleDB is here rather
than plain Postgres.
