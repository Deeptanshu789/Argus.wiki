# Build Timeline

36 hours, 2 people. The original strategy document scheduled six members; this
is the re-cut. Ownership per [[Work-Split]], commands per [[Workflow]].

**Training runs on Kaggle GPU in ~30 minutes**, not overnight on the laptop, so
it no longer dominates the schedule. `src/contract.ts` is frozen and
`src/server/mock.ts` already serves it — hours 1-3 of the original plan are done
before anyone starts. The stack is TypeScript throughout; Python appears only in
`ml/`.

---

## Phase 1 — Foundation (hours 0-10)

| Hours | Dev A | Dev B |
|---|---|---|
| 0-1 | `npm install`; `docker compose up -d db redis`; `npm run dev` | Same repo, same command — deck.gl, MapLibre, Recharts already installed |
| 0-1 | **Attach dataset on Kaggle, run `ml/kaggle_train.ipynb` (~30 min, unattended)** | Source 4 demo videos — **two must cover the same route** for Act 2 |
| 1-2 | Read `src/contract.ts` — **already frozen and serving** | ← same. `NEXT_PUBLIC_MOCK=1` is the default; start building views. |
| 2-3 | Set up the Python venv for the sidecar (`pip install -r ml/requirements.txt`) | Dashboard shell + camera grid against mock detections |
| 3-6 | Module A in `ml/sidecar.py:run()`. **Against stock `yolov8n.pt` + stub plate region.** `correct_plate()` already written and tested | deck.gl + MapLibre basemap; `TripsLayer` animating fixture trajectories |
| 6-9 | Module B in the sidecar; fill in `worker/ingest.ts:handle()` to write rows | Grid overlay states (tracked/new/lost); analytics chart shells |
| 9-10 | **Integration checkpoint — hard gate** | Author `cameras` rows: lat/lon, heading, names |

> ### Hour 10 gate
> `video → sidecar JSON → worker → Postgres → /api → WebSocket → a box on screen`
>
> with plate text on most vehicles and a 512-dim embedding on every closed track
>
> If this does not run, **stop adding features and fix it.** Everything after
> this point assumes it works.

---

## Phase 2 — Cross-camera intelligence (hours 10-20)

| Hours | Dev A | Dev B |
|---|---|---|
| 10-15 | **Module C ★** in `src/server/association.ts` — plain TypeScript: layer 1 plate, layer 2 cosine + colour, layer 3 road-graph feasibility, 2-of-3 rule | Author `camera_links`: `distance_m`, `travel_time_s` per pair → **hand to Dev A by hour 12** |
| 12-15 | | Map trajectory animation wired to WebSocket; hop colouring by `method` |
| 15-17 | Trajectory stitching; persist `matches` and `trajectories` | Vehicle search UI against mock `/api/search` |
| 15-18 | Module D in `src/server/analytics.ts`; BullMQ rollups | Analytics view on live series |
| 18-20 | Real `/api` handlers; `broadcast()` fed from Redis; set `MOCK=0` | Drop `NEXT_PUBLIC_MOCK`; the typed client means nothing else changes |

★ Module C is the differentiator. These are the hours that decide the score —
do not let anything else consume them.

---

## Phase 3 — Model swap and dashboard completion (hours 20-30)

| Hours | Dev A | Dev B |
|---|---|---|
| 20-22 | **Swap in the Kaggle weights** (they arrived hours ago): one path in the sidecar, restart the worker; measure `mAP50` and end-to-end FPS | Alert panel with acknowledge; anomaly display |
| 22-25 | Anomaly detection: stationary > 5 min, wrong-way, volume spike | Dark theme, loading and empty states, responsive layout |
| 25-28 | **Tune Module C thresholds on the 2-camera route test** — the highest-value tuning in the build | Map interaction polish: click trajectory → plate, timestamps, route |
| 28-30 | Performance: batch inference, Redis caching, trim WebSocket payloads | Origin-destination chord diagram; busiest-intersection leaderboard |

> If measured FPS misses 4 streams × 5 FPS, **cut `imgsz` before cutting
> features.** A smaller input costs a little accuracy; a dropped feature costs a
> demo act.

---

## Phase 4 — Harden and rehearse (hours 30-36)

| Hours | Dev A | Dev B |
|---|---|---|
| 30-32 | Full end-to-end run on all 4 streams; fix what breaks; stream-death handling | Run the demo script end to end, note every rough edge |
| 32-34 | Fix the rough edges Dev B found | **Record the backup demo video. Non-negotiable.** |
| 34-35 | Joint: presentation deck, edge-case notes | Joint |
| 35-36 | Joint: Q&A rehearsal — practise the questions below | Joint |

---

## Milestones

| Hour | Milestone | If missed |
|---|---|---|
| 1 | Kaggle training kicked off | ~30 min run; late start is now cheap, not fatal |
| 0 | `src/contract.ts` frozen, mocks live, typecheck green | **Already done.** Keeping it frozen is the remaining job. |
| 10 | Single-camera pipeline end to end | Stop feature work, fix it |
| 12 | `camera_links` handed to Dev A | Layer 3 untestable |
| 18 | Real WebSocket replaces mock; trained weights in | Demo on stock weights — degraded but survivable |
| 25 | First confirmed cross-camera match on demo footage | **The demo has no Act 2.** Escalate hard. |
| 34 | Backup video recorded | You are gambling the whole project on a live run |

---

## Q&A rehearsal — the questions judges actually ask

- *"What happens when the plate is unreadable?"* — Layers 2 and 3 still match.
  Show it: cover a plate in the demo footage and the trajectory still stitches.
- *"How do you know the match is correct?"* — 2 of 3 layers must agree, and
  layer 3 rejects anything physically impossible. Show a rejected candidate.
- *"What hardware does this need?"* — **None special. It runs on a laptop CPU at
  5 FPS across 4 streams, with no GPU.** For BEL that is cost per intersection, and it is a
  genuine advantage, not an excuse.
- *"How does it scale to 200 cameras?"* — Per-camera workers are independent;
  Module C is the only shared component and it queries by time window and
  road-graph adjacency, not all-pairs.
- *"Is this legal / privacy-safe?"* — Plate data is retained per policy in the
  `tracks` table with timestamps; nothing is exported. Say what the system does,
  do not overclaim a compliance story you have not built.
