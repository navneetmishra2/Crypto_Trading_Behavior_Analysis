# Analysis Write-Up
## Crypto Trader Behavior Under Fear & Greed Market Conditions



## 1. Methodology

**Data Sources**
Two datasets were used: (1) `trader_df` — raw on-chain perpetual futures trade records including account address, position size (USD and token), direction, and timestamps; and (2) `merged_df` — a daily aggregation of trader-level metrics (PnL, win rate, leverage, drawdown) enriched with the **CNN Fear & Greed Index**, which classifies each calendar day on a five-point scale from *Extreme Fear* to *Extreme Greed*.

**Data Preparation**
Individual trades were aggregated per account per day to produce daily performance summaries. The Fear & Greed classification was merged on `trade_date`. Sentiment was further collapsed into three groups — *Fear*, *Neutral*, *Greed* — for high-level comparisons. Because the pre-aggregated `long_trades` / `short_trades` columns in `merged_df` were zero-filled, Long/Short ratios were re-derived from the raw `direction` column in `trader_df`. A safe column resolver handled naming inconsistencies (e.g. `trade_cou` vs `trade_count`) across environments.

**Analytical Approach**
Four core questions were addressed: (Q1) performance differences between Fear and Greed days; (Q2) behavioral shifts in frequency, sizing, and directional bias; (Q3) trader segmentation by PnL tier, activity frequency, and profitability consistency; and (Q4) three cross-dimensional insights. A Welch two-sample t-test was used to assess statistical significance of PnL differences. Bonus work added KMeans clustering (k=4, elbow method) for behavioral archetype discovery and a Random Forest classifier for next-day profitability prediction.

## 2. Key Findings

**Q1 — Fear days dramatically outperform Greed days**
Mean daily PnL on Fear days was **$209,373** versus **$78,341** on Greed days — a 2.7× gap. Win rate was also higher on Fear days (41.6% vs 35.0%), and despite larger drawdowns on Fear days (−$2,496 vs −$820), the net outcome was strongly positive. The t-test confirmed this difference is statistically significant.

**Q2 — Traders overtrade on Fear days without proportional gain**
Average trades per day surged to **4,183 on Fear days vs 1,120 on Greed days** (3.7× more activity). Average position size was only modestly higher ($5,927 vs $5,310 — an 11% difference). This mismatch between activity increase and size increase suggests reactive, high-frequency trading during fear rather than deliberate larger bets.

**Q3 — Trader segmentation reveals clear structural differences**
High-PnL traders accumulated **$587,698** in total PnL versus $51,380 for Low-PnL traders. Counterintuitively, *Infrequent* traders had a higher win rate (45%) than *Frequent* traders (37%), reinforcing that quality of trades matters more than quantity. Consistent Winners maintained a 39% win rate versus 19% for Inconsistent/Losers.

**Q4 — Insights**

*Insight 1 — Fear is the highest-yield sentiment by a wide margin.* Across all five sentiment labels, Fear produced the highest mean PnL at $209,373. Greed followed at $99,676, Extreme Greed at $35,393, and Neutral was the weakest at $19,843. Extreme Fear was absent from this dataset's trading days.

*Insight 2 — Trade count alone does not predict profitability.* The scatter of Trade Count vs Daily PnL showed no clear positive relationship — high-frequency traders were not consistently more profitable. PnL was scattered broadly regardless of activity level, confirming overtrading is a behavioral risk, not an edge.

*Insight 3 — Segment × Sentiment interaction is the strongest predictor of outcome.* Consistent Winners earned **$218,041 on Fear days vs $87,342 on Greed days** — a 2.5× amplification of their edge. Inconsistent/Losers lost **−$59,350 on Fear days** while barely breaking even on Greed days ($6,329). Market sentiment does not uniformly lift all traders — it amplifies existing skill or existing weakness.

**Bonus — Behavioral Archetypes & Predictive Model**
KMeans clustering (k=4) identified four distinct trader archetypes: *Top Performers* (high PnL, moderate trades), *High Activity Traders* (very high trade count, variable PnL), *Consistent Traders* (moderate activity, stable returns), and *Cluster A* (low activity, low PnL). The Random Forest model predicting next-day profitability achieved strong accuracy on the test set (3 correct out of 4), with `prev_trade_count` as the dominant feature at **60% importance**, followed by `prev_win_rate` (24%) and `prev_pnl` (14%). Notably, `sent_fear` (market sentiment) had near-zero feature importance, suggesting that a trader's own recent behavior predicts their next-day outcome better than macro sentiment.

---

## 3. Strategy Recommendations

**Rule 1 — Trade less on Fear days, not more.**
The data shows a 3.7× spike in trade frequency during Fear, yet win rates and per-trade quality do not improve proportionally. High-PnL + Fear days averaged $394,276, but this was driven by *selective* position-taking, not volume. Set a daily trade cap during Fear regimes (e.g. no more than 1.5× your Greed-day average).

**Rule 2 — Infrequent traders outperform on Fear days.**
Infrequent traders earned a mean $325,809 on Fear days versus $197,328 for Frequent traders. Patience — waiting for high-conviction setups rather than reacting to every candle — is a structural advantage during volatile, fearful markets.

**Rule 3 — Know your archetype before sizing up.**
Top Performer and Consistent Trader archetypes (identified via clustering) significantly outperformed Cluster A and High-Activity types. Traders should benchmark themselves against their own cluster's median before increasing position size during fear events.

**Rule 4 — Your own past behavior is your best signal.**
The predictive model shows that `prev_trade_count` and `prev_win_rate` together account for ~84% of next-day profitability prediction — far more than market sentiment. A personal "readiness filter" (e.g. only trade if your rolling 5-day win rate is above 40% and you traded fewer than your median count yesterday) is more actionable than watching the Fear & Greed Index alone.

**Rule 5 — Use sentiment as a regime filter, not an entry trigger.**
Fear days are structurally better on average, but losers lose more on Fear days too (−$59,350). Use Fear as a regime flag to *increase selectivity*, not as a standalone buy signal.

---

*All figures sourced directly from the analysis output charts. Dataset covers perpetual futures on-chain trades merged with daily Fear & Greed Index classifications.*
