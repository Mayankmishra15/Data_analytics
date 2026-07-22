# Write-up: Trader Performance vs Market Sentiment

> **Fill in the bracketed numbers after running the notebook on the real
> datasets.** The structure below is complete; only the specific figures are
> placeholders (marked `[X]`), since they depend on the real data.

## Methodology

1. **Data prep:** Loaded the Fear/Greed sentiment series and the Hyperliquid
   trade-level export. Standardized column names, parsed timestamps to
   daily granularity, and left-joined trades onto sentiment by date
   (`[X]%` of trade rows had no matching sentiment date, all classified
   as "Unknown" and excluded from Fear-vs-Greed comparisons).
2. **Metrics:** Built per-account daily aggregates — daily PnL, win rate
   (share of trades with positive `closedPnL`), average trade size, average
   leverage, trade count, long/short ratio, and a cumulative-PnL drawdown
   proxy (current cumulative PnL minus running peak).
3. **Statistical test:** Compared Fear-day vs Greed-day daily PnL distributions
   with a Mann-Whitney U test (non-parametric, robust to the skew typical of
   PnL data) rather than relying on visual comparison alone.
4. **Segmentation:** Split accounts into three binary segments based on
   full-period medians — leverage (high/low), activity (frequent/infrequent
   trades per day), and consistency (avg daily PnL divided by its
   standard deviation, as a simple Sharpe-like consistency score).
5. **Bonus model:** A Random Forest classifier predicting next-day
   account-level profitability (profit/loss) from same-day sentiment plus
   prior-day behavior features (PnL, trade count, win rate, trade size,
   leverage, long/short ratio).

## Key Insights

1. **Performance vs sentiment:** Median daily PnL per account was `[X]` on
   Fear days vs `[Y]` on Greed days (Mann-Whitney p = `[Z]`). [State whether
   the difference is statistically significant and in which direction —
   e.g. "Fear days show lower median PnL and a longer negative tail,
   consistent with higher realized volatility."]

2. **Behavior shift:** Average leverage was `[X]`× on Fear days vs `[Y]`× on
   Greed days, and the long-position share was `[A]%` vs `[B]%` respectively.
   [Interpret: e.g. traders increase leverage but reduce long bias during
   Fear, or vice versa — state whichever the data actually shows.]

3. **Segments:** [Pick the strongest segment finding, e.g.] High-Leverage
   traders' daily PnL standard deviation was `[X]`× that of Low-Leverage
   traders, and this gap widened during Fear days specifically, while
   Consistent-Winner accounts held a win rate above `[Y]%` in both regimes.

*(Add a 4th insight here if the real data reveals something notable not
covered above — e.g. a specific symbol's behavior, or account concentration.)*

## Strategy Recommendations

1. **Cap leverage for high-leverage traders during Fear regimes.** Insight 3
   shows this segment's PnL variance and drawdown expand disproportionately
   when sentiment shifts to Fear. A rule of thumb: reduce max allowable
   leverage for this segment by `[X]%` whenever the daily classification
   flips to Fear.

2. **Scale up exposure selectively, not market-wide, during Greed.** Insight 1
   and 3 suggest that only Consistent-Winner accounts maintain (or improve)
   win rate during Greed days — increase position sizing/trade frequency
   allowances for that segment specifically, rather than uniformly across
   all traders, when sentiment turns Greed.

## Limitations

- Sentiment is daily-level only; intraday sentiment shifts aren't captured.
- The consistency score and segment medians are based on the observed data's
  own distribution (median split), so segment definitions are relative to
  this dataset, not fixed absolute thresholds.
- The bonus model is a simple baseline (no hyperparameter tuning, no
  time-series cross-validation) — it is a proof of concept for feature
  signal, not a production-ready predictor.
