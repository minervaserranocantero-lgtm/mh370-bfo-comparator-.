# mh370-bfo-comparator
# Index.html
A self-contained, offline-compatible HTML/JS application datsef-containedtained, offline-compatible HTML/JS application designed to evaluate and compare flight-path equifinality and parameter sensitivity across southern and northern corridor hypotheses for MH370, built on a unified kinematic and 3D Doppler (BFO) frameworkEnglish# Live Demo &lnglis
* **English version (main):** `./index.html` (source: `mh370_kinematic_bfo_comparator_en.html`)
* **Spanish version:** `./es.html` (source: `mh370_comparador_cinematico.htmlexernal external CDN or build step required — all styling, SVG mapping, and HTML5 Canvas charts are embedded locally for reliable offline and GitHub Pages rendering.)*

## Key Features

* **Dual Analysis Modes:**
  * **Corridor Comparator:** Side-by-side comparison of the Chagos Archipelago baseline against alternative corridors with real-time kinematic controls (holding time, ground speed/Mach, `descent_tod`, vertical rate, initial FL, oscillator bias, and deceleration).
  * **Kazakhstan — Stress Test:** Dedicated sensitivity sweep (`0`, `30`, `60`, `125 min` holding) evaluating the trade-offs between subsonic cruise speed, arrival window closure (`00:19 UTC`), and Inmarsat-3F1 slant-range divergence.
* **3D BFO Decomposition:** Separates frequency shift into horizontal radial velocity, vertical descent rate, and constant oscillator bias components.
* **Interactive Visualizations:**
  * Auto-fit SVG trajectory map with toggleable **Auto-Fit** / **Full Grid (15°S–50°N)** modes, zoom controls, and staggered pill labels for handshakes `#1–#8`.
  * HTML5 Canvas charts toggling between **Slant Range (NM)**, **Total BFO (Hz)**, and **Horizontal vs. Vertical BFO (Hz)**.
* **Reproducible Export:** Built-in **JSON** and **CSV** export for external verification and cross-checking.

## Reference Baseline (Chagos Corridor)

| Parameter | Baseline Value |
| :--- | :--- |
| **Model ID** | `baseline_idx_m2_continuous_125m_12nm` |
| **Holding Pattern** | `125.0 min` orbital holding (`12.0 NM` radius near Andaman) |
| **Arrival Time (ETA)** | `00:19:00 UTC` (`delta_s = -29.0 s` vs. `00:19:29 UTC`) |
| **Descent Profile** | `descent_tod` `00:10:58 UTC` (`FL103.1` → `FL43.8`) |
| **Terminal BFO** | `+25.86 Hz` |
| **Est. Fuel Remaining** | `11,588.8 kg` |

## Methodological Scope & Disclaimer

This tool evaluates **numerical compatibility, kinematic constraints, and parameter sensitivity** within a shared mathematical framework. Consistency with BTO/BFO envelopes illustrates *geometric equifinality* under stated assumptions — it does **not** constitute historical proof of a specific flight path or final destination.

## Usage

1. Open `./index.html` directly in any modern browser, or visit the GitHub Pages URL.
2. Select a corridor or switch to the **Kazakhstan — Stress Test** tab.
3. Adjust holding time, speed, or descent parameters to inspect live BFO breakdowns and export the active run as JSON or CSV.
