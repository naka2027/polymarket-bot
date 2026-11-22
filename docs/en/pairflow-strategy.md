# PairFlow Strategy Overview (Public Edition)

[简体中文](../zh-CN/pairflow-strategy.md) | **English**

[Back to product overview](../../README_EN.md) · [View the formal replay report](../../reports/BACKTEST_PAIRFLOW_EN.md) · [Download the latest release](https://github.com/naka2027/polymarket-bot/releases/latest)

> This page describes only PairFlow's high-level design and risk boundary. It does not disclose reproducible thresholds, multipliers, sizing formulas, or internal parameters.

## 1. Strategy positioning

PairFlow is an event-driven, high-frequency strategy for Polymarket BTC five-minute up/down markets. Instead of making only one terminal-direction prediction, it maintains three distinct action types—first entry, expansion, and switching—under separate risk and execution controls.

Its action frequency, per-market turnover, and capital usage can be materially higher than those of a conventional low-frequency strategy.

> **Do not deploy PairFlow live with small capital. The recommended starting balance is at least 1,000 pUSD. Below that level, use paper mode first to observe action frequency, capital usage, and execution behavior.**

## 2. Three-layer architecture

PairFlow can be summarized as three separate layers:

1. **Core signal layer:** identifies the first value opportunity and later directional changes;
2. **Risk layer:** constrains per-market capital, late-stage risk, abnormal books, and non-executable actions;
3. **Execution layer:** converts a decision into an order, handles fills, no-fills, and partial fills, and maintains the local ledger.

The layers separately answer whether a trade is valuable, whether it is allowed, and how it should be executed.

## 3. First entry, expansion, and switching

### First entry

The first entry starts from relative value in the current market. The system does not trade merely because one side is cheaper or more expensive; it also reviews the order book, market phase, and directional reference.

### Expansion

When the direction remains aligned and risk conditions permit, the strategy may add inventory on the same side. Expansion is not a mechanical repetition of the first entry: price, executable depth, existing inventory, and per-market capital are reviewed again.

### Switching

When the real-time direction changes meaningfully relative to the opening reference, the strategy may enter switching logic. Switching considers existing inventory on both sides, current executable prices, and worst-case settlement risk instead of simply clearing one side and starting over.

Exact trigger levels, residual targets, multipliers, and sizing calculations are proprietary and are not disclosed here.

## 4. Event-driven state progression

PairFlow is awakened by real-time market events rather than repeatedly polling the same state at a fixed frequency. Two independent feeds are coordinated into one unique latest-event stream for strategy progression.

Signal state and the fill ledger remain separate:

- accepted signals advance in causal order;
- only exchange-confirmed fills add inventory and reduce cash;
- a no-fill is never invented as a position;
- the same causal signal is not submitted repeatedly, while a genuinely new event may still create a new action.

## 5. Execution and risk controls

Every candidate must also pass order-book completeness, data freshness, account balance, order-state, and per-market capital controls. Near settlement, stricter directional confirmation and risk handling reduce tail exposure caused by the combination of late low prices, large sizing, and high turnover.

Paper and live modes share the same decision path, but paper matching can only approximate network transport, matching delay, and real order-book changes. Live trading must especially account for conditional fill loss, where the most favorable actions may be the hardest to fill when many participants compete simultaneously.

## 6. Reading the historical replay

The [PairFlow formal replay report](../../reports/BACKTEST_PAIRFLOW_EN.md) discloses PnL, all-in turnover, efficiency, drawdown, per-market cost, and high-frequency-market distributions under a full-order-book replay and one ledger convention.

The replay is a frozen historical research result, not realized live performance or a guarantee of future results. Use paper mode before live deployment and continuously monitor unfilled actions, per-market capital, high-frequency markets, and realized drawdown.

## 7. Risk notice

- PairFlow is a high-frequency, capital-intensive strategy and is not suitable for small-capital live deployment;
- historical replay cannot fully reproduce networks, matching, or conditional no-fills;
- frequent switching and expansion can amplify turnover, capital use, and tail losses;
- changes in market structure, platform rules, trading costs, or infrastructure can invalidate historical results;
- automated trading can result in partial or total loss of funds.

This page is a public architecture overview only. It is not investment advice, a return promise, or a risk guarantee.
