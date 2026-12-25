# DIY 3D-Printed Stereo Bluetooth Speaker (Dual 3" 10W + XY-P15W + 3S 18650)

![Exploded View Animation](media/bluetooth_speaker_exploded.gif)

A modular, parametric, 3D-printable **20 W (10 W + 10 W) bass-reflex Bluetooth 5.0 speaker** designed in Autodesk Fusion 360 around dual **3-inch 4 Ω 10 W** drivers, an **XY-P15W** stereo amplifier board, a **3S 18650** Li-ion battery pack, and a **15 W USB-C 2S/3S** charger.

## Renders

| Front 3/4 Exploded | Rear 3/4 Exploded |
| :---: | :---: |
| ![Front Exploded](media/exploded_front_34.png) | ![Rear Exploded](media/exploded_rear_34.png) |

---

## Repository Structure

```text
├── CAD/
│   ├── F3D/     # Native Fusion 360 archives (.f3d) for all enclosure, hardware, and assembly files
│   ├── STEP/    # Neutral B-Rep STEP files (.step) for all printable parts & full assembly
│   ├── STL/     # High-resolution binary meshes (.stl) ready for slicing
│   └── 3MF/     # 3MF meshes (.3mf) for modern slicers (PrusaSlicer / Bambu Studio / OrcaSlicer)
└── media/       # Exploded view renders, animated GIF, and MP4 video
```

---

## Electronics & Hardware BOM

| Qty | Component | Notes |
| :-: | :--- | :--- |
| 2 | **Senior Sound 3" 4 Ω 10 W Subwoofer/Full-Range Driver** | `70 mm` cutout, `65 × 65 mm` (`±32.5 mm`) M3 mounting pattern |
| 1 | **XY-P15W Bluetooth 5.0 Stereo Power Amp Board (8–24 V)** | `50 × 35 × 14 mm`, edge thumbwheel (Vol− / Play-Pause / Vol+) |
| 1 | **2S/3S 15 W USB-C Boost Charger Module (IP2326)** | Configured for **3S** (`12.6 V`) when using 3× 18650 cells |
| 1 | **3S 10 A / 20 A Li-Ion BMS** | Required for over-charge, over-discharge, and cell balancing |
| 3 | **18650 Li-Ion Cells** | Wired in **3S** (`11.1 V` nominal / `12.6 V` max) |
| 1 | **Lanboo LB12B-P10Z 12 mm Latching Push Button Switch** | Green LED (`5–24 V`), `1NO`, M12 barrel (`12.4 mm` panel hole) |
| 20 | **M3 Screws & Nuts** | `6×` M3×6 (grille), `6×` M3×10 (backplate), `8×` M3×10 + nuts (speakers), `4×` M3×8 (amp), `2×` M3×8 (battery holder), `2×` M3×16 + nuts (handle) |
| 4 | **M2×6 mm Screws** | Mounts the USB-C charger module to the right H-frame rail |

---

## 3D Printing Guide

| Part File | Recommended Filament | Layer Height | Perimeters | Infill | Orientation & Supports |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `Enclosure_Body` | **White PLA** (or PETG) | `0.2 mm` | `4` | `20–25%` Gyroid | **Front-down** (`Y = -7.5 mm` on bed); build-plate-only supports under front baffle (`7.5 mm`), zero internal supports needed (45° DfAM ramps built in) |
| `Front_Grille` | **Orange ABS** (or PLA/PETG) | `0.2 mm` | `3` | `25%` | Flat **face-down** (counterbores up), **no supports** |
| `Backplate` | **Orange ABS** (or PETG) | `0.2 mm` | `3` | `25%` | Flat **face-down** (counterbores up), **no supports** |
| `Carrying_Handle` | **Orange ABS** (or PETG) | `0.2 mm` | `4–5` | `30–40%` | Flat **on its side** (layer lines run along arch span), **no supports** |
| `3S_18650_Battery_Holder` | **Red PETG** (or ABS) | `0.2 mm` | `3` | `25%` | Flat **bottom-down**, **no supports** |
| `Black_TPU_Rubber_Foot` (×4) | **Black TPU 95A** | `0.2 mm` | `3` | `30%` | Flat **top-down**, **no supports** |

---

## Wiring Summary

1. Wire the **3× 18650 cells** in series (**3S**) to your **3S BMS** (`0V`, `4.2V`, `8.4V`, `12.6V`).
2. Connect the **USB-C Charger** (`B+` / `B-`, set to **3S** mode) to the **3S BMS** `P+` / `P-`.
3. Route **BMS `P+`** → **`LB12B-P10Z` Switch (`NO` / `C`)** → **XY-P15W `DC+`** (and tie the switch LED `+` to the switched output, LED `−` to `P−` / GND).
4. Connect **BMS `P−`** to **XY-P15W `DC−`**, and wire the left and right 3" speakers (`4 Ω 10 W`) to `Horn 1` and `Horn 2`.
