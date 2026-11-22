# PairFlow Latest Strategy Package — Formal Replay Report

> This report publicly summarizes the historical replay of the latest PairFlow strategy package under a frozen methodology. It is not a return guarantee and does not disclose signal thresholds, multipliers, formulas, or other proprietary strategy parameters.

---

## 1. Report information

| Item | Value |
|---|---|
| Report ID | `PAIRFLOW-20261122-4092` |
| Report date | 2026-11-22 |
| Strategy package | PairFlow |
| Market | Polymarket BTC 5-minute up/down markets |
| Raw markets | 4,092 |
| Formal comparable markets | 4,087 |
| Data span | 2026-09-12 to 2026-11-09 |
| Replay type | Per-market, event-by-event causal replay with full order books |

The raw source includes five additional markets with no actions, no fills, and zero PnL. They are excluded from the formal comparable table and have no economic effect on PnL, turnover, drawdown, or risk statistics.

---

## 2. Strategy positioning and capital requirement

PairFlow is a high-frequency strategy for Polymarket BTC 5-minute markets. It starts with a value-based first entry, continuously evaluates same-direction expansion and switching as market direction changes, and constrains every action through separate execution and risk controls.

The public architecture discloses only these principles:

- a frozen opening reference and real-time market events are used to identify directional changes;
- first entry, expansion, and switching have distinct action semantics;
- signal state and confirmed-fill inventory advance separately;
- additional confirmation and risk controls apply near settlement;
- every action is constrained by per-market capital, executable liquidity, and order state;
- paper and live modes share the same decision path, while paper matching remains an approximation of the exchange.

This strategy may generate materially more actions and consume materially more per-market capital than a conventional low-frequency strategy. Therefore:

> **Do not deploy it live with small capital. The recommended starting balance is at least 1,000 pUSD. Below that level, use paper mode only and do not mechanically scale down the results in this report.**

---

## 3. Formal replay methodology

This report uses the frozen formal replay methodology:

- events are processed causally in historical timestamp order without future data;
- the full order book visible at the time is used to estimate executable price and capacity;
- trading cost, filled shares, cash, inventory, and final settlement use one ledger convention;
- turnover includes principal plus replay trading fees;
- turnover efficiency is `net PnL / all-in turnover`, not account return;
- maximum drawdown is measured on the post-settlement equity curve;
- minimum settled balance uses a 1,000 pUSD initial balance;
- actions without a positive fill do not add inventory or filled cost;
- formal results use one normal order submission per causal action.

The replay reconstructs execution from historically visible data, but it cannot fully reproduce conditional fill loss, network routing, matching priority, server-side order-book differences, or abnormal responses in live trading.

---

## 4. Full aggregate results

| Metric | Result |
|---|---:|
| Formal comparable markets | 4,087 |
| Markets with a positive fill | 4,081 |
| Net PnL | **+39,674.46 pUSD** |
| All-in turnover | 206,800.78 pUSD |
| Turnover efficiency | **19.18%** |
| Maximum drawdown | **-143.69 pUSD** |
| Minimum settled balance | **979.26 pUSD** |
| Worst market | -98.20 pUSD |
| Maximum all-in market cost | 399.93 pUSD |
| Positive-fill actions | 18,470 |
| Profitable markets | 2,903 (71.03%) |
| Losing markets | 1,178 (28.82%) |
| Flat markets | 6 (0.15%) |
| Mean market PnL | +9.71 pUSD |
| Median market PnL | +4.22 pUSD |
| Best market | +773.59 pUSD |

These figures describe historical capital-use efficiency. They do not imply that a 1,000 pUSD account can reproduce all cumulative PnL without concurrency and capital constraints.

---

## 5. Segment performance

The three segments are mutually deduplicated, use full order books, and share the same formal replay methodology.

| Segment | Time range (China Standard Time) | Markets | Net PnL | All-in turnover | Efficiency | Max drawdown | Minimum settled balance | Worst market | Max market cost |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Earlier full-book segment | 2026-09-12 18:10 to 2026-09-15 02:15 | 660 | +6,691.18 | 21,690.61 | 30.85% | -111.81 | 979.26 | -51.14 | 399.34 |
| Collector 3 | 2026-10-28 15:30 to 2026-11-03 11:40 | 1,636 | +15,149.49 | 84,177.24 | 18.00% | -143.69 | 981.83 | -83.93 | 399.80 |
| Collector 5 | 2026-11-03 12:15 to 2026-11-09 18:20 | 1,791 | +17,833.79 | 100,932.92 | 17.67% | -129.53 | 983.35 | -98.20 | 399.93 |
| **Combined** | **Deduplicated** | **4,087** | **+39,674.46** | **206,800.78** | **19.18%** | **-143.69** | **979.26** | **-98.20** | **399.93** |

All three segments are profitable, but their efficiencies differ materially. The earlier segment is stronger while the latter two are closer to each other, so aggregate PnL alone is not sufficient evidence of stability.

---

## 6. Action structure

| Action type | Accepted actions | Positive fills | Positive-fill rate | Principal | All-in cost |
|---|---:|---:|---:|---:|---:|
| First entry | 5,742 | 4,081 | 71.07% | 21,295.73 | 21,923.87 |
| Expansion | 12,412 | 10,584 | 85.27% | 111,167.72 | 115,012.50 |
| Switch | 4,211 | 3,805 | 90.36% | 67,775.33 | 69,864.40 |
| **Total** | **22,365** | **18,470** | **82.58%** | **200,238.78** | **206,800.78** |

There are 3,895 accepted actions without a positive fill. This gap should not be interpreted as one uniform execution error; it means only that no inventory-creating fill was recorded for those accepted actions.

Components are displayed to two decimals. Their rounded sum may differ by up to 0.01 pUSD from the total calculated from unrounded per-action data.

---

## 7. Per-market capital distribution

| All-in market cost | Markets | Share | Net PnL | Turnover | Efficiency | Profitable rate |
|---|---:|---:|---:|---:|---:|---:|
| 0–25 | 2,043 | 49.99% | +7,673.51 | 24,021.34 | 31.94% | 79.93% |
| 25–50 | 765 | 18.72% | +8,106.77 | 27,493.57 | 29.49% | 65.75% |
| 50–100 | 714 | 17.47% | +13,837.19 | 50,149.30 | 27.59% | 61.90% |
| 100–200 | 391 | 9.57% | +5,710.02 | 54,998.37 | 10.38% | 59.08% |
| 200–300 | 106 | 2.59% | +2,628.75 | 25,290.87 | 10.39% | 59.43% |
| 300–400 | 68 | 1.66% | +1,718.22 | 24,847.32 | 6.92% | 45.59% |

High-cost markets remain profitable in aggregate, but their efficiency and profitable rate fall materially. The 300–400 pUSD group contains only 1.66% of markets yet consumes about 12.02% of total turnover, illustrating the strategy's high capital and risk-discipline requirements.

---

## 8. Per-market action-frequency distribution

| Positive-fill actions | Markets | Net PnL | Turnover | Efficiency | Loss rate |
|---|---:|---:|---:|---:|---:|
| 0 | 6 | 0.00 | 0.00 | — | 0.00% |
| 1 | 629 | +634.20 | 3,364.93 | 18.85% | 15.90% |
| 2–3 | 1,689 | +15,212.86 | 31,092.40 | 48.93% | 22.38% |
| 4–6 | 929 | +11,241.25 | 47,937.26 | 23.45% | 38.54% |
| 7–10 | 474 | +7,586.91 | 48,253.39 | 15.72% | 35.23% |
| 11–20 | 312 | +4,560.34 | 58,794.84 | 7.76% | 46.47% |
| 21+ | 48 | +438.90 | 17,357.95 | 2.53% | 62.50% |

The 360 markets with at least 11 positive fills represent 8.81% of markets, consume 36.82% of turnover, and contribute only 12.60% of PnL, for a combined efficiency of 6.56%. These markets are a primary source of live capital use, execution drift, and tail risk.

---

## 9. Drawdown and tail stability

- Every 100-market rolling window is profitable across all three segments; the weakest is +166.01 pUSD.
- 96 markets lose at least 25 pUSD.
- 26 markets lose at least 50 pUSD.
- 3 markets lose at least 75 pUSD.
- No market loses 100 pUSD or more.
- 174 markets use at least 200 pUSD of all-in capital, including 68 at or above 300 pUSD.

Segment tail statistics:

| Segment | Loss ≥25 | Loss ≥50 | Loss ≥75 | Cost ≥200 | Cost ≥300 | Weakest rolling-100 PnL |
|---|---:|---:|---:|---:|---:|---:|
| Earlier full-book segment | 12 | 1 | 0 | 9 | 5 | +246.52 |
| Collector 3 | 43 | 11 | 1 | 72 | 28 | +279.65 |
| Collector 5 | 41 | 14 | 2 | 93 | 35 | +166.01 |

The frozen replay contains no market loss beyond 100 pUSD, but the latest segment contains more high-cost and large-loss markets. Tail risk should not be considered eliminated.

---

## 10. PnL concentration and consistency

| Excluded winners | Share of total PnL removed | Remaining PnL |
|---|---:|---:|
| Best 1 | 1.95% | +38,900.87 |
| Best 3 | 4.86% | +37,744.78 |
| Best 5 | 7.31% | +36,773.81 |
| Best 10 | 12.14% | +34,856.37 |

Aggregate PnL does not depend on one extreme market. All three mutually exclusive segments and all rolling windows are profitable, supporting historical consistency. However, the total data span is still under two months and does not cover a complete long-term market cycle.

---

## 11. Live-trading boundary

Historical replay cannot fully model:

- conditional zero fills when many participants compete for the same favorable signal;
- adverse selection where the most valuable actions move beyond the limit and fail to fill;
- short-lived differences between the local book and the exchange's server-side matching book;
- variability in network routing, signing, order receipt, matching delay, and response delivery;
- partial fills, lost responses, delayed order status, and abnormal recovery;
- constraints caused by capital size, account state, or changes in market rules.

Live results may therefore be materially worse than replay results. The gap may not resemble uniform slippage; it can be concentrated in the actions that look most favorable in the replay.

---

## 12. Public disclosure boundary

This report discloses:

- data range, market count, and statistical methodology;
- PnL, turnover, efficiency, drawdown, and per-market risk;
- action types and capital-use distributions;
- historical stability and live-trading limitations.

This report does not disclose:

- exact signal thresholds or weights;
- first-entry, expansion, or switching formulas and multipliers;
- late-stage confirmation curves or risk-trimming parameters;
- depth valuation, fee budgeting, or limit-price calculation details;
- other internal rules sufficient to reproduce the strategy.

---

## 13. Risk notice

PairFlow is a high-frequency, capital-intensive strategy, not a low-risk savings product. Positive historical replay does not guarantee future live profitability.

- **Do not deploy live with small capital; the recommended starting balance is at least 1,000 pUSD.**
- Run paper mode first and observe actual network quality, order-book completeness, and action frequency.
- Do not use essential living funds, borrowed money, or capital you cannot afford to lose.
- Continuously monitor high-frequency markets, maximum per-market cost, unfilled-action ratios, and realized drawdown.
- Changes in market structure, fees, platform rules, or infrastructure can invalidate historical results.

This report is provided only for technical research and historical disclosure. It is not investment advice, a return promise, or a risk guarantee.
