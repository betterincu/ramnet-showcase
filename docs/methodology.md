# Methodology

## Problem

The project studies cross-sectional equity forecasting: for each trading date, the model scores stocks so that higher-ranked names are expected to have stronger future returns. The primary research objective is not only to improve average prediction quality, but also to make the signal more stable across changing market regimes.

## Data Flow

The confidential implementation uses pre-split tabular market features and labels. In the public description, the pipeline can be summarized as:

1. Load date-by-stock feature panels.
2. Remove identifier columns, label columns, and known leakage columns.
3. Prepare missing values and normalize model inputs.
4. Train on rolling historical windows.
5. Validate on a recent meta window.
6. Predict the next out-of-sample window.
7. Export daily predictions for backtesting.

## Model Family

The framework supports several neural forecasting backbones:

- Residual MLP for high-throughput cross-sectional modeling.
- GRU/RNN-style sequence models for temporal feature sequences.
- Hybrid recurrent + cross-sectional attention variants.
- Optional feature attention to increase model capacity and learn feature interactions.
- Optional cross-sectional attention to model same-date stock relationships.

The main prediction head targets short-horizon forward returns. Optional auxiliary heads can train on longer horizons, sharing the same backbone while keeping the main inference output focused on the primary horizon.

## Ranking Objectives

The model is trained around cross-sectional ranking quality. Several objectives are supported:

- Pearson IC loss: optimizes date-level correlation between prediction and future return.
- ListNet loss: treats each date as a listwise ranking problem and is less sensitive to extreme labels.
- ApproxNDCG-style loss: focuses gradient on top-ranked names, closer to portfolio construction needs.
- CCC loss: adds smoother scale/location alignment.
- Direction and auxiliary losses: provide extra training signal.
- Prediction L2: discourages unstable extreme scores.

## Meta Weighting

The meta-learning component learns sample weights from training loss patterns and market-regime context. A validation/meta step updates the weighting module so that noisy or less useful samples receive less emphasis, while informative samples receive more emphasis.

To improve stability, the implementation uses normalized and clamped sample weights instead of allowing unconstrained weights to dominate the training objective.

## Risk Awareness

The framework includes risk-aware training options:

- Penalize prediction exposure to selected risk factors.
- Apply differentiable prediction neutralization within the forward path.
- Inject factor-aware attention into supported model backbones.

These components help separate stock-selection signal from broad style or risk-factor exposure.

## Rolling Evaluation

Two evaluation modes are used:

- Walk-forward: train on a historical window, validate on a recent meta window, and predict the next forward window.
- Static-iterative: gradually shift train/validation/test boundaries and ensemble predictions across rounds or seeds.

The rolling setup is designed to reduce look-ahead bias and better approximate how a model would be refreshed in production research.

## Stabilization Techniques

Several techniques are used to reduce instability:

- EMA weights for prediction-time smoothing.
- Warm-start learning-rate separation across rolling rounds.
- Cosine learning-rate schedule.
- Output bounding to reduce extreme predictions.
- Prediction blending across adjacent rounds.
- Post-hoc shrinkage or adapter-based prediction correction.

## Evaluation

Evaluation combines prediction diagnostics and portfolio-level metrics:

- Mean IC and ICIR.
- Hedged and unhedged cumulative PnL.
- Annualized return and volatility.
- Sharpe ratio.
- Maximum drawdown.
- Average holding count.
- Turnover rate.

The backtest figures in this repository are included as sanitized research artifacts.
