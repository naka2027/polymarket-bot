# Strategy Overview Center

[简体中文](../zh-CN/strategies.md) | **English**

[Back to product overview](../../README_EN.md) · [Research Report Center](../../reports/REPORTS_EN.md) · [Documentation](./README.md)

This page collects the public strategy overviews for each supported market. A strategy overview explains the high-level design, runtime flow, and risk boundary. A replay report presents historical statistics under a dated dataset and frozen methodology. Neither is investment advice or a return promise.

## Latest Polymarket strategy package

### PairFlow

PairFlow is an event-driven high-frequency strategy for Polymarket BTC five-minute up/down markets. It manages inventory and risk through first entry, expansion, and switching, with separate core-signal, risk, and execution layers.

The strategy has substantial capital requirements. Do not deploy it live with small capital; the recommended starting balance is at least 1,000 pUSD.

- [Read the PairFlow strategy overview](./pairflow-strategy.md)
- [View the PairFlow formal replay report](../../reports/BACKTEST_PAIRFLOW_EN.md)

The public overview does not disclose exact signal thresholds, multipliers, sizing formulas, limit-price algorithms, or other internal parameters sufficient to reproduce the strategy.

## Other Polymarket strategy packages

The other strategy-package descriptions and reports remain available under their existing methodologies:

- [V4 Final + L2 Opt standardized strategy report](../../reports/BACKTEST_V16_EN.md)
- [Stability Expansion standardized replay](../../reports/BACKTEST_EN.md)
- [Stability Expansion dynamic sizing and risk replay](../../reports/BACKTEST_CAPITAL_EN.md)

Their standardized-score or capital models differ from PairFlow's pUSD execution replay and must not be combined directly.

## OKX BTC perpetual strategy

The OKX strategy generates candidates from confirmed market data and uses a separate path for positions, orders, protection, and recovery.

- [Read the OKX strategy overview](./okx-strategy.md)
- [View the OKX public backtest](../../reports/BACKTEST_OKX_EN.md)

## Reading boundary

- strategy pages disclose architecture, workflow, and risk boundaries only;
- replay reports disclose aggregate results, stability, and model limitations;
- proprietary formulas, thresholds, feature weights, internal parameters, and per-trade data remain private;
- historical research results are not future live performance.
