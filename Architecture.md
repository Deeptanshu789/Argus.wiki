# Architecture

---

## System

```
┌──────────────────────────────────────────────────────────────┐
│                  FRONTEND — React 18 (Dev B)                  │
│  ┌───────────┐ ┌────────────┐ ┌──────────┐ ┌───────────────┐ │
│  │ Camera    │ │ City Map   │ │ Analytics│ │ Vehicle       │ │
│  │ Grid      │ │ deck.gl +  │ │ Recharts │ │ Search        │ │
│  │ (4 feeds) │ │ MapLibre   │ │          │ │               │ │
│  └─────┬─────┘ └─────┬──────┘ └────┬─────┘ └───────┬───────┘ │
│        └─────────────┴─────────────┴───────────────┘         │
└────────────────────────────┬─────────────────────────────────┘
                             │  REST + WebSocket  ── API-Contract
┌────────────────────────────┴─────────────────────────────────┐
│                  BACKEND — FastAPI (Dev A)                    │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │            API Gateway + WebSocket Hub                   │ │
│  └───────┬─────────────────┬──────────────────┬────────────┘ │
│          ▼                 ▼                  ▼              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │ A. ANPR      │  │ B. Tracker   │  │ D. Analytics │        │
│  │ YOLOv8n +    │  │ ByteTrack +  │  │ counts,speed │        │
│  │ PaddleOCR    │  │ OSNet Re-ID  │  │ congestion   │        │
│  └───────┬──────┘  └──────┬───────┘  └──────┬───────┘        │
│          └────────────────┴─────────────────┘                │
│                           ▼                                  │
│         ┌──────────────────────────────────────┐             │
│         │  C. Cross-Camera Association Engine  │  ★           │
│         │  plate → Re-ID → spatial-temporal    │             │
│         └──────────────────┬───────────────────┘             │
│                            ▼                                 │
│   ┌──────────────┐  ┌──────────────────────────────┐         │
│   │ Redis        │  │ PostgreSQL 16 + TimescaleDB  │         │
│   │ cache/pubsub │  │ detections, tracks, matches, │         │
│   │ + Celery     │  │ trajectories, analytics      │         │
│   └──────────────┘  └──────────────────────────────┘         │
└──────────────────────────────────────────────────────────────┘
```

★ = the differentiator. See [[Home]].

---

## Module A — ANPR engine

Camera frame → detected plate → text.

| Stage | Technology | Notes |
|---|---|---|
| Vehicle detection | YOLOv8n (stock COCO) | car / bus / truck / motorcycle. No training needed. |
| Plate detection | YOLOv8n, **fine-tuned** | Single class, within the vehicle crop. The only model trained locally — see [[Model-Training]]. |
| OCR | PaddleOCR v2 | Beats EasyOCR on Indian plates |
| Post-processing | Regex + state-code validation | `XX 00 XX 0000`; corrects `O↔0`, `I↔1`, `B↔8` |
| Preprocessing | CLAHE + upscaling | For blurry and night plates |

Runs on a track's **first few frames and its best crop only** — not per-frame.

## Module B — Within-camera tracking

| Component | Technology | Why |
|---|---|---|
| Tracker | ByteTrack | Fast, handles occlusion, associates even low-confidence detections |
| Appearance | OSNet-x1.0 (torchreid), pretrained | 512-dim Re-ID embedding per vehicle |

The embedding is computed **on track exit only** — the sole moment Module C
needs it, and the cheapest possible place to spend that CPU.

Each track produces:

```json
{
  "track_id": "CAM1_T42",
  "camera_id": "CAM1",
  "plate_text": "KA01MB1234",
  "plate_conf": 0.97,
  "vehicle_type": "car",
  "color": "white",
  "embedding": [0.12, -0.45, "…512 dims"],
  "entry_time": "2026-08-24T10:00:01Z",
  "exit_time":  "2026-08-24T10:00:08Z"
}
```

## Module C — Cross-camera association ★

The three layers, and the rule that a confirmed match needs **2 of 3 to agree**:

```
Layer 1 — HARD MATCH (plate text)
  exact OCR string match, both sides confident  →  confidence 0.99
  covers 60-70%

Layer 2 — SOFT MATCH (appearance Re-ID)
  cosine similarity of 512-dim OSNet embeddings > 0.75
  colour histogram similarity as a secondary signal
  covers 20-25% — occluded or unreadable plates

Layer 3 — SPATIAL-TEMPORAL FEASIBILITY
  road graph gives an expected travel time between two cameras
  accept only if  0.5 × expected ≤ actual ≤ 2.0 × expected
  rejects the physically impossible; disambiguates layer 2
```

Combined score when layer 1 does not fire:
`0.6 × reid_sim + 0.2 × colour_sim + 0.2 × time_score`.

The road graph is the `camera_links` table — authored by Dev B as data,
consumed by Dev A as code. That is a deliberate seam: it lets the map and the
matching engine share one source of truth.

## Module D — Analytics

| Analytic | Computation | Output |
|---|---|---|
| Vehicle count | Unique track IDs per camera per window | Time-series |
| Classification | YOLO class labels | Breakdown per camera |
| Speed | Landmark distance ÷ frame time delta | km/h per segment |
| Congestion score | Density × inverse speed, normalized 0-100 | Colour-coded segments |
| Flow direction | Entry/exit side per camera | Flow arrows on the map |
| Anomalies | Stationary > 5 min, wrong-way, volume spike | Live alerts |
| Origin-destination | Cross-camera trajectories aggregated by zone | Chord diagram |

## Module E — Dashboard

Four views, all owned by Dev B:

1. **Camera grid** — 2×2 live feeds with bounding boxes, plate text, vehicle
   type. Colour-coded by track state (green tracked / yellow new / red lost).
2. **City map** *(the hero view)* — deck.gl `TripsLayer` animating trajectories
   that draw themselves along roads, `HeatmapLayer` for congestion refreshed
   every 5 s, `IconLayer` for camera positions. Click a trajectory for its
   plate, timestamps, and full route.
3. **Analytics** — live counts, speed distribution, congestion trend, type
   breakdown, busiest-intersection leaderboard.
4. **Vehicle search** — plate number in, full trajectory and every sighting out.

---

## Tech stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 18 | UI |
| | deck.gl 9.x | GPU-accelerated geospatial layers |
| | MapLibre GL JS 4.x | 3D basemap, no API key required |
| | Recharts 2.x | Analytics charts |
| **Backend** | FastAPI 0.110+ | REST + WebSocket |
| | Redis 7 | Live state cache, pub/sub |
| | PostgreSQL 16 + TimescaleDB 2.x | Storage + time-series analytics |
| | Celery 5.x | Async video processing tasks |
| **ML / CV** | Ultralytics YOLOv8 | Vehicle and plate detection |
| | PaddleOCR 2.7+ | Plate text |
| | OSNet (torchreid) | Re-ID embeddings |
| | ByteTrack | Multi-object tracking |
| | OpenCV 4.9+ | Video and image transforms |
| | **OpenVINO** | **CPU inference, int8 — 2-3× over stock torch** |
| **Infra** | Docker Compose | Local multi-container deployment |

Note what is *absent*: no TensorRT, no CUDA, no `--half`. See [[Home]].

---

## Repository layout

```
Argus/
├── CLAUDE.md                    # local context for Claude Code sessions
├── WORKFLOW.md                  # the runbook (mirrored as [[Workflow]])
├── PROJECT-PLAN.md              # full plan and rationale
├── docker-compose.yml           # db, redis, backend, worker, frontend
├── db/
│   └── schema.sql               # shared contract — announce changes
├── ml/                          # Dev A
│   ├── prepare_dataset.py       # subset + split + data.yaml  (--selfcheck)
│   ├── train_plate.py           # CPU-tuned YOLOv8n fine-tune
│   └── export_onnx.py           # OpenVINO int8 export
├── backend/                     # Dev A — created at hour 0
│   ├── main.py                  # FastAPI app + WebSocket hub
│   ├── pipeline.py              # Modules A + B
│   ├── association.py           # Module C ★
│   ├── analytics.py             # Module D
│   └── tasks.py                 # Celery
├── frontend/                    # Dev B — created at hour 0
│   └── src/views/{Grid,Map,Analytics,Search}
└── demo/                        # sample videos (gitignored)
```

`backend/` and `frontend/` are deliberately **not** pre-scaffolded. Each owner
creates their own tree — pre-building someone else's directory structure is
work that gets deleted.

---

## Database

Full DDL in `db/schema.sql`. Shape:

| Table | Holds | Notes |
|---|---|---|
| `cameras` | Camera id, name, lat/lon, heading, source URI | Authored by Dev B |
| `camera_links` | Directed road links with `distance_m`, `travel_time_s` | **Layer 3's data** |
| `tracks` | One row per vehicle track per camera; plate, type, colour, 512-dim embedding, entry/exit | |
| `detections` | Per-frame boxes | **TimescaleDB hypertable**, 1 h chunks |
| `matches` | Confirmed cross-camera pairs with `method` and `confidence` | Module C's output |
| `trajectories` | Stitched multi-camera journeys as ordered track arrays | Feeds the map |
| `analytics` | Per-camera counts, speed, congestion, type breakdown | **Hypertable**, 1 d chunks |
| `alerts` | Stationary, wrong-way, volume spike, watchlist hits | |

`detections` and `analytics` are hypertables because they are the two
high-volume time-series tables — that is the entire reason TimescaleDB is in
the stack rather than plain Postgres.
