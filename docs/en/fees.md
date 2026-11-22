# Trading Fee Information

[简体中文](../zh-CN/fees.md) | **English**

[← Product overview](../../README_EN.md) · [Quick Start](./quick-start.md) · [Documentation](./README.md)

## Current fee model

A **0.6% trading fee** applies to the actual filled notional of Polymarket live orders submitted through the software. An order with no fill does not incur this filled-order fee.

## Fee boundary

The 0.6% software trading fee does not include:

- trading fees charged by Polymarket or another venue;
- gas, deposit, withdrawal, conversion, or bridging costs;
- OKX exchange fees, funding, or liquidation costs;
- VPS, domain, network, or other third-party service costs.

Paper mode creates no real trades and incurs no real filled-order fee. Historical replay reports use their own frozen research methodologies and should not be interpreted as final live account proceeds.

## Risk and responsibility

The software does not custody user funds. Users remain responsible for their wallets, trading accounts, credentials, and trading risk, and should verify orders, fills, balances, and positions directly at the venue.

Automated trading and historical replays do not guarantee returns. Networks, order books, matching, partial fills, platform rules, and market volatility can all make actual outcomes different. Users must independently confirm applicable law, platform eligibility, and risk tolerance.

The repository does not publish the complete proprietary strategy source. See the root [`LICENSE`](../../LICENSE) for copyright and repository-use boundaries.
