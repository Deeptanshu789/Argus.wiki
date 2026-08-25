# Model Training

CPU-only. This page exists because the original strategy document assumed GPU
training, and the build machine has no CUDA device. See [[Home]] for the full
hardware picture.

---

## Principle: train exactly one model

The strategy doc implies training a plate detector, a Re-ID network, and tuning
OCR. On CPU that is not affordable. Only one of the three genuinely needs it.

| Model | Decision | Why |
|---|---|---|
| **Plate detector** (YOLOv8n) | **Fine-tune locally on CPU** | COCO has no "license plate" class. This is the one model that does not exist off the shelf at the quality needed for Indian plates. |
| **Vehicle detector** | Stock `yolov8n.pt`, no training | COCO already contains car, bus, truck, motorcycle. Training adds nothing. |
| **Re-ID** (OSNet) | Pretrained `osnet_x1_0` (VeRi / Market1501), no training | Re-ID training on CPU is days, not hours. Pretrained embeddings clear a 0.75 cosine threshold, and layer 1 (plate text) already carries 60-70% of matches. |
| **OCR** (PaddleOCR) | Pretrained + regex post-correction, no training | The accuracy gap on Indian plates closes far more cheaply with `O↔0`, `I↔1`, `B↔8` correction and `XX 00 XX 0000` format validation than with CPU fine-tuning. |

**Stretch only**, if plate OCR is measurably the bottleneck after integration:
fine-tune the PaddleOCR *recognition* head (a small CRNN, cheap next to a
detector) on synthetic Indian plate crops. Not on the critical path.

---

## Configuration

Every default in `ml/train_plate.py` is chosen to make a CPU run finish
overnight rather than never.

| Setting | Value | Reason |
|---|---|---|
| `model` | `yolov8n.pt` | Nano, not `-s`/`-l`. The single biggest lever. |
| `imgsz` | `480` | `(480/640)² = 0.56×` the FLOPs of the usual 640 |
| `batch` | `16` | |
| `freeze` | `10` | Backbone frozen — backward pass only through neck and head |
| `cache` | `ram` | 30 GB available, a 3K subset fits; removes dataloader I/O |
| `workers` | `6` | Leaves ~4 threads so the laptop stays usable during the run |
| `amp` | `False` | No AMP on CPU |
| `patience` | `15` | Stop early rather than burn the whole epoch budget |
| `device` | `cpu` | |

**Subset to ~3,000 train / 400 val**, not the full 15K. Plate detection is
single-class and geometrically simple; the marginal value of images 3K-15K is
far below their CPU cost.

---

## Time estimates: local CPU vs Kaggle

Same job in both columns — YOLOv8n, single class, ~3,000 train / 400 val.

| | **Local (Ryzen AI 7 350, CPU)** | **Kaggle (free T4 ×2 / P100)** |
|---|---|---|
| Config | `imgsz=480, batch=16, freeze=10, cache=ram, workers=8` | `imgsz=640, batch=32, AMP on, device=0` |
| Per epoch | **~6-15 min** | **~20-40 s** |
| 50 epochs | **~5-12.5 hours** | **~20-35 min** |
| Setup overhead | ~0 (data already local) | ~10-20 min (upload + notebook) |
| **Total to weights** | **~5-13 hours** | **~30-55 min** |
| Speed ratio | 1× | **~15-25× faster** |
| Full 15K, 100 epochs @ 640 | ~4-8 days — **not viable** | ~3-5 hours — viable |
| Constraints | Machine thermally saturated and sluggish for the whole run | 12 h/session, 30 h/week quota; sessions die and need `--resume` |

> **Confidence in the local column is moderate, not high.** Published CPU
> throughput for YOLOv8n varies by roughly 3× across reports. That is precisely
> why the calibration run below is mandatory rather than optional. The Kaggle
> figures are firmer — T4 throughput is well characterized.

### Why local was chosen despite being 15-25× slower

The run is **unattended and overnight**. Starting at hour 0, it costs roughly
zero developer hours, and it removes three failure modes that matter during a
timed hackathon: dataset upload time, Kaggle session death, and dependence on
an external service being available when you need it. The 15× is wall-clock the
team was going to spend asleep.

### The real cost is the machine, not the clock

16 threads pinned for 5-13 hours makes the laptop hot and slow for everything
else, including Dev A's backend work. Hence:

```bash
nohup nice -n 10 python ml/train_plate.py \
      --epochs <N> --workers 6 --patience 15 > ml/train.log 2>&1 &
```

`--workers 6` plus `nice` leaves ~4 threads for interactive work. It lengthens
the run maybe 20-30%. Take that trade.

---

## Calibration: budget from measurement, not estimate

```bash
python ml/prepare_dataset.py --src <downloaded-dataset> --subset 3000 --val 400
python ml/train_plate.py --epochs 1
```

Read the reported minutes-per-epoch, then:

| Measured | Do this |
|---|---|
| **< 15 min/epoch** | `epochs = floor(available_hours × 60 / minutes_per_epoch)`, capped at 60 |
| **15-25 min/epoch** | Re-prepare at `--subset 2000`, retrain at `--imgsz 416`, re-calibrate |
| **> 25 min/epoch** | Local no longer fits. Move this one job to Kaggle (`--device 0`, ~30 min) and bring the weights back |

`ml/train_plate.py` prints this recommendation itself after a 1-epoch run.

**Escape hatch:** the script takes `--device`, so moving to Kaggle changes
nothing else in the repository.

### Go/no-go bar

`mAP50 ≥ 0.85` on val. Single-class, tight-boxed plates reach this readily.
If it stalls below 0.7 the dataset conversion is wrong, not the training —
check that labels are class `0` and boxes are normalized `xywh`.

---

## Datasets

Nothing is auto-downloaded: dataset URLs and layouts rot, and a broken
downloader at hour 0 is the worst possible time to debug one. Fetch by hand into
`--src`. Roboflow Universe is easiest since it exports YOLO format directly.

| Dataset | Use | Link |
|---|---|---|
| Roboflow Universe — Indian plates | Plate detection training | <https://universe.roboflow.com/search?q=indian+number+plate> |
| DataCluster Labs Indian plates (15K+) | Plate detection training | <https://huggingface.co/datasets/Dataclusterlabspvtltd/indian-number-plates-dataset> |
| Kaggle Indian number plates (15K+) | Plate detection training | <https://www.kaggle.com/datasets/praveen12345/indian-number-plate-detection> |
| VeRi-776 | Re-ID evaluation only (not training) | <https://github.com/JDAI-CV/VeRidataset> |
| Indian traffic footage | Demo streams | Record yourself, or YouTube |

`ml/prepare_dataset.py` handles both flat and pre-split layouts, drops
unlabelled images, and writes a valid `data.yaml`. Verify the split logic with
`python ml/prepare_dataset.py --selfcheck`.

---

## Plate formats to handle

| Type | Colour | Example |
|---|---|---|
| Private | White | `KA 01 MB 1234` |
| Commercial | Yellow | `MH 04 AQ 5678` |
| Electric | Green | `DL 01 SG 0001` |
| HSRP | White + hologram | standardized font |

Post-processing validates `XX 00 XX 0000`, checks the state code against a
list, and corrects the three OCR confusions that account for most errors:
`O↔0`, `I↔1`, `B↔8`. This is worth more than any amount of CPU fine-tuning.

---

## Inference: earning the framerate back

Training is the visible problem. **CPU inference is the one that decides
whether the demo runs.**

1. **Export to OpenVINO IR**, `int8=True`. OpenVINO runs on AMD x86 CPUs and
   typically gives 2-3× over stock PyTorch CPU. ONNX Runtime is the fallback.
   ```bash
   python ml/export_onnx.py --weights runs/detect/plate/weights/best.pt
   ```
2. **Process at 5 FPS, not 30.** ANPR does not need 30.
3. **Run expensive stages sparsely, not per-frame:**
   - Vehicle detection + ByteTrack — every processed frame
   - Plate detection + OCR — a track's first few frames and its best crop only
   - Re-ID embedding — **on track exit only**; that is the only moment
     cross-camera association needs it
4. **Budget:** 4 streams × 5 FPS = 20 vehicle-detection inferences/sec.
   Quantized YOLOv8n at 480px on 16 Zen 5 threads clears that with headroom.
   Making OCR or Re-ID per-frame does not.

If measured FPS misses the target, **cut `imgsz` before cutting features**.

### Known ceiling

CPU int8, 480px, 4 streams at 5 FPS. Upgrade paths, neither planned: the
`amdxdna` NPU at `/dev/accel/accel0`, or any CUDA machine at the venue. In both
cases the fix is re-export — nothing else in the codebase changes.
