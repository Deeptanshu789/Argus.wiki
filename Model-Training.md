# Model Training

**Training runs on Kaggle GPU. Inference runs on the local CPU.**

That split is the whole story of this page. The build machine has no CUDA device
(see [[Home]]), so training there costs 5-13 hours for a job a free Kaggle T4
finishes in about half an hour. Training moved. Inference could not — the demo
runs on the laptop — so every runtime decision below is still CPU-shaped.

---

## Principle: train exactly one model

The strategy doc implies training a plate detector, a Re-ID network, and tuning
OCR. On CPU that is not affordable. Only one of the three genuinely needs it.

| Model | Decision | Why |
|---|---|---|
| **Plate detector** (YOLOv8n) | **Fine-tune on Kaggle GPU** | COCO has no "license plate" class. This is the one model that does not exist off the shelf at the quality needed for Indian plates. |
| **Vehicle detector** | Stock `yolov8n.pt`, no training | COCO already contains car, bus, truck, motorcycle. Training adds nothing. |
| **Re-ID** | Ultralytics BoT-SORT `with_reid`, no training, no separate model | No installable `torchreid` (PyPI's is an unofficial 0.2.5 fork), and training a Re-ID net is days even on a GPU. BoT-SORT reuses the detector's features. Pretrained embeddings clear a 0.75 cosine threshold, and layer 1 (plate text) already carries 60-70% of matches. |
| **OCR** (PaddleOCR) | Pretrained + regex post-correction, no training | The accuracy gap on Indian plates closes far more cheaply with `O↔0`, `I↔1`, `B↔8` correction and `XX 00 XX 0000` format validation than with CPU fine-tuning. |

**Stretch only**, if plate OCR is measurably the bottleneck after integration:
fine-tune the PaddleOCR *recognition* head (a small CRNN, cheap next to a
detector) on synthetic Indian plate crops. Not on the critical path.

---

## Running it

Upload `ml/kaggle_train.ipynb` to Kaggle.

| Kaggle setting | Value |
|---|---|
| Accelerator | **GPU T4 x2** (or P100) |
| Internet | **On** — needed for `pip install` and the repo clone |
| Add Data | an Indian plate dataset in YOLO format |

Set `SRC` to the attached dataset path, then Run All.

The notebook clones this repository and calls `ml/prepare_dataset.py` and
`ml/train_plate.py`. **No training code is duplicated in the notebook**, so the
Kaggle path and the local path cannot drift apart.

### Configuration

`ml/train_plate.py` defaults to the GPU preset; `--cpu` flips the whole thing.
Any flag passed explicitly still wins over the preset.

| Setting | GPU (default) | `--cpu` fallback | Why they differ |
|---|---|---|---|
| `model` | `yolov8n.pt` | `yolov8n.pt` | Nano either way — it is the deployment target, not a training compromise |
| `imgsz` | `640` | `480` | `(480/640)² = 0.56×` the FLOPs. Pure CPU concession. |
| `batch` | `32` | `16` | VRAM vs RAM |
| `freeze` | `0` | `10` | **Freezing the backbone costs accuracy.** It is a CPU concession; on a T4 there is no reason to pay it. |
| `amp` | `True` | `False` | No AMP on CPU |
| `workers` | `4` | `6` | Locally, leave ~4 threads so the laptop stays usable |
| `cache` | `ram` | `ram` | Kills dataloader I/O in both cases |
| `patience` | `15` | `15` | Early stop |

### Subset size

The CPU plan capped the subset at ~3,000 train / 400 val because images 3K-15K
were not worth their CPU cost. **On a GPU that constraint is gone.** Start at
3,000 to get a result fast, and if `mAP50` disappoints, raise `SUBSET` toward
the full 15,000 and re-run — it costs minutes, not days.

---

## Timings

Same job in both columns: YOLOv8n, single class, ~3,000 train / 400 val.

| | **Kaggle (free T4 ×2 / P100)** | **Local CPU fallback** |
|---|---|---|
| Config | `imgsz=640, batch=32, amp, freeze=0` | `--cpu`: `imgsz=480, batch=16, freeze=10` |
| Per epoch | **~20-40 s** | **~6-15 min** |
| 50 epochs | **~20-35 min** | **~5-12.5 hours** |
| Setup overhead | ~10-20 min (attach dataset, notebook) | ~0 |
| **Total to weights** | **~30-55 min** | **~5-13 hours** |
| Speed ratio | **~15-25× faster** | 1× |
| Full 15K, 100 epochs @ 640 | ~3-5 hours — viable | ~4-8 days — **not viable** |
| Constraints | 12 h/session, 30 h/week; sessions can die → `--resume` | Machine thermally saturated and sluggish throughout |

> Confidence in the Kaggle column is good — T4 throughput is well
> characterized. Confidence in the CPU column is moderate: published CPU
> throughput for YOLOv8n varies by roughly 3× across reports. That is why the
> `--cpu` path still prints a calibration recommendation after a 1-epoch run,
> and the GPU path does not need one.

### Local fallback procedure

Only if Kaggle is unavailable.

```bash
python ml/prepare_dataset.py --src <dataset> --subset 3000 --val 400
python ml/train_plate.py --cpu --epochs 1      # calibration — read the time
nohup nice -n 10 python ml/train_plate.py --cpu --epochs <N> > ml/train.log 2>&1 &
```

| Measured | Do this |
|---|---|
| **< 15 min/epoch** | `epochs = floor(available_hours × 60 / minutes_per_epoch)`, cap 60 |
| **15-25 min/epoch** | Re-prepare at `--subset 2000`, retrain at `--imgsz 416` |
| **> 25 min/epoch** | Stop. Get to Kaggle. |

`nice -n 10` plus `--workers 6` leaves ~4 threads for interactive work. It
lengthens the run maybe 20-30%; take that trade, because 16 threads pinned for
hours makes the laptop useless for the backend work happening in parallel.

### Go/no-go bar

`mAP50 ≥ 0.85` on val. Single-class, tight-boxed plates reach this readily.
If it stalls below 0.7 the dataset conversion is wrong, not the training —
check that labels are class `0` and boxes are normalized `xywh`.

---

## Datasets

Nothing is auto-downloaded: dataset URLs and layouts rot, and a broken
downloader at hour 0 is the worst possible time to debug one. On Kaggle, use
**Add Data** to attach one; locally, fetch by hand into `--src`. Roboflow
Universe is easiest since it exports YOLO format directly.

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

Training moved to a GPU. **Inference did not** — the demo runs on the laptop,
and this is the part that decides whether it holds framerate.

The trained weights are consumed by `ml/sidecar.py`, the one Python process
that runs at application runtime. Everything downstream of it — association,
analytics, API, UI — is TypeScript. See [[Architecture]].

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
