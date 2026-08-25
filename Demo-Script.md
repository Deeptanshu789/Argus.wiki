# Demo Script

Eight minutes, four acts, built to escalate. Act 2 is the one that wins; every
other act exists to set it up or cash it in.

**Before you start:** the backup video is recorded and open in a second window.
If anything freezes for more than ten seconds, switch to it and keep narrating.
Do not debug in front of judges.

---

## Setup checklist

- [ ] 4 streams playing, all cameras `online`
- [ ] Database has at least 20 minutes of prior data so charts are not empty
- [ ] At least one **known-good cross-camera match** verified in the footage —
      rehearsed, timestamped, and reproducible
- [ ] Backup video open in a second window
- [ ] Browser zoomed so plate text is readable from the back of the room
- [ ] Laptop plugged in; training **stopped** (it will otherwise steal the CPU
      you need for inference)

---

## Act 1 — The basics (2 min)

> "Argus is processing four live camera feeds simultaneously."

- Camera grid, all four feeds, boxes tracking vehicles live
- Zoom one detection: plate text extracted, confidence shown
- Point at the colour coding: green tracked, yellow new, red lost

> "It handles Indian HSRP plates, older formats, commercial yellow plates, and
> dirty or partially occluded ones — with contrast enhancement and format
> validation on the OCR output."

**Do not linger here.** Every team has this. Two minutes, then move.

---

## Act 2 — The magic (3 min) ★

> "Now watch what happens when the same vehicle appears on a different camera."

1. A vehicle exits Camera 1.
2. About two minutes later it enters Camera 3.
3. The match banner fires:
   `🔗 MATCH — KA 05 MR 7821 — CAM1 → CAM3 — travel time 2m 14s — method: plate`
4. Switch to the **city map**. The trajectory draws itself along the road
   between the two cameras.
5. Click the trajectory: plate, every sighting, full route.

Then explain the mechanism — briefly, because this is the technical claim:

> "Three layers. Exact plate text handles most cases. When the plate is
> unreadable we fall back to a 512-dimensional appearance embedding — the
> vehicle's visual signature. And both are checked against a road graph: if the
> travel time between two cameras is physically impossible, we reject the match
> outright. We confirm only when two of the three layers agree."

### The moment that lands

Have a second vehicle ready whose **plate is unreadable** — occluded, angled, or
dirty — and which still matches across cameras on Re-ID plus travel-time
feasibility. Show the method field reading `reid` instead of `plate`.

> "No plate. Still tracked."

That is the single most convincing ten seconds in the demo, because it is the
thing plate-only systems cannot do.

---

## Act 3 — The intelligence (2 min)

> "This is not just tracking. It is city-wide traffic intelligence."

- Congestion heatmap pulsing on the map, refreshing live
- Analytics: counts per junction, speed distribution, congestion trend
- An anomaly alert firing: `⚠ Stationary vehicle at CAM2 — 7m 12s`

> "A traffic command centre gets this in real time — where congestion is
> building, which junctions are over capacity, and what is anomalous, without a
> human watching four screens."

---

## Act 4 — The power (1 min)

> "And for law enforcement."

- Type a plate into vehicle search
- Full trajectory on the map, every camera sighting with timestamps, last seen
  location

> "Stolen vehicle scenario: authorities trace the exact route in seconds instead
> of reviewing footage manually across every camera in the city."

---

## Closing line

> "Argus runs entirely on open-source models, needs no GPU — this is a laptop
> CPU — and integrates with the camera infrastructure BEL already deploys."

The no-GPU point is not an apology. It is **cost per intersection**, and for a
government deployment that is the number that decides whether a system ships.

---

## If something breaks

| Symptom | Do this |
|---|---|
| A stream freezes | Keep talking, switch to another camera in the grid |
| No match fires in Act 2 | Use vehicle search on the rehearsed plate — same story, different route into it |
| Map is blank | Switch to the analytics view, come back |
| Anything frozen > 10 s | **Switch to the backup video.** Narrate over it as if planned. |

Never say "it usually works". Say what the system does, and show the recording.
