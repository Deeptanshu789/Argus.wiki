# Work Split

Two people. The original strategy document assumed six, so every allocation in
it has been re-cut.

**Model training belongs to the repo owner and runs on Kaggle** — it is not on
either developer's critical path. Everything else splits along a **backend /
frontend** line, because that boundary is already a real interface
([[API-Contract]]) rather than an invented one, and `backend/mock.py` already
implements it.

| | **Dev A** | **Dev B** |
|---|---|---|
| Role | Server, ingest, CV sidecar | Dashboard + demo |
| Owns | `src/server/**`, `src/app/api/**`, `worker/**`, `ml/**`, `db/**`, `server.ts` | `src/app/(dashboard)/**`, `src/components/**`, `demo/**` |
| Modules | A (ANPR), B (Tracking), **C (Cross-camera) ★**, D (Analytics) | E (Dashboard) |

Shared, changed by neither alone: **`src/contract.ts`** and `db/schema.sql`.

One Next.js app, two disjoint subtrees. The seam is a typed one — every response
shape is inferred from `src/contract.ts`, so a drift between the two halves is a
compile error rather than a runtime surprise at hour 30.

---

## Dev A — ML and backend

**Model integration** (training itself happens on Kaggle, outside this split)
- Consume the trained weights — see [[Model-Training]]
- OpenVINO int8 export, FPS measurement on the demo machine

**Module A — ANPR** (`ml/sidecar.py` — the only runtime Python)
- YOLOv8 vehicle detection, plate detection on the crop
- PaddleOCR + `correct_plate()` positional correction and state-code validation
- CLAHE preprocessing for night and blur
- Emit newline-delimited JSON; stdout is JSON only, diagnostics to stderr

**Module B — Tracking**
- ByteTrack integration
- OSNet Re-ID embeddings, computed on track exit only

**Module C — Cross-camera association ★** *(the differentiator — protect these hours)*
- Layer 1 plate matching
- Layer 2 embedding cosine similarity + colour histogram
- Layer 3 road-graph travel-time feasibility
- The 2-of-3 confirmation rule; trajectory stitching

**Module D — Analytics**
- Counts, classification, speed, congestion scoring
- Anomaly detection: stationary, wrong-way, volume spike
- Origin-destination aggregation

**Platform** (TypeScript)
- `worker/ingest.ts` — sidecar supervisor, contract validation, DB writes
- `/api` route handlers and the `/ws` hub in `server.ts`
- Drizzle over Postgres/TimescaleDB, Redis pub/sub, BullMQ rollups
- Docker Compose

**No Python outside `ml/`.** No FastAPI, no Flask, no Celery — `ws` and BullMQ
are already dependencies and cover both jobs.
- **`backend/mock.py` already ships** and serves the full contract. Dev A's job
  is to replace each route with the real implementation behind identical shapes,
  and to say so when a shape must change

---

## Dev B — Frontend and demo

**Module E — the four views**
- Camera grid: 4 MJPEG feeds with server-drawn overlays, track-state colouring
- **City map** *(hero view)*: deck.gl `TripsLayer` animated trajectories,
  `HeatmapLayer` congestion, `IconLayer` cameras, click-through to route detail
- Analytics: live counts, speed distribution, congestion trend, type breakdown,
  busiest-intersection leaderboard
- Vehicle search: plate in, full trajectory and sighting timeline out

**Platform**
- Consume `connect()` from `src/lib/api.ts` (reconnect already handled); one subscription at the shell, fanned out to views
- Alert panel with acknowledge
- Dark theme, loading and empty states, responsive layout

**Data authoring** *(feeds Dev A's Module C)*
- Camera placements: lat/lon, heading, names
- Road links: `distance_m` and `travel_time_s` between camera pairs

> This is the one place the split is not clean, and it is deliberate. The road
> graph is **data, not code** — it is authored alongside the map that visualizes
> it, and consumed by the matching engine. One source of truth, in
> `camera_links`. If Dev A had to author it, the map and the engine would drift
> apart.

**Demo**
- Source or record 4 Indian traffic videos, including two of the same route for
  the cross-camera demonstration
- **Backup demo video by hour 34 — non-negotiable**
- Presentation deck, Q&A rehearsal notes

---

## Handoffs

There are only four, and three of them are one-directional.

| # | When | From → To | What |
|---|---|---|---|
| 1 | **Done** | — | `src/contract.ts` frozen, `src/server/mock.ts` serving it. Dashboard unblocked from minute one. |
| 2 | Hour ~12 | B → A | `cameras` and `camera_links` populated. Layer 3 cannot be tested without it. |
| 3 | Hour ~18 | A → B | Real WebSocket replaces mock. Frontend flips one env var. |
| 4 | Hour ~20 | A → A | Trained weights swapped in; one config path. |

Handoff 1 is the critical one. If it slips, everything after it slips.

---

## What each person must NOT do

- **Dev A does not touch `src/app/(dashboard)/**` or `src/components/**`.** If a
  view needs different data, change the contract and tell Dev B.
- **Dev B does not touch `src/server/**`, `src/app/api/**`, `worker/**`, or
  `ml/**`.** If a shape is wrong, say so; do not patch the route handler.
- **Neither person changes `src/contract.ts` or `db/schema.sql` silently.**

This is not ceremony. With two people and no code review, an unannounced shape
change costs an hour of confused debugging at exactly the moment neither of you
has an hour.

---

## Merge policy

Two people, one `main`, no PRs — review overhead is not worth it at this
timescale.

- The two subtrees are disjoint; conflicts should be near zero.
- `npm run check` and `npm run selfcheck` must pass before every push.
- Commit small and push often. A four-hour local branch is how you get a merge
  conflict in a 36-hour build.
- `git pull --rebase` before pushing.
- Never commit weights, datasets, or `runs/` — they are gitignored, keep it that
  way.
- Contract or schema change → say it out loud, then push.

---

## When one person finishes early

Priority order for spare capacity, highest first:

1. **Module C accuracy** — threshold tuning on the 2-camera test. This is what
   the score rests on.
2. **The backup demo video** — if it is not recorded, record it.
3. **End-to-end robustness** — what happens when a stream dies mid-demo?
4. UI polish.

Note that polish is last. A beautiful dashboard showing a false trajectory is
worse than a plain one showing a true one.
