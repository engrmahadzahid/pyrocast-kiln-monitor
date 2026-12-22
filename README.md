# PyroCast — Predictive Kiln Topology (Prototype)

[[https://zenodo.org/badge/DOI/10.5281/zenodo.25484311.svg]](https://doi.org/10.5281/zenodo.25484311)
[[https://img.shields.io/badge/License-MIT-blue.svg]](LICENSE)

A lightweight, browser-based prototype for early **clinker snowman buildup** detection, burning zone temperature (BZT) soft-sensing, and fault-tolerant monitoring on dry-process precalciner cement rotary kilns.

### Quick Links
- **Live Interactive Dashboard:** [https://engrmahadzahid.github.io/pyrocast-kiln-monitor/](https://engrmahadzahid.github.io/pyrocast-kiln-monitor/)
- **Research Paper (Zenodo V1.1, Open Access):** [https://doi.org/10.5281/zenodo.25484311](https://doi.org/10.5281/zenodo.25484311)
- **Research Paper (All Versions DOI):** [https://doi.org/10.5281/zenodo.25484309](https://doi.org/10.5281/zenodo.25484309)
- **PDF Paper (Local Copy):** `PyroCast Kiln Snowman Detection For Cement Manufacturing Plants.pdf`
- **Operator & User Manual:** `pyrocastoperatormanual.pdf`

---

## What It Does
PyroCast focuses on interpretable kiln physics rather than black-box machine learning:

1. **Fault-Tolerant BZT Soft-Sensor:** Weighted combination of **NOx (40%)**, **Kiln Drive Torque (40%)**, **Secondary Air Temperature (SAT, 15%)**, and **Tertiary Air Temperature (TAT, 5%)**. Operators can manually bypass 1–3 faulty tags while the remaining healthy weights automatically re-normalize to 100%.
2. **Per-Tag 90-Second Stuck-Sensor Detection:** Physically scaled deadbands (`NOx ≤ 5 ppm`, `Torque ≤ 0.4%`, `SAT/TAT ≤ 5°C`) so normal steady-kiln torque does not trigger false fault alerts.
3. **Physics-Gated Snowman Risk Score (V2):** Pairs grate cooler **bed height** with a cold-transient dampening rule (`BZT < 1435°C` while running) plus a hot overburn precursor synergy term.
4. **Operations & Analysis Views:** 3D Mesh Net, 24h Energy & Digital Twin (SHC/SPC), Shift Handover summary, and CSV/JSON replay support.

---

## Benchmark Summary
Evaluated on an anonymized ~7,200 TPD dry-process precalciner rotary kiln benchmark (**Dataset A**: 120 real running hours + 96 calibrated scenario hours, `n = 216 h`, 17 upset / 199 non-upset, 2 trip stops):

| Model Version | Precision | Recall | False Positive Rate (FPR) | Trips Caught | Lead Time |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **V0** (baseline, no bed height) | 100.0% | 17.6% | 0.00% | 2 / 2 | — |
| **V1** (bed height added, ungated) | 84.6% | 64.7% | 1.01% | 2 / 2 | — |
| **V2 (physics-gated)** | **100.0%** | **70.6%** | **0.00%** | **2 / 2** | **4 hours (both)** |

On a separate **72-hour synthetic 1-minute dataset** (`n = 4,320` rows), V2 catches **2/2 trips** with **90.1% recall** and **0.10% FPR**.

---

## Prototype Limitations (Read Honestly)
This is a research and training prototype—**not** a production DCS/APC control system:
- Small validation trip count (2 staged trip stops in Dataset A).
- CO₂ values (`STACK.AI_CO2_EST.PV`) are calculated estimates, not analyzer-measured CEMS readings.
- Missing under-grate chamber differential pressure (`ΔP`) tags.
- No live OPC-UA connector, IEC 62443 cybersecurity layer, or industrial SLA.

All plant data referenced in the paper and manual are strictly anonymized. No raw plant historian files are included in this repository.

---

## How to Cite
```text
Zahid, M. (2026). PyroCast: A Physics-Gated Soft-Sensor and Fault-Tolerant Monitoring Approach
for Early Snowman Detection in Precalciner Rotary Kilns (Version V1.1). Zenodo.
[https://doi.org/10.5281/zenodo.25484311](https://doi.org/10.5281/zenodo.25484311)
