# yolox-dmc-inference

Standalone **DMC_Inspector** pipeline: polygon **YOLOX** detection (640 / ROI refine) + **LGBM** part verdict, ONNX Runtime (CPU / OpenVINO / CUDA), Windows binary.

---

## License & Commercial Restrictions

* **Project License:** Proprietary **Non-Commercial Research and Educational License** — [LICENSE.md](LICENSE.md).
* **Non-commercial use only:** Running the binary, configs, or weights on production lines, factory floors, or for commercial automation is **prohibited**.
* **Independent research:** Personal project on privately owned hardware; not affiliated with any employer or brand.

---

## Training Methodology & Data (Synthetic Only)

PoC focused on **structural layout** of DMC frames and peened marks.

* **Synthetic dataset:** Training images from [DPM-Pattern-Image-Generator](https://github.com/olesha-ai/DPM-Pattern-Image-Generator).
* **No factory validation:** Not trained on proprietary shop-floor parts; domestic checks used a webcam and **printed synthetic sheets**.
* **Good vs defect patterns** (reference samples):

| Reference (`good_DMC.png`) | Multi-defect (`bad_DMC.png`) |
|:---:|:---:|
| ![Good DMC](good_DMC.png) | ![Bad DMC](bad_DMC.png) |

---

## Application Screenshots

### Inspection (live)

![Inspection](maininfer.jpg)

### Application startup

![Startup](zastavka.jpg)

### Inference speed (console)

![Inference timings](infer.jpg)

### Reference hardware (CPU)

![CPU platform](CPU.jpg)

---

## Configuration (`settings.json`)

Runtime tuning without recompiling:

```json
{
  "camera_index": 0,
  "model": "model\\polygon_YOLOXV1.onnx",
  "cat_model": "model\\lgbm.onnx",
  "conf": 0.5,
  "iou": 0.2,
  "ort_provider": "cpu",
  "ort_intra_threads": 6,
  "ort_inter_threads": 1,
  "refine_tensor_size": 256,
  "part_verdict_collect_ms": 1000,
  "memory_diag_enabled": false,
  "conveyor_grid_hud": true
}
```

| Field | Role |
|--------|------|
| `ort_provider` | `cpu`, `openvino`, or `cuda` (DLLs under `lib/`) |
| `ort_intra_threads` / `ort_inter_threads` | ONNX Runtime thread pools |
| `model` / `cat_model` | YOLOX ONNX + LGBM verdict ONNX |
| `refine_tensor_size` | ROI refine input (e.g. 256 or 320) |
| `part_verdict_collect_ms` | Cat/LGBM voting window before PASS/FAIL lock |
| `memory_diag_enabled` | `true` → append memory lines under `logs/` |
| `conveyor_grid_hud` | 3×3 station grid overlay |

OpenVINO/CUDA keys are optional when those providers are selected (see shipped `settings.json` examples in **Releases**).

---

## Third-party components

YOLOX (Apache 2.0), ONNX Runtime (MIT), OpenVINO (Apache 2.0). This binary, UI, and bundle layout remain under [LICENSE.md](LICENSE.md).

---

## Release layout

Extract the archive from **Releases**:

```text
DMC_Inspector/
  DMC_Inspector.exe
  settings.json
  model/
    polygon_YOLOXV1.onnx
    lgbm.onnx
  lib/          # ORT providers (cpu, openvino, …)
  ico/
  logs/
```

olesha-ai@proton.me
