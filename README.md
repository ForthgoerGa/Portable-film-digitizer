# Portable Automated Macro-Stitching Film Digitizer

A standalone, battery-powered analog film digitizer combining a **12 MP Sony IMX477 macro optical stack**, an **orthogonal NEMA 17 X–Y linear stage** driven at 1/16 microstepping (`0.625 µm/step`), deterministic **STM32 UART motion control**, a **Raspberry Pi 4 scanner server**, and a **local LAN FastAPI orchestrator** executing per-tile 12-bit Bayer-RAW physical negative inversion and VLM-guided routing.

![Working hardware prototype beside the One-Click Scan FastAPI web UI](docs/figures/prototype_bench.jpg)

## Verified Performance Summary

| Subsystem | Metric | Verified Measurement | Spec / Reference |
| --- | --- | --- | --- |
| **Optics & Resolution** | Stitched 4×4 macro scan | **4104 × 3447** (4K-class, `< 5 px` seam error) | `≥ 3840×2160`, `≤ 5 ± 1 px` |
| **Optics & Thermal** | 2-hour continuous 12 MP RAW soak | **68.4 °C** peak Pi 4 SoC, **0** dropped frames | `< 80 °C`, `≤ 2 drops/min` |
| **Focal Geometry** | 25 mm f/1.4 + 10 mm extension tube | **8.73 cm** bench / **8.5 cm** enclosure (`M = 0.4×`) | `8.5 cm ± 1 mm` |
| **Motion Control** | 1/16 microstepping (`3,200 steps/rev`) | **`< 0.1 mm`** return-to-origin repeatability | `≤ 0.25 mm` |
| **Power Distribution** | Star-topology regulated rails | **12.462 V** batt, **5.150 V** logic (`≤ 50 mV` p-p) | `12 ± 1 V`, `5 ± 0.25 V` |
| **RAW Processing** | 10+ stage Bayer-RAW negative pipeline | **`< 30 s / tile`** (`1–3 s` fast RAW preview) | `< 30 s / image` |
| **Hardware Cost** | Purchased prototype BOM | **$158.11** (excl. lab-supplied Pi 4 & STM32 dev) | Optical stack 57.9% of BOM |

---

## 1. End-to-End Hardware & Streaming Architecture

Single-shot full-frame capture of 35 mm and 120 film inside a compact vertical enclosure suffers from edge field curvature and chromatic aberration. Instead, the digitizer uses **orthogonal macro-stitching**: an upper gantry translates the IMX477 camera along X while a lower carrier translates the backlit film along Y, capturing center-sharp overlapping `4056 × 3040` 12-bit RAW tiles at `8.5–8.75 cm` working distance (`15.7 × 11.7 mm` projected FoV).

To avoid Linux timing jitter on stepper pulses, the Raspberry Pi 4 (`FastAPI :5000`) delegates deterministic `STEP/DIR` generation and LED PWM to an `STM32F401RE` over synchronous 115,200-baud UART (`< 10 ms` command latency, `500 ms` settle delay before shutter ACK). Each captured `row_X_col_Y.dng` + `.jpg` pair streams immediately over LAN to the PC FastAPI orchestrator (`:8000`), overlapping capture with 2-worker RAW post-processing.

![End-to-End Hardware & Streaming Software Architecture](docs/figures/fig1_system_architecture.png)

---

## 2. Physical Bayer-RAW Negative Pipeline & VLM Routing

Color negative film cannot be digitized by naive RGB inversion (`255 - x`) because of its deep orange coupler mask, logarithmic emulsion density, cross-channel dye crosstalk, and uneven LED backlight illumination.

The production pipeline (`Post_Processing_Negative/`) operates directly on 12-bit linear Bayer DNGs (`BlackLevel = 256`, `WhiteLevel = 4095`):

1. **Per-tile Bayer flat-field calibration (`flat_field.py`):** Divides out low-frequency illumination falloff using the matching spatial backlight tile (`row_X_col_Y.dng`) before demosaicing.
2. **Base estimation & optical density (`negative_inversion.py`):** Samples the film base from a p10–p90 luma-trimmed median ROI, computes transmission `T = clip(I_lin / I_base, eps, 1)` and optical density `D = -ln(T)`.
3. **3×3 density-domain dye unmixing & `expm1` inversion:** Applies `M = [[1.55, -0.38, -0.17], [-0.22, 1.44, -0.22], [-0.08, -0.45, 1.53]]` and channel gains `g = [1.35, 1.20, 1.10]` to invert into positive linear space.
4. **Perceptual finishing (`camera_color.py`, `perceptual_tone.py`, `color_refinement.py`):** Performs soft camera color mapping with neutral protection, Lab zoned tone mapping, and pseudo-LUT color refinement.
5. **Agentic VLM routing (`Agentic_Post_Processing/`):** During live scans, the first three uploaded tile previews run a Gemini / GPT-5 majority vote (`first_three_vote`, with automatic heuristic fallback) to route `negative_film`, `positive_film`, or `instax_instant_film` and extract a shared global base-ROI reference.

![Real Multi-Stage Negative Pipeline Progression & RGB Histograms](docs/figures/fig2_negative_pipeline_progression.png)

---

## 3. Mechanical Calibration & the Streaming Per-Tile DNG Pivot

Two hardware-in-the-loop audits shaped the final software architecture:

- **24-pair physical tile calibration:** Across a 4×4 serpentine scan (`steps_per_segment: x = 43,333, y = 38,000`), 24 manual neighbor offsets were recorded (`dx = -2576.2 ± 107.0 px, dy = +9.1 ± 30.4 px` horizontally; `dx = -20.2 ± 17.8 px, dy = +2304.1 ± 42.7 px` vertically), reducing final stitched seam error to `< 5 px`.
- **April 25 synthetic-RAW failure audit:** Early builds stitched all 16 Bayer tiles on the Pi into one synthetic `13496 × 11784` `stitched_raw.dng`. Auditing that file against real single-tile IMX477 DNGs revealed **`26.7%` below-black zero padding** (`< BlackLevel 256`), **`12.2%` backlight white saturation**, and defaulted camera WB/EXIF metadata—corrupting flat-field division and percentile base statistics. Pivoting to **per-tile DNG streaming** with matching per-tile backlight maps and **first-three-tile global bootstrapping** restored valid Bayer statistics and cut peak memory usage.

![Mechanical Tile-Alignment Calibration & Synthetic-RAW Compatibility Audit](docs/figures/fig3_tile_calibration_and_dng_audit.png)

---

## 4. Benchmarks, Cloud-vs-Edge Tradeoff & $158.11 BOM

We benchmarked AWS Lambda serverless execution (`512 MB` allocation, `98 MB` peak RAM) via CloudWatch against local LAN execution. While warm serverless compute is fast (`850.93 ms` execution; `1,080 ms` 5-run mean; `3,570 ms` cold start), uploading 16 full 12-bit RAW frames (`18.5 MB` each → `320.9 MB` total) over a `10 Mbps` WAN link requires **`256.72 seconds` (> 4.2 min)** in network transfer alone. Bandwidth—not compute—drove the decision to keep full-resolution RAW processing on a local LAN PC FastAPI server.

![System Benchmarks, Verified Hardware Telemetry & $158.11 Hardware BOM](docs/figures/fig4_benchmarks_and_bom.png)

---

## 5. Real Hardware Diagnostics & Honest Limitations

End-to-end 4×4 scanning of **CineStill 400D** (`4104 × 3447`) confirmed `< 5 px` geometric alignment, crisp rebate recovery (`CINESTILL 400D`, `12`, `12A`), and accurate scene polarity. Honest diagnostics from the physical build also pinpoint the next engineering priorities:

1. **Backlight LED die hotspots:** Individual LED dies visible through the thin backlight pad saturate raw sensor pixels and invert into localized magenta circles; adding a thicker optical diffuser and locking global `fixed_stats` across all 16 tiles eliminates both hotspot clipping and residual per-tile brightness seams.
2. **Custom PCB soldering fallback:** Underside-pad bridges on the `STM32WB5MMG` module (confirmed via TruView 12 X-ray inspection) forced a breadboard + `STM32F401RE` dev-board fallback on demo day; future revisions will separate logic from motor power and select hand-solderable QFP/QFN packages with solder stencils.
3. **Closed-loop homing & positive-branch tuning:** Adding mechanical limit switches removes multi-scan open-loop drift, and `run_positive_correction.py` needs dedicated exposure/color equalization matching the negative branch.

![Real Hardware End-to-End Diagnostics — Sony IMX477 Capture & Failure Analysis](docs/figures/fig5_real_hardware_diagnostics.png)

---

## Repository Layout & Branches

| Path | Description |
| --- | --- |
| `Post_Processing_Negative/` | 10+ stage Bayer-RAW physical negative pipeline (`run_physical_correction.py`, `negative_physical/`) |
| `Agentic_Post_Processing/` | Gemini / GPT-5 VLM classifier, decision router, and 9-metric quality evaluator (`29` pytest unit tests) |
| `software/` | PC FastAPI orchestrator & browser UI (`:8000`) + Pi scanner server (`:5000`); latest streaming per-tile stack lives on `integration` |
| `firmware/film_digitizer/` | STM32CubeIDE HAL C firmware (`STM32F401RE`) for interrupt-driven UART stepper & PWM control |
| `hardware/pcb/portable_film_pcb_v1/` | KiCad 9 schematic, PCB layout, and Gerber fabrication files |
| `cloud/` | Terraform (`main.tf`) and AWS Lambda handler (`main.py`) used for serverless latency benchmarking |
| `docs/figures/` | Verified architecture, pipeline, calibration, benchmark, and diagnostic figures |

> **Branch note:** `main` holds the merged STM32 firmware, KiCad PCB, negative/agentic pipelines, and final reports. The latest integrated PC/Pi per-tile DNG streaming server (`job_orchestrator.py`, `processing_adapter.py`, `flat_field_maps.py`, `run_positive_correction.py`) is on the `integration` branch, and raw 24-pair hardware calibration logs are on `rpi-serial`.

---

## Quick Start

### 1. PC Control & Web UI (`localhost:8000/web/`)
```bash
cd software
python server.py
# FastAPI server at http://localhost:8000 | One-click UI at http://localhost:8000/web/
```

### 2. Run the 40-Tile Negative Benchmark Pipeline
```bash
python software/processing/negative_pipeline.py \
  --tiles-dir "Image_integration&Post_Processing/Negative_example/norway_split_40_overlap" \
  --output-dir "Image_integration&Post_Processing/output_demo" \
  --wb-clip-percent 0.5
```

### 3. Run the Agentic VLM Post-Processing Loop & Unit Tests
```bash
cd Agentic_Post_Processing
pytest
python orchestrator.py --input-dir data --output-dir output --max-iter 2
```
*(Configure `.env` from `.env.example` for Gemini / OpenAI-compatible VLM routing; falls back to heuristics automatically if no API key is set.)*
