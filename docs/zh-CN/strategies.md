# 策略说明中心

**简体中文** | [English](../en/strategies.md)

[返回产品首页](../../README.md) · [研究报告中心](../../reports/REPORTS.md) · [文档中心](./README.md)

这里集中展示各交易市场的公开策略说明。策略说明用于理解总体思路、运行方式和风险边界；回放报告用于查看特定日期、特定数据与冻结口径下的历史统计。两者都不构成投资建议或收益承诺。

## 最新 Polymarket 策略包

### PairFlow

PairFlow 是面向 Polymarket BTC 5 分钟涨跌市场的事件驱动高频策略。它通过首笔、扩仓和换向维护库存与风险，并将核心信号、风险控制和交易执行分层处理。

该策略对资金规模要求较高，禁止小资金直接实盘，建议初始资金不少于 1,000 pUSD。

- [阅读 PairFlow 策略思路](./pairflow-strategy.md)
- [查看 PairFlow 正式回放报告](../../reports/BACKTEST_PAIRFLOW.md)

公开说明不会披露具体信号阈值、倍率、金额公式、限价算法或其他可直接复现策略的内部参数。

## 其他 Polymarket 策略包

其他策略包的说明与报告继续按既有口径保留：

- [V4 Final + L2 Opt 标准策略报告](../../reports/BACKTEST_V16.md)
- [Stability Expansion 标准回放](../../reports/BACKTEST.md)
- [Stability Expansion 动态仓位与风控回放](../../reports/BACKTEST_CAPITAL.md)

这些报告使用的标准分或资金模型与 PairFlow 的 pUSD 执行回放不同，不能直接混算。

## OKX BTC 永续合约策略

OKX 策略使用已经确认完成的行情生成候选，并由独立链路完成仓位、订单、保护和恢复。

- [阅读 OKX 策略公开说明](./okx-strategy.md)
- [查看 OKX 公开回测报告](../../reports/BACKTEST_OKX.md)

## 阅读边界

- 策略说明只公开架构、流程和风险边界；
- 回放报告公开聚合数据、稳定性和模型限制；
- 私有公式、阈值、特征权重、内部参数和逐笔数据不公开；
- 历史研究结果不等于未来实盘表现。
