<p align="center">
  <img src="./assets/naka-mascot-transparent.png" alt="Naka mascot" width="180">
</p>

<h1 align="center">Polymarket BTC 5m Automated Trading Bot</h1>

<p align="center"><strong>Polymarket Up / Down · OKX BTCUSDT Perpetual</strong></p>

<p align="center">A research-driven automated trading system built around independently developed quantitative signal strategies for Polymarket BTC 5m and OKX BTC futures, with execution, risk management, and runtime monitoring.</p>

<p align="center"><a href="./README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <a href="https://github.com/naka2027/polymarket-bot/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/naka2027/polymarket-bot?display_name=tag&amp;label=Release"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%2F11-536475">
  <img alt="Linux / VPS" src="https://img.shields.io/badge/Linux-VPS-536475">
</p>

<p align="center">
  <a href="https://github.com/naka2027/polymarket-bot/releases/latest"><strong>Latest release</strong></a> ·
  <a href="./docs/en/quick-start.md"><strong>Quick start</strong></a> ·
  <a href="./docs/en/strategies.md"><strong>Strategies</strong></a> ·
  <a href="./docs/en/faq.md"><strong>FAQ</strong></a> ·
  <a href="./docs/en/fees.md"><strong>Trading fees</strong></a> ·
  <a href="./reports/REPORTS_EN.md"><strong>Research reports</strong></a>
</p>

---

## 👀 Product interface

![Windows desktop dashboard in English](./assets/polymarket-dashboard-en.png)

<p align="center"><sub>Windows desktop · English interface</sub></p>

## ✨ Core capabilities

| Core module | Capabilities |
| --- | --- |
| **Proprietary quantitative signal strategies** | Over six months of continuous research, historical replay, and live-market observation, with ongoing iteration focused on adaptability and stability across market conditions. |
| **Polymarket BTC 5m** | Research-driven signal decisions, automated execution, and outcome tracking for BTC 5-minute Up / Down markets. |
| **OKX BTC futures** | An independently developed BTC futures signal strategy with automated execution, position maintenance, and risk protection. |
| **Risk management** | Position controls, account limits, order validation, and runtime exception handling around each strategy. |
| **Operations & monitoring** | Windows desktop and Linux/VPS cloud dashboards, status monitoring, logs, and fault recovery. |

Polymarket and OKX have separate strategy and execution paths. Their public overviews are collected in the [Strategy Overview Center](./docs/en/strategies.md).

## 💳 Trading fee

A **0.6% trading fee** applies to the actual filled notional of Polymarket live orders submitted through the software. Orders with no fill do not incur this filled-order fee.

This fee excludes venue fees, on-chain costs, OKX trading costs, and third-party infrastructure. See [Trading Fee Information](./docs/en/fees.md) for the full boundary.

## 🧩 How it works

```mermaid
flowchart TD
    A[Market data and context] --> B[Freshness and continuity checks]
    B --> C[Signal review and market context]
    C --> D{Eligible trade candidate?}
    D -- No --> E[Skip and log reason]
    D -- Yes --> F[Sizing and risk limits]
    F --> G[Execution and order tracking]
    G --> H[Outcome and state maintenance]
    E --> H
    H --> I[Dashboard and logs]
```

This diagram shows the general workflow. Public overviews for each market are collected in the [Strategy Overview Center](./docs/en/strategies.md).

## 🚀 Download & Deploy

| Platform | Installation |
| --- | --- |
| **Windows 10/11 (64-bit)** | [Download the installer](https://github.com/naka2027/polymarket-bot/releases/latest), run it, and follow the prompts |
| **Linux x86_64 / VPS** | [One-command cloud deployment](./docs/en/deployment.md) |

After installation, follow [Quick Start](./docs/en/quick-start.md) for first-time setup. Paper-mode validation is recommended before live use. See [Installation & Deployment](./docs/en/deployment.md) for the steps.

## ❓ Frequently Asked Questions

| Common question | Short answer |
| --- | --- |
| [Can I use it without coding?](./docs/en/faq.md#q03) | Windows has an installer; Linux has command-based setup. Configuration and paper validation are still needed. |
| [Is it open source or completely free?](./docs/en/faq.md#q05) | The proprietary strategy source is not published; filled Polymarket live orders follow the current fee model. |
| [Why isn't the running bot placing orders?](./docs/en/faq.md#q13) | It may deliberately skip a window, be unready, hit risk limits, or face an external fault. |
| [Can OKX automation affect existing positions or orders?](./docs/en/faq.md#q15) | Check the instrument's positions and orders before enabling exclusive automated maintenance. |
| [Do backtests or paper results prove live profitability?](./docs/en/faq.md#q18) | No; fills, fees, latency, and research assumptions may make live outcomes different. |

[**Read all 26 FAQ answers →**](./docs/en/faq.md)

## 📊 Strategy research & historical replays

A compact overview of **historical replay results** for the independently developed strategies. Full reports cover yearly performance, recent windows, drawdown paths, and validation methods.

### Polymarket BTC 5m

#### PairFlow latest strategy package

PairFlow is an event-driven high-frequency strategy that manages inventory and risk through first entry, expansion, and switching in Polymarket BTC five-minute markets. It has a substantial capital requirement: **do not deploy it live with small capital; the recommended starting balance is at least 1,000 pUSD**. The public overview explains only the architecture and does not disclose thresholds, multipliers, or sizing formulas.

| Replay metric | PairFlow |
| --- | ---: |
| Data range | 2026-09-12 to 2026-11-09 |
| Formal comparable markets | 4,087 |
| Net PnL | +39,674.46 pUSD |
| All-in turnover | 206,800.78 pUSD |
| Turnover efficiency | 19.18% |
| Maximum drawdown | -143.69 pUSD |
| Worst market | -98.20 pUSD |
| Public overview | [PairFlow Strategy](./docs/en/pairflow-strategy.md) |
| Full report | [PairFlow Formal Replay](./reports/BACKTEST_PAIRFLOW_EN.md) |

The historical standardized replays for other strategy packages are listed below.

Both strategies use the same **standardized `+4 / -5 / 0` scoring convention**, but their participation rates and historical intervals differ.

| Replay metric | **V4 Final + L2 Opt** | **Stability Expansion** |
| --- | ---: | ---: |
| Positioning | **Standard · Recommended for live trading** | **Long-term live validation pending · Use with caution** |
| Historical period | 2021-07-24 to 2026-10-11 | 2021-09-10 to 2026-09-12 |
| Executed selections | **15,361** | **146,846** |
| Historical win rate | **67.31%** | **63.87%** |
| Standardized net score | +16,255 | +109,880 |
| Max drawdown (score points) | -52 | -88 |
| Longest losing streak | 8 trades | 9 trades |
| Full reports | [Standardized replay](./reports/BACKTEST_V16_EN.md) | [Standardized replay](./reports/BACKTEST_EN.md) · [Dynamic sizing & risk replay](./reports/BACKTEST_CAPITAL_EN.md) |

V4 Final + L2 Opt is the current standard strategy recommended for live use. Stability Expansion has historical replay results but has not yet undergone long-term live validation. Participation volume differs, so **cumulative standardized scores should not be compared directly**.

### OKX BTCUSDT perpetual futures

**Strategy focus: limit downside and allow profitable positions to run.** Unlike a market with a fixed Up/Down settlement, futures positions can exit when protective conditions are triggered or remain open as a trend develops, with dynamic protection managing the position. The important measures are therefore **profit/loss structure, return path, and drawdown**—not win rate alone.

**Historical execution replay** (Jul 2020 – Sep 2026; report dated Sep 23, 2026): **135 completed trades**, **78 wins / 57 losses**. The three leverage-cap models below replay the same trades.

| Leverage cap | Profit Factor (PF) | Theoretical ending equity¹ | Max closed-equity drawdown |
| ---: | ---: | ---: | ---: |
| 5× | **4.60** | **98,375.71 USDT** | -22.86% |
| 10× | **5.70** | **7,855,368.80 USDT** | -32.17% |
| 20× | **7.01** | **926,901,132.50 USDT** | -41.60% |

¹ **Research model, not live returns.** Starting equity is 100 USDT, with each trade theoretically compounding all current strategy equity, historical execution proxies, and 8 bp round-trip costs. Real market capacity, funding, liquidation, and slippage are not fully modeled. Higher leverage also magnifies losses and drawdowns; theoretical ending equity is not a return forecast.

📄 [Full OKX futures replay: exit structure, yearly returns & cost sensitivity (Sep 23, 2026)](./reports/BACKTEST_OKX_EN.md)

> These are dated research snapshots, not live trading results or guarantees of future performance. Polymarket standardized scores, dynamic capital simulations, and OKX futures replays use different methodologies and must not be converted or combined as if they were equivalent.

[**Explore all research reports →**](./reports/REPORTS_EN.md)

## 📚 Documentation

| Topic | Document |
| --- | --- |
| Windows installation, Linux / BT Panel deployment, HTTPS proxying & updates | [Installation & Deployment](./docs/en/deployment.md) |
| Post-install configuration and reference live-settings screenshot | [Quick Start](./docs/en/quick-start.md) |
| Polymarket 0.6% trading fee and fee boundary | [Trading Fee Information](./docs/en/fees.md) |
| Public strategy overview index for each market | [Strategy Overview Center](./docs/en/strategies.md) |
| Questions about the product, setup, fees, trading modes, and risk | [FAQ](./docs/en/faq.md) |
| Runtime monitoring, troubleshooting, and credentials | [Operations & Security](./docs/en/operations-security.md) |
| Historical strategy and futures research | [Report Center](./reports/REPORTS_EN.md) |

[Documentation hub](./docs/en/README.md) · [Release history](https://github.com/naka2027/polymarket-bot/releases)

## 🤝 Sponsorship & Custom Strategy Development

### Sponsor the project

If this project has been helpful, you can support its continued development through an on-chain contribution.

**EVM sponsorship address**

`0x87ee75a85fa4266fd3dc83cbeda11588badbe892`

### Custom strategy development

Custom strategy development is available. Bring your idea, and I'll help turn it into a working solution.

Contact: [Telegram @polymarket_b](https://t.me/polymarket_b)

## ⚠️ Risk, security & terms

Automated trading and backtests do not guarantee returns. You may lose part or all of your funds. Check platform access rules, applicable law, trading costs, and credential security. This independent project is not affiliated with or endorsed by Polymarket or OKX and cannot be used to bypass geographic restrictions.

This repository publishes documentation, installer/migration scripts, and official binary-release links, **not the full proprietary strategy source code**. See the root [`LICENSE`](./LICENSE) for reserved rights and permitted access, and read the [security guide](./docs/en/operations-security.md) before configuring credentials.

Support: [GitHub Issues](https://github.com/naka2027/polymarket-bot/issues) · [Telegram @polymarket_b](https://t.me/polymarket_b) (installation and technical support). Never publish private keys, API keys, tokens, passwords, or unredacted logs.
