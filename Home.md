# Argus

**City-wide ANPR and cross-camera vehicle trajectory tracking.**

| | |
|---|---|
| Problem statement | **SIH26127** |
| Organization | Bharat Electronics Limited (BEL) |
| Theme / track | Smart Automation / Software |
| Team | 2 people |
| Build window | 36 hours |

Argus ingests multiple city camera feeds and produces three things at once:
license plates read from moving vehicles, the **same vehicle tracked across
different cameras**, and live traffic analytics — congestion, counts, speed,
flow, anomalies — on a 3D city map.

---

## The one thing that matters

Any team can ship single-camera ANPR. What wins is **cross-camera
re-identification**: proving that the white car that left Camera 1 is the same
car that arrived at Camera 3 two minutes later, and drawing its route.

Argus does this with a **three-layer matching engine**:

| Layer | Method | Covers |
|---|---|---|
| 1 — Hard match | Exact plate text from OCR | 60-70% of cases |
| 2 — Soft match | OSNet Re-ID embedding, cosine similarity > 0.75, plus colour histogram | 20-25% (occluded or unreadable plates) |
| 3 — Spatial-temporal | Road-graph travel-time feasibility; rejects matches that violate physics | Edge cases, disambiguates layer 2 |

A match is confirmed when **2 of the 3 layers agree**. That rule is the defence
against false trajectories, which are the most damaging failure a judge can see.

**40% of total effort belongs to this engine.** Do not let dashboard polish eat
its hours.

---

## Hardware reality

The build machine has **no NVIDIA GPU**. Every decision in this wiki follows
from that.

| | |
|---|---|
| CPU | AMD Ryzen AI 7 350 — 8 cores / 16 threads, Zen 5 |
| GPU | Radeon 860M integrated. **ROCm not installed** — unofficial support for this chip, deliberately not attempted |
| NPU | XDNA2 at `/dev/accel/accel0`, `amdxdna` driver loaded. **Out of scope** — Linux Ryzen AI stack is immature and inference-only |
| RAM | 30 GB |
| Disk | ~76 GB free |

Consequences: **training runs on Kaggle GPU** (~30 min for the plate detector),
while **all inference stays on this CPU**, inside `ml/sidecar.py` — export to OpenVINO int8, process
video at 5 FPS rather than 30, and run OCR and Re-ID sparsely rather than
per-frame. Only one model is trained at all; everything else uses pretrained
weights. See [[Model-Training]].

---

## Quickstart

```bash
git clone https://github.com/Deeptanshu789/Argus.git && cd Argus
npm install && cp .env.example .env.local
docker compose up -d db redis
npm run dev                       # UI + /api + /ws on :3000
```

Then <http://localhost:3000>, or `curl localhost:3000/api/mock/cameras`.

The mock API already serves every shape in [[API-Contract]], so the dashboard is
unblocked before any of the CV pipeline exists. Training happens separately on
Kaggle via `ml/kaggle_train.ipynb`.

### The stack is TypeScript

Next.js 15 App Router end to end — UI, REST handlers and the WebSocket hub in
one process. **Python is quarantined to `ml/`**: model training (on Kaggle) and
one inference sidecar per camera that emits JSON to a Node supervisor. No
FastAPI, no Flask, no Celery. See [[Architecture]].

Full runbook: [[Workflow]].

---

## Pages

| Page | What's in it |
|---|---|
| [[Workflow]] | **The runbook.** Stage-by-stage commands, in order, by owner. |
| [[Prompt-Backend]] | Drop-in agent task for the backend + CV developer |
| [[Prompt-Frontend]] | Drop-in agent task for the frontend developer |
| [[Architecture]] | Modules A-E, service diagram, tech stack, repo layout, DB schema |
| [[Model-Training]] | CPU-only training plan, local vs Kaggle timings, calibration procedure |
| [[API-Contract]] | The seam between the two devs — every endpoint and message shape |
| [[Work-Split]] | Who owns what, handoffs, merge policy |
| [[Build-Timeline]] | The 36 hours, re-cut for 2 people |
| [[Demo-Script]] | The 4-act, 8-minute judge demo |

---

## State of play

| Piece | Status |
|---|---|
| `src/contract.ts` · `src/server/mock.ts` | Done, selfchecked |
| **Module C — cross-camera association ★** | **Done, selfchecked** |
| Module D — analytics and anomalies | Done, selfchecked |
| `worker/ingest.ts` | Supervises sidecars, validates, associates. DB writes TODO |
| `ml/sidecar.py` | Event contract, plate correction, `--source demo`. `run()` TODO |
| Dashboard (`src/app/(dashboard)`) | Not started — see [[Prompt-Frontend]] |
| Real `/api/*` routes, Drizzle layer | Not started — see [[Prompt-Backend]] |
| Trained plate weights | Not started — needs a Kaggle run, [[Model-Training]] |

The whole Python → JSON → worker → match path runs today with no video, no
models and no GPU:

```bash
ARGUS_PYTHON=python3 ARGUS_CAMERAS='CAM1=demo,CAM3=demo' npm run worker
# [MATCH] CAM1->CAM3 KA05MR7821 via plate conf 0.99 in 164s
#         [plate+reid+spatial_temporal]
```

---

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Training not finished when needed | Detector unusable at demo time | Kaggle GPU run is ~30 min, so this is largely defused. Still develop against stock `yolov8n.pt` + a stub plate region — weights are a one-line swap. |
| ANPR fails on blurry or night plates | Trajectory matching degrades | CLAHE contrast enhancement + upscaling before OCR; fall back to Re-ID-only matching (layer 2 + 3) |
| Cross-camera false positives | Wrong trajectories shown to judges | Require 2 of 3 layers to agree; strict travel-time feasibility window (0.5x to 2.0x the estimate) |
| CPU can't sustain 4 streams | Dropped frames, laggy demo | 5 FPS not 30; OpenVINO int8; OCR only on best crop; Re-ID only on track exit |
| No GPU at the venue | Same | Already the design assumption — nothing to change |
| **Live demo crashes** | Presentation lost | **Pre-recorded backup video by hour 34. Non-negotiable.** |
| 2-person split serializes | Frontend idles 20 hours | Freeze [[API-Contract]] in hour 0-2; Dev B builds against `/api/mock/*` fixtures |

---

## Scoring against the SIH rubric

| Criterion | Argument |
|---|---|
| **Innovation (20%)** | The three-layer matching engine is genuinely uncommon — most deployed systems match on plate text alone and fail the moment a plate is unreadable |
| **Technical feasibility (30%)** | Working prototype on 4 streams with proven open-source models, no vendor lock-in, and — notably — **no GPU requirement**, which lowers BEL's deployment cost per intersection |
| **Impact (50%)** | BEL builds smart-city infrastructure for Indian government. Traffic management, law enforcement (stolen-vehicle tracing), and urban planning from one deployment |
