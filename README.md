#  Crypto Trader Sentiment Analysis
### Fear & Greed Index × On-Chain Trading Behavior

##  Project Structure

├── merged_df.csv                              # Merged daily trader + sentiment data
├── trader_df.csv                              # Raw trade-level data
├── analysis_partB.py                          # Part B — Core analysis (Q1–Q4)
├── insights_v3.py                             # Insight + Bonus charts (final version)
│
├── outputs/
│   ├── fear_vs_greed_performance.png          # Q1 — PnL / Win Rate / Drawdown
│   ├── q2_behavior_shifts.png                 # Q2 — Trades / Position Size / Win Rate
│   ├── q3_trader_segments.png                 # Q3 — Trader segmentation
│   ├── partc_strategy_rules.png               # Part C — Strategy Rules of Thumb
│   ├── insight1_pnl_by_sentiment.png          # Insight 1 — All sentiment labels
│   ├── insight2_trades_vs_pnl.png             # Insight 2 — Activity vs PnL
│   ├── insight3_segment_sentiment_heatmap.png # Insight 3 — Segment × Sentiment
│   ├── bonus_clustering.png                   # Bonus — KMeans Behavioral Archetypes
│   └── bonus_predictive_model.png             # Bonus — Random Forest Profitability Model
│
├── README.md
└── writeup.md
```

---

##Setup & Requirements

### 1. Install dependencies

```bash
pip install pandas numpy matplotlib scipy scikit-learn
```

> Python 3.9+ recommended.

### 2. Data files required

Place both CSV files in the **same directory** as the scripts:

| File | Description |
|------|-------------|
| `merged_df.csv` | Daily aggregated trader metrics merged with Fear & Greed sentiment |
| `trader_df.csv` | Raw individual trade records (account, size, side, direction, date) |

### 3. Run the analysis

```bash
# Full analysis — Q1 through Q4 + Part C + Bonus
python analysis_partB.py

# Insight + Bonus charts only
python insights_v3.py
```

All charts are saved to the current working directory as `.png` files at 150 DPI.

---

## Column Reference

### `merged_df.csv`

| Column | Description |
|--------|-------------|
| `account` | Trader wallet address |
| `trade_date` | Date of trading activity |
| `daily_pnl` | Net profit/loss for the day (USD) |
| `trade_count` | Number of trades executed that day (may show as `trade_cou` in Excel) |
| `avg_size` | Average position size (USD) |
| `win_rate` | Fraction of winning trades (0–1) |
| `avg_leverage` | Average leverage used |
| `drawdown` | Intraday drawdown proxy (USD, negative = loss) |
| `cum_pnl` | Cumulative PnL to date (USD) |
| `classification` | Sentiment label: Extreme Fear / Fear / Neutral / Greed / Extreme Greed |
| `sentiment_group` | Simplified group: Fear / Neutral / Greed |

### `trader_df.csv`

| Column | Description |
|--------|-------------|
| `account` | Trader wallet address |
| `side` | Order side: BUY / SELL |
| `direction` | Position direction: Buy / Sell |
| `size_usd` | Trade size in USD |
| `execution_size_token` | Token amount executed |
| `closed_pnl` | Realised PnL on position close |
| `trade_date` | Date of the trade |

---

## Key Notes

- **Long/Short ratio** is derived from `trader_df.direction` (Buy/Sell). The pre-aggregated `long_trades` / `short_trades` columns in `merged_df` are zero-filled in this dataset and are not used.
- **PnL clipping** uses data-driven percentiles (1st–99th) to preserve true distribution shape.
- The `trade_count` column may appear truncated as `trade_cou` in some Excel views — all scripts resolve this automatically via a safe column resolver.
- **Bonus section** requires `scikit-learn` for KMeans clustering and Random Forest classification.

---

## Output Chart Summary

| Chart | Key Finding |
|-------|-------------|
| `fear_vs_greed_performance.png` | Fear: $209,373 mean PnL, 41.6% win rate — vs Greed: $78,341, 35.0% |
| `q2_behavior_shifts.png` | 3.7× more trades on Fear days (4,183 vs 1,120); position size only 11% higher |
| `q3_trader_segments.png` | High-PnL traders: $587,698 total; Infrequent traders win rate 45% vs 37% Frequent |
| `partc_strategy_rules.png` | High-PnL + Fear = $394,276 mean PnL; Infrequent + Fear = $325,809 |
| `insight1_pnl_by_sentiment.png` | Fear dominates at $209,373; Greed $99,676; Neutral lowest at $19,843 |
| `insight3_segment_sentiment_heatmap.png` | Winners: $218,041 on Fear vs $87,342 on Greed; Losers: −$59,350 on Fear |
| `bonus_clustering.png` | 4 archetypes via KMeans (k=4): Cluster A, Consistent, High-Activity, Top Performers |
| `bonus_predictive_model.png` | prev_trade_count is #1 feature (60% importance) for predicting next-day profitability |
