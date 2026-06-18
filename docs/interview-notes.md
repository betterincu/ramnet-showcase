# Interview Notes

## One-Minute Summary

I built a rolling neural ranking framework for cross-sectional equity prediction. The project focused on improving out-of-sample IC stability and portfolio backtest behavior under changing market regimes. My work covered the training pipeline, ranking losses, meta-learning sample weighting, risk-aware components, rolling evaluation, and performance diagnostics.

## What I Built

- A walk-forward/static-iterative training framework for date-by-stock panel data.
- Forecast models based on residual MLP/RNN backbones with attention variants.
- Cross-sectional ranking losses such as Pearson IC, ListNet, and top-K-oriented ApproxNDCG-style objectives.
- A meta-weighting module that adjusts sample weights using validation feedback.
- Risk-aware training options, including factor exposure penalties and prediction neutralization.
- Prediction stabilization through EMA, warm-start scheduling, output bounding, and post-processing.
- Backtest exports and diagnostic plots for IC, hedged/unhedged PnL, drawdown, turnover, and holdings.

## Why Ranking Instead of Regression

In this setting, the final portfolio depends more on relative ordering than exact return magnitude. A ranking-oriented loss better aligns training with portfolio construction, especially when labels are noisy and extreme returns can distort standard regression objectives.

## Why Meta Weighting

Financial data is non-stationary. Some samples are more useful under certain regimes, while others can introduce noise. The meta-weighting module uses validation feedback to learn which samples should receive more or less emphasis during training.

## Why Risk Neutralization

Raw predictions can accidentally capture broad style exposure instead of stock-specific alpha. Risk-aware penalties and prediction neutralization help reduce unwanted factor exposure and make the signal cleaner for hedged evaluation.

## Challenges

- Preventing look-ahead bias in rolling evaluation.
- Stabilizing IC loss under noisy cross-sectional labels.
- Balancing model capacity with training speed on large date-by-stock panels.
- Avoiding overfitting in meta-learning and prediction post-processing.
- Making backtest diagnostics comparable across rolling rounds.

## Result Framing

I would describe the result as a research framework that improved signal stability and allowed systematic comparison of model variants, losses, and risk-control choices. The public figures show positive average IC and stronger risk-adjusted behavior after hedging, but they should be presented as backtest research rather than live performance.

## Confidentiality Answer

If asked why the repository has no code:

> The original project used private data, internal file structures, and proprietary research code, so I cannot publish the implementation. I created this sanitized showcase to explain the architecture, my contribution, and the experimental methodology while respecting the confidentiality agreement.
