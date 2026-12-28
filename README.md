# UHPFRC Direct Tensile Strength Predictor

A browser-based tool that predicts the **direct (uniaxial) tensile strength (DTS)** of mono steel-fibre ultra-high-performance fibre-reinforced concrete (UHPFRC) from its mix design.

**Live tool:** https://akhilnema.github.io/uhpfrc-dts-predictor/

## About

The tool accompanies the paper:

> *Interpretable prediction of the direct tensile strength of ultra-high-performance fibre-reinforced concrete using CatBoost tuned with recent metaheuristic optimizers and validated against in-house experiments* (under preparation).

It contains four CatBoost models whose hyperparameters were tuned with four recent metaheuristic optimizers:

| Model | Role | 10-split mean test R² |
|---|---|---|
| GSO-CatBoost (Glider Snake Optimizer) | Final model | 0.835 ± 0.056 |
| SOO-CatBoost (Stellar Oscillation Optimizer) | Comparison | 0.830 ± 0.050 |
| SFOA-CatBoost (Starfish Optimization Algorithm) | Comparison | 0.830 ± 0.049 |
| FPDO-CatBoost (Fuzzy Prairie Dog Optimization) | Comparison | 0.828 ± 0.049 |

The models were trained on 293 UHPFRC mixes from 63 peer-reviewed studies, using only unnotched direct tension tests. On twelve independent laboratory mixes, GSO-CatBoost reached R² = 0.76, with 11 of 12 predictions within ±20%.

## How to use

1. Open the live link above, or download `index.html` and open it in any web browser (Chrome, Edge, Firefox). No installation or internet connection is needed.
2. Enter the mix proportions (kg/m³), the steel fibre details, the curing condition and the gauge width and thickness of the tension specimen.
3. The predicted DTS of all four models is shown at once. The GSO-CatBoost value is the recommended prediction.

The tool calculates the derived inputs itself (W/B, SP/B, aspect ratio, fibre reinforcing index, sand-to-binder ratio, heat index, gauge area and thickness-to-fibre-length ratio).

## Range of validity

The models are valid only for **mono steel-fibre UHPFRC** within the ranges of the training data. Some of the main ranges are listed below.

| Input | Range in training data |
|---|---|
| Cement | 393 – 1184 kg/m³ |
| Silica fume | 0 – 303 kg/m³ |
| Water-to-binder ratio | 0.116 – 0.240 |
| Fibre volume fraction | 0.5 – 6.0 % |
| Fibre aspect ratio | 15 – 138 |
| Gauge cross-section area | 390 – 7800 mm² |
| Measured DTS | 3.3 – 21.5 MPa |

Inputs outside these ranges are highlighted in the tool, and a warning is shown. Do not use the tool for fibre-free, hybrid-fibre or polymer-fibre mixes.

## Note

This repository contains the trained models and the user interface only. The training database is not included.

## Citation

The citation will be added after the paper is published.
