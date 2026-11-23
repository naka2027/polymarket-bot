<p align="center">
  <img src="./assets/naka-mascot-transparent.png" alt="Naka mascot" width="180">
</p>

<h1 align="center">Polymarket BTC 5m 自动化交易机器人</h1>

<p align="center"><strong>Polymarket Up / Down · OKX BTCUSDT 永续合约</strong></p>

<p align="center">以持续自主研发的量化信号策略为核心，面向 Polymarket BTC 5m 与 OKX BTC 合约市场，集成自动交易、风险管理和运行监控。</p>

<p align="center"><strong>简体中文</strong> · <a href="./README_EN.md">English</a></p>

<p align="center">
  <a href="https://github.com/naka2027/polymarket-bot/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/naka2027/polymarket-bot?display_name=tag&amp;label=Release"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%2F11-536475">
  <img alt="Linux / VPS" src="https://img.shields.io/badge/Linux-VPS-536475">
</p>

<p align="center">
  <a href="https://github.com/naka2027/polymarket-bot/releases/latest"><strong>下载最新版本</strong></a> ·
  <a href="./docs/zh-CN/quick-start.md"><strong>快速开始</strong></a> ·
  <a href="./docs/zh-CN/strategies.md"><strong>策略说明</strong></a> ·
  <a href="./docs/zh-CN/faq.md"><strong>常见问题 FAQ</strong></a> ·
  <a href="./docs/zh-CN/fees.md"><strong>手续费说明</strong></a> ·
  <a href="./reports/REPORTS.md"><strong>研究报告</strong></a>
</p>

---

## 👀 产品界面

![Windows 控制台中文界面](./assets/polymarket-dashboard.png)

<p align="center"><sub>Windows 桌面端 · 中文界面</sub></p>

## ✨ 核心能力

| 核心模块 | 主要能力 |
| --- | --- |
| **自研量化信号策略** | 持续半年以上的策略研究、历史回放与真实市场观察；根据不同市场环境持续迭代，重视适应性与稳定性。 |
| **Polymarket BTC 5m** | 以自研信号策略驱动 BTC 5 分钟 Up / Down 交易，完成信号决策、自动执行与交易结果跟踪。 |
| **OKX BTC 合约** | 独立研发的 BTC 合约量化策略，支持信号判断、自动化执行、仓位维护与风险保护。 |
| **风险管理** | 围绕策略运行实施仓位控制、账户限制、订单校验与异常处理。 |
| **运行与监控** | Windows 桌面端与 Linux / VPS 云端控制台，支持状态查看、日志记录和异常恢复。 |

Polymarket 与 OKX 使用各自的信号策略和交易链路，公开说明统一参见 [策略说明中心](./docs/zh-CN/strategies.md)。

## 💳 交易手续费

通过软件提交并实际成交的 Polymarket 实盘订单，按实际成交金额收取 **0.6% 交易手续费**；未成交订单不产生该笔成交手续费。

该费用不包含交易平台自身费用、链上成本、OKX 交易费用或服务器等第三方费用。完整边界见 [交易手续费说明](./docs/zh-CN/fees.md)。

## 🧩 系统怎样工作

```mermaid
flowchart TD
    A[行情与市场状态] --> B[数据健康与连续性检查]
    B --> C[信号决策与市场环境复核]
    C --> D{可执行的交易候选?}
    D -- 否 --> E[跳过并记录原因]
    D -- 是 --> F[仓位计算与风险限制]
    F --> G[交易执行与订单跟踪]
    G --> H[结果与状态维护]
    E --> H
    H --> I[控制台与运行日志]
```

图示为系统总体流程。各市场策略的公开说明统一参见 [策略说明中心](./docs/zh-CN/strategies.md)。

## 🚀 下载与部署

| 运行平台 | 安装方式 |
| --- | --- |
| **Windows 10/11（64 位）** | [下载安装程序](https://github.com/naka2027/polymarket-bot/releases/latest)，运行后按提示完成安装 |
| **Linux x86_64 / VPS** | [查看一键部署命令](./docs/zh-CN/deployment.md)，自动完成云端安装 |

安装完成后，阅读 [快速开始](./docs/zh-CN/quick-start.md) 进行首次配置；建议先在模拟模式下验证。详细步骤以 [安装与部署](./docs/zh-CN/deployment.md) 为准。

## ❓ 先看常见问题

| 你可能想问 | 快速回答 |
| --- | --- |
| [不会写代码也能使用吗？](./docs/zh-CN/faq.md#q03) | Windows 有安装包；Linux 提供命令部署，但仍需配置与模拟验证。 |
| [这是开源或完全免费的软件吗？](./docs/zh-CN/faq.md#q05) | 完整专有源码未公开；Polymarket 实盘成交按当前手续费规则收费。 |
| [为什么机器人运行了却不下单？](./docs/zh-CN/faq.md#q13) | 可能是主动跳过、状态未就绪、风控阻止或外部异常。 |
| [OKX 自动化会影响已有仓位或订单吗？](./docs/zh-CN/faq.md#q15) | 启用前必须检查该品种仓位和订单，系统会独占维护相关状态。 |
| [回测与 Paper 结果能代表实盘盈利吗？](./docs/zh-CN/faq.md#q18) | 不能；成交、费用、延迟和研究假设都可能导致差异。 |

[**查看完整 FAQ（26 个问题）→**](./docs/zh-CN/faq.md)

## 📊 策略研究与历史回放

这里汇总自研策略的**历史回放关键指标**。完整报告还包含年度表现、近期窗口、回撤路径和验证方法。

### Polymarket BTC 5m

#### PairFlow 最新策略包

PairFlow 是事件驱动的高频策略，通过首笔、扩仓和换向维护 Polymarket BTC 5 分钟市场中的库存与风险。它对初始资金要求较高，**禁止小资金直接启动实盘，建议初始资金不少于 1,000 pUSD**。公开说明只介绍总体思路，不披露具体阈值、倍率或金额公式。

| 回放指标 | PairFlow |
| --- | ---: |
| 数据范围 | 2026-09-12 ～ 2026-11-09 |
| 正式可比市场 | 4,087 |
| 净收益 | +39,674.46 pUSD |
| 含费周转量 | 206,800.78 pUSD |
| 周转效率 | 19.18% |
| 最大回撤 | -143.69 pUSD |
| 最差单局 | -98.20 pUSD |
| 公开说明 | [PairFlow 策略思路](./docs/zh-CN/pairflow-strategy.md) |
| 完整报告 | [PairFlow 正式回放](./reports/BACKTEST_PAIRFLOW.md) |

以下为其他策略包的历史标准化回放说明。

两套策略使用相同的 `+4 / -5 / 0` **标准化计分口径**，但历史参与频率和回放区间不同。

| 回放指标 | **V4 Final + L2 Opt** | **Stability Expansion** |
| --- | ---: | ---: |
| 策略定位 | **标准策略 · 实盘建议** | **未经长期实盘验证，谨慎使用** |
| 历史区间 | 2021-07-24 ～ 2026-10-11 | 2021-09-10 ～ 2026-09-12 |
| 实际参与订单 | **15,361 笔** | **146,846 笔** |
| 历史胜率 | **67.31%** | **63.87%** |
| 标准化净得分 | +16,255 | +109,880 |
| 最大回撤（标准分） | -52 | -88 |
| 最长连续亏损 | 8 笔 | 9 笔 |
| 完整报告 | [标准回放](./reports/BACKTEST_V16.md) | [标准回放](./reports/BACKTEST.md) · [动态仓位与风控回放](./reports/BACKTEST_CAPITAL.md) |

V4 Final + L2 Opt 为当前实盘建议使用的标准策略。Stability Expansion 已有历史回放结果，但尚未经过长期实盘验证。两者参与次数不同，**累计标准化得分不宜直接比较**。

### OKX BTCUSDT 永续合约

**策略重点：控制亏损，让盈利持仓尽可能延续。** 不同于固定结算的 Up/Down 市场，合约交易可以在不利行情中触发保护退出，也可以在行情延续时通过动态保护管理盈利持仓。历史表现因此不仅要看胜率，更要看**盈亏结构、收益路径与回撤**。

**历史执行回放**（2020-07 ～ 2026-09，报告日期：2026-09-23）：**135 笔**完成交易，**78 胜 / 57 负**；以下三种杠杆上限模型基于同一组交易。

| 杠杆上限 | 利润因子（PF） | 理论复投期末权益¹ | 最大已结算回撤 |
| ---: | ---: | ---: | ---: |
| 5× | **4.60** | **98,375.71 USDT** | -22.86% |
| 10× | **5.70** | **7,855,368.80 USDT** | -32.17% |
| 20× | **7.01** | **926,901,132.50 USDT** | -41.60% |

¹ **研究模型，不是实盘收益。** 初始权益为 100 USDT，假设每笔按当时全部策略权益复投，使用历史成交代理和双边 8 bp 成本；未完整模拟真实成交容量、资金费率、强平及滑点。高杠杆同时放大亏损与回撤，理论终值不能直接用于收益预测。

📄 [查看 OKX 合约完整回测：退出结构、年度收益与成本压力（2026-09-23）](./reports/BACKTEST_OKX.md)

> 回放数据是特定日期的研究快照，不是实盘业绩，也不保证未来表现。Polymarket 的标准分、动态仓位模型与 OKX 合约资金回放采用不同口径，不能将结果直接换算或混算。

[**查看全部研究报告 →**](./reports/REPORTS.md)

## 📚 文档导航

| 想了解什么 | 对应文档 |
| --- | --- |
| Windows 安装、云端一键/宝塔部署、反向代理与更新 | [安装与部署](./docs/zh-CN/deployment.md) |
| 安装后的首次配置与实盘建议截图 | [快速开始](./docs/zh-CN/quick-start.md) |
| Polymarket 0.6% 交易手续费及费用边界 | [交易手续费说明](./docs/zh-CN/fees.md) |
| 各市场策略公开说明入口 | [策略说明中心](./docs/zh-CN/strategies.md) |
| 用户常见问题：产品、安装、费用、运行、研究与风险 | [常见问题 FAQ](./docs/zh-CN/faq.md) |
| 运行监控、故障处理和账户安全 | [运行维护与安全](./docs/zh-CN/operations-security.md) |
| 所有历史研究报告 | [报告中心](./reports/REPORTS.md) |

完整索引：[文档中心](./docs/zh-CN/README.md) · [版本发布记录](https://github.com/naka2027/polymarket-bot/releases)

## 🤝 赞助与策略定制开发

### 赞助项目

如果本项目对你有所帮助，可以通过链上赞助支持项目持续维护。

**EVM 赞助地址**

`0x87ee75a85fa4266fd3dc83cbeda11588badbe892`

### 策略定制开发

支持策略定制开发。你提供想法，我来帮你落地！

联系：[Telegram @polymarket_b](https://t.me/polymarket_b)

## ⚠️ 风险、安全与使用条款

自动交易和历史回放不保证收益，可能发生部分或全部资金损失。请自行确认平台服务地区、适用法律、交易费用与账户安全要求；本项目与 Polymarket、OKX 官方均无隶属或背书关系。软件不应用于绕过地域限制。

本仓库主要提供公开文档、部署与迁移脚本及正式安装包下载入口，**不包含完整专有策略源码**。权利保留与使用边界见根目录 [`LICENSE`](./LICENSE)；运行中涉及私钥、API Key 和订单状态，请阅读 [安全说明](./docs/zh-CN/operations-security.md)。

问题反馈：[GitHub Issues](https://github.com/naka2027/polymarket-bot/issues) · [Telegram @polymarket_b](https://t.me/polymarket_b)（安装与技术支持）。请勿公开私钥、API Key、Token、密码或未脱敏日志。
