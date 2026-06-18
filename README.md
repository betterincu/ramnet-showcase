# RAM-Net: Cross-Sectional Equity Forecasting Showcase

> This repository is a sanitized project showcase. Source code, proprietary datasets, internal paths, and production configuration are not published due to confidentiality constraints.

## Overview

RAM-Net is a research-oriented training and backtesting framework for cross-sectional equity return prediction. The project focuses on ranking stocks within each trading date, improving out-of-sample information coefficient stability, and evaluating model outputs through rolling portfolio simulations.

The public version documents the project scope, architecture, methodology, and sanitized experimental results. It is intended to demonstrate the technical design and research contribution without exposing confidential implementation details.

## My Contribution

- Built a rolling training pipeline for walk-forward and static-iterative evaluation.
- Implemented neural forecasting models with residual MLP/RNN variants, feature attention, and cross-sectional attention.
- Added listwise ranking objectives, including Pearson IC, ListNet, and ApproxNDCG-style top-K optimization.
- Designed a meta-learning weighting module to adapt sample weights under changing market regimes.
- Integrated risk-aware components such as exposure neutralization and optional factor-aware attention.
- Added training stabilization techniques, including EMA prediction weights, cosine learning-rate scheduling, warm-start training, weight clamping, and prediction post-processing.
- Produced rolling backtest outputs with benchmark comparison, hedged/unhedged performance, turnover, holding count, and IC diagnostics.

## Architecture

The framework contains four main stages:

1. Forecast forward pass: load cross-sectional features, generate return/rank predictions, and optionally apply attention or risk-aware transformations.
2. Training objective: optimize cross-sectional ranking quality with IC/ListNet/ApproxNDCG losses plus auxiliary stabilization losses.
3. Meta/bilevel step: update sample weights using validation feedback so the model can adapt to noisy or regime-dependent observations.
4. Prediction and post-processing: export daily forecasts, optionally blend or neutralize predictions, and evaluate them in portfolio backtests.

![RAM-Net architecture](assets/ramnet-architecture-v9.png)

![Training and meta-loss flow](assets/train-loss-meta-loss.png)

## Technical Highlights

| Area | Design |
| --- | --- |
| Forecast model | Residual MLP / recurrent variants with optional feature and cross-sectional attention |
| Learning target | Cross-sectional stock ranking instead of direct point-return regression |
| Loss functions | Pearson IC, ListNet, ApproxNDCG-style top-K loss, CCC, direction loss, prediction L2 |
| Meta learning | Meta-Weight-Net style sample weighting with validation-driven bilevel updates |
| Market regimes | Rule-based or PCA/KMeans-style regime context for adaptive weighting |
| Risk control | Risk-factor exposure penalty, prediction neutralization, optional factor-aware attention |
| Rolling evaluation | Walk-forward and static-iterative training modes with multi-seed / multi-round ensembling |
| Stability | EMA model weights, warm-start LR separation, cosine scheduling, output bounding, weight clamping |

## Backtest Snapshot

The following figures are sanitized research outputs comparing the model before and after optimization. They show rolling cumulative performance, benchmark comparison, hedged/unhedged PnL, and daily IC diagnostics. Exact data sources, universe construction, and execution assumptions are intentionally omitted.

### Optimized Version

The optimized version improves the stability of the signal, with stronger ICIR, lower hedged drawdown, and smoother risk-adjusted performance in the displayed rolling backtest.

![Optimized backtest result](assets/backtest-optimized.png)

### Before Optimization

This baseline run is included for comparison. It shows the earlier model behavior before the training-stability and risk-control improvements were added.

![Backtest result before optimization](assets/backtest-before-optimization.png)

## Results Summary

Across the displayed rolling experiments:

- The model produced positive out-of-sample IC on average.
- Compared with the pre-optimization baseline, the optimized run shows improved ICIR and lower hedged maximum drawdown in the displayed experiment.
- Hedged performance showed lower drawdown and volatility than raw unhedged performance.
- The framework supported controlled portfolio turnover and a stable average holding count around 500 names.
- Risk-aware and meta-weighting components were used to reduce sensitivity to market regime changes.

These results should be interpreted as research/backtest evidence rather than live trading performance.

## Repository Contents

```text
.
├── README.md
├── assets/
│   ├── ramnet-architecture-v9.png
│   ├── train-loss-meta-loss.png
│   ├── backtest-optimized.png
│   └── backtest-before-optimization.png
└── docs/
    ├── methodology.md
    ├── confidentiality.md
    ├── interview-notes.md
    └── publish-checklist.md
```

## Confidentiality Notice

Due to NDA and data-security requirements, this repository does not include:

- Private source code
- Proprietary datasets or feature definitions
- Internal file paths, servers, or database schemas
- Production configuration or credentials
- Full trading rules, execution logic, or unreleased business assumptions

For a high-level discussion of the design and my contribution, see [docs/interview-notes.md](docs/interview-notes.md).

中文版本见 [README_CN.md](README_CN.md).
