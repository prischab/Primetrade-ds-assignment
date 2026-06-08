# Trader Performance vs Market Sentiment

Analysis of whether Bitcoin market sentiment (the Fear & Greed Index) relates to
trader performance on Hyperliquid. Submitted as the Primetrade.ai data science assignment.

## Datasets

- **Fear & Greed Index** — daily sentiment classification (Extreme Fear → Extreme Greed),
  2018–present. ~2,600 daily records.
- **Hyperliquid historical trades** — ~211k trade-level records from late 2024, including
  account, coin, execution price, size (tokens and USD), side, timestamp, closed PnL, and fees.

The two are joined on calendar date, so each trade is tagged with the market sentiment
classification for the day it occurred.

## Approach

1. **Clean sentiment data.** Use the pre-formatted `date` column directly. Keep the full
   5-level classification for a gradient view, and collapse to Fear / Neutral / Greed for
   the headline comparison.
2. **Clean trade data.** Parse `Timestamp IST` (a clean readable string) rather than the raw
   epoch column, reduce to a calendar date for joining, and coerce numeric columns.
3. **Merge** on date (inner join), keeping only trades on days with a sentiment reading.
4. **Compute metrics** by sentiment: trade count, total/average/median PnL, average position
   size, total fees, and win rate. Win rate is measured only on *closing* trades (PnL ≠ 0),
   since most rows are entry legs with zero realised PnL that would otherwise distort the rate.
5. **Visualise** average PnL by bucket and across the gradient, the PnL distribution
   (Fear vs Greed), and the continuous index vs daily PnL.
6. **Test significance** with Welch's t-test and Mann-Whitney U (Fear vs Greed), plus a
   Kruskal-Wallis test across the five detailed levels.

## Key findings

1. **Per-trade profitability does not differ significantly between Fear and Greed.**
   Mean PnL on closing trades was 101.86 (Fear) vs 105.70 (Greed). Welch (p = 0.69) and
   Mann-Whitney (p = 0.53) both fail to reject the null; the PnL distributions overlap almost
   entirely. The continuous index is also a weak predictor of daily PnL.

2. **The clearest behavioural difference is position sizing, not profit.** Average position
   size during Fear (~7,180 USD) is roughly 57% larger than during Greed (~4,570 USD).
   Fees follow the same pattern. Sentiment shifts how much traders risk more than how much
   they earn per trade.

3. **Average PnL is highest at sentiment extremes.** Across the five levels, avg PnL is
   U-shaped (Extreme Fear 34.5, Fear 54.3, Neutral 34.3, Greed 42.7, Extreme Greed 67.9),
   with Neutral as the trough. A Kruskal-Wallis test confirms the differences are highly
   significant (H = 1227, p ≈ 2e-264) — though at ~210k rows even small effects register,
   so this is a notable pattern rather than a guaranteed edge.

4. **Win rate is stable (~82–84%) across all sentiment states.** PnL differences come from
   the size of wins and losses, not how often trades win.

## Limitations

The trade data covers a short window (late 2024), so results describe one market regime,
not a universal rule. Validation across multiple market cycles would be needed to generalise.

## Strategy implication

The actionable signal is risk management, not directional edge. Position sizes balloon
during Fear without a matching rise in per-trade profit, which is where overexposure risk
concentrates. A sizing discipline that caps exposure during Extreme Fear would target the
clearest behavioural pattern in the data.

## How to run

1. Open `Primetrade.ipynb` in Google Colab or Jupyter.
2. Place the two CSVs (`historical_data.csv`, `fear_greed_index.csv`) in the working
   directory and adjust the filenames in the first code cell if needed.
3. Run all cells top to bottom.

## Stack

Python · pandas · numpy · matplotlib · seaborn · scipy
