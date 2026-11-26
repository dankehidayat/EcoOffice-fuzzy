# EcoOffice-fuzzy

Analysis notebook for a real-time IoT system that monitors electrical energy and room thermal comfort in an office setting. The notebook imports published Google Sheets data, applies the final DHT11 calibration, runs Mamdani fuzzy inference for energy status and thermal comfort, validates the rule base against 15 test vectors, and exports figures and tables for the final report.

**Author:** Danke Hidayat (J0304211049)  
**Supervisor:** Ridwan Siskandar  
**Repository:** https://github.com/dankehidayat/EcoOffice-fuzzy  
**Firmware:** https://github.com/dankehidayat/Eco-Office

## Features

- Reproducible data import from the public Google Sheets export, no credentials required.
- DHT11 linear calibration using the final 33-point pre-calibration and 35-point post-calibration datasets.
- Mamdani fuzzy inference:
  - Thermal comfort: five temperature sets, three humidity sets, eight rules, MIN implication, MAX aggregation, discrete centroid defuzzification over a 0–10 score grid.
  - Energy status: four categories — Standby (< 0.5 W), Ekonomis (0.5–25 W), Normal (25–65 W), and Boros (>= 65 W, full membership at >= 99 W) — with a power factor bad (< 0.85) gate and an R11 minimum-load gate of >= 25 W and voltage > 0 V.
- Validation artifacts: 15-vector rule checks, firmware/software equivalence (centroid difference < 1e-6), calibration metrics (MAE 0.63 °C / 1.56%, bias +3.84 °C / -14.18%, R squared 0.828 / 0.964 reported as correlation), and energy summary tables.
- Exports figures and CSV tables used by the LaTeX, Word, and PowerPoint deliverables.

## Repository layout

| Path | Purpose |
| --- | --- |
| `ecooffice_fuzzy_analysis.ipynb` | Final, executed analysis notebook. |
| `requirements.txt` | Python dependencies for local reproduction. |
| `LICENSE` | Repository license. |
| `README.md` | This document. |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The notebook was executed end to end with Python 3 and produced no errors. It fetches data over HTTPS, so an internet connection is required on first run.

## Usage

Open `ecooffice_fuzzy_analysis.ipynb` in JupyterLab or VS Code and run all cells. Outputs are written next to the notebook. The analysis window is fixed at 2025-10-03 through 2026-03-09 to match the final report.

## Compatibility notes

- Matplotlib 3.11 renamed the `labels` argument of `Axes.boxplot` to `tick_labels`. The notebook detects the supported keyword at runtime and remains compatible with older Matplotlib releases.
- Pandas `.style` rendering requires `jinja2`; it is included in `requirements.txt`.

## License

See [LICENSE](LICENSE).
