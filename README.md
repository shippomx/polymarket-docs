# Polymarket 开发者入门指南

> 从全景到细节——帮助技术开发者快速建立 Polymarket 完整技术认知

本文档面向已有 Web3/区块链基础的开发者，旨在用一篇文章帮你建立 Polymarket 的技术全貌，然后指引到各子文档深入。

### 如何使用本指南

| 读者背景 | 推荐路径 |
| --- | --- |
| **想几分钟内跑一笔下单** | 直接看 [快速入门](quickstart.md)，遇到概念疑问回查本文档对应章节 |
| **第一次接入，需要铺环境** | [§6.1 环境准备](#环境准备) → [§3.4 订单生命周期](#34-订单生命周期) → [场景 2 程序化下单](#场景-2程序化下单) |
| **系统建立认知** | 按目录从 §1 读到 §7；§3.6 可按需跳过（仅索引器/数据分析需要） |
| **做市 / 量化策略** | §3.2 → §3.3 → §3.4 → [场景 3 做市](#场景-3做市) → [场景 4 监听实时数据](#场景-4监听实时数据) |
| **结算 / 赎回** | §3.5 → [场景 5 理解结算流程](#场景-5理解结算流程) |
| **充值 / 提现** | [场景 6 充值与提现](#场景-6充值与提现)（含三类地址辨析） |

---

## 目录

- [1. Polymarket 是什么](#1-polymarket-是什么)
- [2. 技术架构全景](#2-技术架构全景)
- [3. 核心概念详解](#3-核心概念详解)
  - [3.1 市场与事件](#31-市场与事件)
  - [3.2 代币与持仓](#32-代币与持仓)
  - [3.3 价格与订单簿](#33-价格与订单簿)
  - [3.4 订单生命周期](#34-订单生命周期)
  - [3.5 判定](#35-判定)
  - [3.6 链上合约事件与数据解析（进阶）](#36-链上合约事件与数据解析进阶)
- [4. API 体系](#4-api-体系)
- [5. 实时数据流](#5-实时数据流)
- [6. 开发者工具链](#6-开发者工具链)
  - [6.1 环境准备](#环境准备)
  - [6.2 官方 SDK](#官方-sdk)
  - [6.3 核心合约地址](#核心合约地址polygon-主网)
- [7. 开发者场景指南](#7-开发者场景指南)
  - [场景 1：读取市场数据](#场景-1读取市场数据)
  - [场景 2：程序化下单](#场景-2程序化下单)
  - [场景 3：做市](#场景-3做市)
  - [场景 4：监听实时数据](#场景-4监听实时数据)
  - [场景 5：理解结算流程](#场景-5理解结算流程)
  - [场景 6：充值与提现](#场景-6充值与提现)
- [附录：常见坑与易错点](#附录常见坑与易错点)
  - A. [地址与签名](#a-地址与签名最高频)
  - B. [订单与撮合](#b-订单与撮合)
  - C. [Token ID 与数值精度](#c-token-id-与数值精度)
  - D. [资金流转与结算](#d-资金流转与结算)
  - E. [API 使用](#e-api-使用)
  - F. [环境、合规与账户](#f-环境合规与账户)
- [附录：常用资源](#附录常用资源)

---

## 1. Polymarket 是什么

Polymarket 是全球最大的预测市场平台。用户可以就现实世界事件的结果进行交易——价格直接反映市场对事件发生概率的集体判断。

与传统博彩平台的根本区别：

| 特性 | Polymarket | 传统博彩 |
| --- | --- | --- |
| 交易模式 | 点对点（P2P），用户之间直接交易 | 与庄家对赌 |
| 资金托管 | 非托管，资金由用户私钥控制 | 平台托管 |
| 结算方式 | 链上智能合约自动结算 | 平台中心化结算 |
| 透明度 | 所有交易、持仓可链上验证 | 黑盒 |
| 价格形成 | CLOB 订单簿供需驱动 | 庄家定价 |

**技术栈一句话概括**：Polymarket 构建在 **Polygon** 链上（Chain ID 137），使用 **USDC.e**（Polygon 上桥接版 USDC）作为抵押品，通过 **Gnosis Conditional Token Framework（CTF，ERC1155）** 表示结果代币，以**混合链下撮合 + 链上结算的 CLOB（Central Limit Order Book）** 进行交易，并由 **UMA Optimistic Oracle** 完成去中心化判定。

> 深入阅读：[Polymarket 101](polymarket-101.md)

---

## 2. 技术架构全景

```
┌─────────────────────────────────────────────────────────────────┐
│                        开发者 / 应用层                            │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌───────────────┐  │
│  │ REST API │  │WebSocket │  │ TS/Py SDK │  │ Builder 应用   │  │
│  └────┬─────┘  └────┬─────┘  └─────┬─────┘  └──────┬────────┘  │
│       │              │              │               │           │
├───────┼──────────────┼──────────────┼───────────────┼───────────┤
│       ▼              ▼              ▼               ▼           │
│                  Polymarket 服务层                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐    │
│  │ Gamma API│  │ Data API │  │ CLOB API │  │ Bridge API   │    │
│  │ 市场发现  │  │ 持仓分析  │  │ 订单交易  │  │ 充值提现     │    │
│  └──────────┘  └──────────┘  └────┬─────┘  └──────────────┘    │
│                                    │                             │
├────────────────────────────────────┼─────────────────────────────┤
│                                    ▼                             │
│                     Polygon 区块链（Chain ID: 137）               │
│  ┌────────────┐  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ USDC.e     │  │ CTF (ERC1155)│  │ Exchange 合约            │ │
│  │ 抵押代币    │  │ 结果代币存储  │  │ 标准 + Neg Risk 撮合结算 │ │
│  └────────────┘  └──────────────┘  └──────────────────────────┘ │
│  ┌────────────────────┐  ┌─────────────────────────────────────┐│
│  │ Neg Risk Adapter   │  │ UMA Optimistic Oracle (判定)        ││
│  │ 多结果 No→Yes 转换  │  │ 提议 → 质疑 → 投票 → 判定           ││
│  └────────────────────┘  └─────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

### 四大组件

| 组件 | 职责 | 关键合约/服务 |
| --- | --- | --- |
| **CLOB（中央限价订单簿）** | 链下撮合订单，链上原子结算。所有订单均为 EIP-712 签名消息 | CTF Exchange、Neg Risk CTF Exchange |
| **CTF（Conditional Token Framework）** | 存储 ERC1155 结果代币，支持拆分（split）、合并（merge）、兑换（redeem） | CTF 合约 `0x4D97...6045` |
| **Exchange** | 验证双方签名、原子转移代币与 USDC.e | 标准 `0x4bFb...982E`、Neg Risk `0xC5d5...f80a` |
| **UMA Oracle** | 去中心化判定——任何人可提议结果，2 小时质疑期，争议时 UMA 代币持有者投票 | UmaCtfAdapter、UMA Optimistic Oracle |

### Neg Risk Exchange 调用链

多结果市场的撮合路径比标准市场多两层：

```
Operator → Neg Risk Fee Module → Neg Risk CTF Exchange → Neg Risk Adapter → CTF 合约
```

- **Fee Module** 负责手续费计算
- **Neg Risk Adapter** 负责 USDC.e ↔ WCOL 包装、以及 CTF 代币在"No → 多 Yes"转换时的中间铸造/赎回

所有关联合约地址见 [§6 核心合约地址](#核心合约地址polygon-主网)。

### 数据流概览

```
用户签名订单 ──→ CLOB 撮合引擎 ──→ 匹配成功 ──→ Exchange 合约链上结算
                    │                                    │
                    ├─ 挂单等待                           ├─ MATCHED → MINED → CONFIRMED
                    └─ 拒绝（余额/授权/签名无效）            └─ 代币原子转移完成
```

> 深入阅读：[交易概述](trading/overview.md) · [合约地址](resources/contract-addresses.md)

---

## 3. 核心概念详解

### 3.1 市场与事件

#### 基本关系

**市场（Market）** 是最基本的可交易单元，每个市场代表一个 Yes/No 二元结果。

**事件（Event）** 是市场的容器，一个事件可包含一个或多个市场。

```
单市场事件：
  事件：比特币能否在 2026 年 12 月前达到 $150,000？
  └── 市场：比特币能否达到 $150,000？（Yes/No）     ← 事件与市场等价

多市场事件：
  事件：谁将赢得 2024 年美国总统大选？
  ├── 市场：Trump？（Yes/No）     ← 各有独立的 Token IDs
  ├── 市场：Harris？（Yes/No）
  └── 市场：其他？（Yes/No）
```

#### 市场标识符

每个市场有三个关键标识符，它们在不同场景中使用：

| 标识符 | 说明 | 使用场景 |
| --- | --- | --- |
| Condition ID | CTF 合约中的唯一标识符 | WebSocket User 频道订阅、查询持仓 |
| Question ID | 判定用的市场问题哈希 | UMA 判定流程 |
| Token IDs | ERC1155 代币 ID（Yes 和 No 各一个） | CLOB 下单、WebSocket Market 频道订阅 |

Condition ID 是**市场级别**的标识——一个市场对应一个 Condition ID，但对应**两个** Token ID（Yes 和 No）。这是 WebSocket 频道订阅时的关键区别：Market 频道用 Token ID，User 频道用 Condition ID。

#### 发现市场

每个市场和事件都有一个唯一的 **slug**，出现在 Polymarket 的 URL 中：

```
https://polymarket.com/event/fed-decision-in-october
                              └── slug: fed-decision-in-october
```

三种查询策略：

```bash
# 按 slug 精确查询
curl "https://gamma-api.polymarket.com/events?slug=fed-decision-in-october"

# 按标签分类筛选
curl "https://gamma-api.polymarket.com/events?tag_id=100381&active=true&closed=false"

# 拉取所有活跃事件（配合分页）
curl "https://gamma-api.polymarket.com/events?active=true&closed=false&order=volume_24hr&limit=100"
```

只有当市场对象的 `enableOrderBook` 为 `true` 时，市场才可以通过 CLOB 交易。部分市场可能存在于链上但不支持订单簿交易。

#### 体育市场

体育市场有特殊行为：未成交的限价单会在比赛官方开赛时间自动取消，清空订单簿。但比赛时间可能变动——如果提前开赛，订单可能来不及清除。临近开赛时务必关注你的挂单。

#### Negative Risk 市场

标准多市场事件中，每个市场是独立的。**Negative Risk** 机制将同一事件内所有结果的持仓关联起来——例如在「Trump / Harris / 其他」三选一事件中，持有 1 份「其他」的 No 可通过 Neg Risk Adapter 转换为「Trump 1 Yes + Harris 1 Yes」。看空某一个结果在经济上等价于看多所有其他结果，实现资金高效利用。

**识别方法**：Gamma API 在事件和市场对象上提供 `negRisk` 布尔字段。下单时必须在订单选项中设置 `negRisk: true`，否则签名验证失败。可通过 SDK 动态查询：

```typescript
// TypeScript SDK
const isNegRisk = await client.getNegRisk(tokenID);
// 下单时传入
await client.createAndPostOrder(
  { tokenID, price: 0.50, size: 10, side: Side.BUY },
  { tickSize: "0.01", negRisk: isNegRisk },
  OrderType.GTC,
);
```

```python
# Python SDK
is_neg_risk = client.get_neg_risk(token_id)
```

**增强型 Negative Risk**：标准 neg risk 要求创建时确定所有结果。增强型支持「占位结果」和「显式其他」，允许后续新增结果（如新候选人加入竞选）。当 `enableNegRisk` 和 `negRiskAugmented` 同时为 `true` 时，表示增强型 neg risk。只交易已命名的结果，占位结果在被命名前应忽略。

> 深入阅读：[市场与事件](concepts/markets-events.md) · [Negative Risk](advanced/neg-risk.md) · [获取市场](market-data/fetching-markets.md)

---

### 3.2 代币与持仓

#### Conditional Token Framework（CTF）

Polymarket 上所有结果代币基于 [Gnosis Conditional Token Framework](https://github.com/gnosis/conditional-tokens-contracts/)，是 Polygon 上的 ERC1155 资产。每个二元市场有且仅有两种代币：

| 代币 | 判定后可兑换 | 条件 |
| --- | --- | --- |
| Yes | $1.00 USDC.e | 事件发生 |
| No | $1.00 USDC.e | 事件未发生 |

代币始终有完全的资金支撑：每对已发行的 Yes/No 代币对应恰好 $1 USDC.e 锁定在 CTF 合约中。

#### 四大代币操作

| 操作 | 输入 | 输出 | 适用场景 | 合约方法 |
| --- | --- | --- | --- | --- |
| **拆分（Split）** | $1 USDC.e | 1 Yes + 1 No | 做市、创建库存 | `splitPosition()` |
| **交易（Trade）** | USDC.e 或代币 | 代币或 USDC.e | 绝大多数用户的方式 | CLOB API |
| **合并（Merge）** | 1 Yes + 1 No | $1 USDC.e | 不通过订单簿退出持仓 | `mergePositions()` |
| **兑换（Redeem）** | 获胜代币 | $1 USDC.e | 市场判定后赎回 | `redeemPositions()` |

#### 代币从哪来？——铸造机制与价格形成

Polymarket **不是 AMM 模式**，没有预铸代币，也没有 LP 池。新市场创建后订单簿为空。代币只通过 `splitPosition` 产生，触发方式有两种，底层机制相同，区别仅在于谁出钱、谁触发、代币给谁：

- **方式 1：手动拆分** — 你自己调用 `splitPosition()`，出 $1 USDC.e，同时拿到 1 Yes + 1 No，可在订单簿上卖掉一边或双边挂单做市
- **方式 2：订单簿互补匹配** — CLOB 发现 Yes 买单和 No 买单价格合计 = $1 时，合并资金自动触发 split，各买方按方向各拿一边

| 对比项 | 手动拆分 | 订单簿匹配 |
| --- | --- | --- |
| 谁出钱 | 你一个人出 $1 | 两个买方各出一部分，合计 $1 |
| 谁触发 | 你自己调用合约 | CLOB 撮合引擎自动触发 |
| 代币去向 | 你同时拿到 Yes + No | 各买方拿到自己想买的那一边 |
| 典型场景 | 做市商创建库存 | 普通用户在订单簿上交易 |

#### 新市场的完整生命周期

```
阶段 1：市场创建
  订单簿为空，没有任何代币

阶段 2：代币诞生（互补匹配）
  Alice：$0.60 买 Yes ──┐
                         ├─ $0.60 + $0.40 = $1 → CTF split → 铸造 1 Yes + 1 No
  Bob：  $0.40 买 No  ──┘

阶段 3：二级市场交易
  Alice 持有 Yes，挂卖单 @$0.75
  Charlie 用 $0.75 USDC.e 直接买入 Alice 的 Yes
  → 不产生新代币，已有代币在用户间转手

阶段 4：做市商介入
  做市商 split $10,000 USDC.e → 10,000 Yes + 10,000 No
  同时在订单簿两侧挂买卖单，提供深度流动性

阶段 5：判定
  事件发生 → Yes 获胜 → 持有 Yes 的人调用 redeemPositions 兑换 $1/个
```

#### MINT 撮合真实交易示例（进阶）

> 以下为进阶内容，首次阅读可跳过。

一笔真实的 MINT 撮合交易（[Polygonscan](https://polygonscan.com/tx/0xc293c5915958d0dc96b4c7ee7e918074c2a47e755a8bf2c4f4535943ea3bb928)）：Taker 以 **99.6 分** BUY Token X（支付 $63.17），Maker 以 **0.4 分** BUY Token Y（支付 $0.25），两价合计 $1，系统通过 Neg Risk Adapter 将 $63.42 USDC.e 包装并经 CTF Split 铸造 63,423,500 对代币，分别分发给 Taker 和 Maker。

> 在 Polygonscan 打开上述交易后，点击 **Logs** 标签，重点关注三个事件：两条 `OrderFilled`（双方订单各自的成交）、一条 `OrdersMatched`（撮合汇总）、一条 `PositionSplit`（CTF 铸造代币对）。事件字段的含义见 [§3.6](#36-链上合约事件与数据解析进阶)。

MINT 机制的核心价值：**无需直接卖方**，只需匹配对立面的两个 BUY 单即可完成撮合，显著提升市场流动性。

#### 价格什么时候变化？

Yes/No 代币的价格完全由**订单簿上的买卖挂单**决定（供需关系），与 split/merge 操作无关：

| 触发事件 | 价格影响 |
| --- | --- |
| 新限价单挂出 | 最优买/卖价可能变化 |
| 订单被撮合成交 | 最近成交价更新 |
| 大额订单吃穿订单簿深度 | 价格显著移动 |
| 挂单被取消 | 流动性减少，价差扩大 |
| 新信息出现（如选举民调变化） | 交易者调整报价，价格快速变动 |

有一个始终成立的恒等关系：**Yes 价格 + No 价格 ≈ $1.00**。这是因为 1 Yes + 1 No 随时可以 merge 回 $1 USDC.e，任何偏离都会被套利者纠正：

- **Yes + No > $1** → 套利者 split USDC.e，分别卖出 Yes 和 No，赚取差价
- **Yes + No < $1** → 套利者分别买入 Yes 和 No，merge 回 USDC.e，赚取差价

#### Position ID（Token ID）的计算（进阶）

> 以下为进阶内容。实际开发中通常通过 Gamma API 直接获取 Token ID，无需手动计算。

每个结果代币有一个唯一的 position ID，通过三步链上计算得出：

```
1. conditionId = getConditionId(oracle, questionId, outcomeSlotCount)
         │
         │  oracle = UMA CTF Adapter 地址
         │  questionId = UMA ancillary data 的哈希
         │  outcomeSlotCount = 2（二元市场）
         ▼
2. collectionId = getCollectionId(parentCollectionId, conditionId, indexSet)
         │
         │  parentCollectionId = bytes32(0)（顶级仓位）
         │  indexSet = 0b01(1) 表示 Yes，0b10(2) 表示 No
         ▼
3. positionId = getPositionId(collateralToken, collectionId)
         │
         │  collateralToken = USDC.e 地址
         ▼
   最终的 Token ID（用于 CLOB 下单和 WebSocket 订阅）
```

实际开发中无需手动计算——通过 Gamma API 的 `GET /markets` 或 `GET /events` 返回的 `tokens` 数组即可获取。手动计算仅在直接智能合约交互时需要。

#### 标准市场 vs Neg Risk 市场的 CTF 配置

| 特性 | 标准市场 | Neg Risk 市场 |
| --- | --- | --- |
| CTF 合约 | ConditionalTokens | ConditionalTokens |
| Exchange 合约 | CTF Exchange `0x4bFb...982E` | Neg Risk CTF Exchange `0xC5d5...f80a` |
| 多结果 | 各市场独立 | 通过 Neg Risk Adapter 转换关联 |
| `negRisk` 标志 | `false` | `true` |
| 额外操作 | — | No → 多个 Yes 转换 |

#### 持仓价值与盈亏

```
持仓价值 = 代币数量 × 当前市场价格
```

**盈亏示例**（以 $0.40 买入 100 个 Yes 代币，成本 $40）：

| 场景 | 结果 | 回报 | 盈亏 |
| --- | --- | --- | --- |
| 事件发生 | Yes 获胜 | $100（$1 × 100） | +$60（+150%） |
| 事件未发生 | No 获胜 | $0 | -$40（-100%） |
| 判定前以 $0.70 卖出 | 提前退出 | $70 | +$30（+75%） |

#### 持仓奖励

Polymarket 对符合条件市场的持仓支付年化奖励（浮动利率，以[官方公布](https://polymarket.com)为准）。系统每小时随机采样一次持仓价值，奖励按天发放。Polymarket 保留随时调整利率的权利。

> 深入阅读：[持仓与代币](concepts/positions-tokens.md) · [CTF 操作](trading/ctf/overview.md) · [拆分](trading/ctf/split.md) · [合并](trading/ctf/merge.md) · [兑换](trading/ctf/redeem.md)

---

### 3.3 价格与订单簿

#### 价格即概率

每个份额价格在 `$0.00` 到 `$1.00` 之间，直接代表市场对该结果发生概率的判断。

| 价格 | 隐含概率 |
| --- | --- |
| $0.25 | 25% |
| $0.50 | 50% |
| $0.75 | 75% |

#### 显示价格规则

平台显示的价格是买卖价差的**中间价**。但如果价差超过 $0.10，则显示**最近成交价**。

```
最优买价 $0.34 ─── 价差 $0.06 ─── 最优卖价 $0.40
                显示价格 = 中间价 $0.37（概率 37%）
```

你不一定能以显示价格成交——买入时支付卖价（$0.40），卖出时获得买价（$0.34）。

#### 常用价格查询端点

| 接口 | 用途 | SDK 方法 |
| --- | --- | --- |
| `GET /midpoint?token_id=...` | 中间价 | `getMidpoint(tokenID)` |
| `GET /price?token_id=...&side=buy\|sell` | 指定方向最优价 | `getPrice(tokenID, side)` |
| `GET /spread?token_id=...` | 当前价差 | `getSpread(tokenID)` |
| `GET /last-trade-price?token_id=...` | 最近一笔成交价 | `getLastTradePrice(tokenID)` |
| `GET /book?token_id=...` | 完整订单簿快照（含 `hash`） | `getOrderBook(tokenID)` |

**批量版本**：`POST /midpoints`、`POST /prices`、`POST /spreads`、`POST /books` 一次最多 500 个 token ID，回执 token 延迟可达 2 秒。

#### 订单簿结构

订单簿是某一市场中所有未成交买单和卖单的列表：

| 侧 | 说明 |
| --- | --- |
| **买单（Bid）** | 交易者愿意支付的最高价格 |
| **卖单（Ask）** | 交易者愿意接受的最低价格 |

**价差** = 最低卖价 - 最高买价。价差越小，流动性越好。大额交易前请查看订单簿深度，大笔订单可能显著影响价格。

#### 最小价格变动单位（Tick Size）

不同市场有不同的价格精度要求，订单价格必须符合市场的 tick size，否则被拒绝：

| Tick Size | 价格精度 | 示例 |
| --- | --- | --- |
| `0.1` | 1 位小数 | 0.1, 0.2, 0.5 |
| `0.01` | 2 位小数 | 0.01, 0.50, 0.99 |
| `0.001` | 3 位小数 | 0.001, 0.500, 0.999 |
| `0.0001` | 4 位小数 | 0.0001, 0.5000, 0.9999 |

```typescript
const tickSize = await client.getTickSize(tokenID);
// 返回: "0.1" | "0.01" | "0.001" | "0.0001"
```

#### 价格发现机制

新市场没有初始价格。第一个价格通过**互补匹配**产生——当两个方向的 BUY 订单价格合计 = $1.00 时，系统自动触发 CTF split 铸造代币对并分发给各买方（详见 [3.2 节"订单簿互补匹配"](#代币从哪来铸造机制与价格形成)）。匹配后市场有了初始价格，后续交易基于此价格继续发现。

> 深入阅读：[价格与订单簿](concepts/prices-orderbook.md) · [订单簿 API](trading/orderbook.md)

---

### 3.4 订单生命周期

#### 完整流程

**创建订单对象** → **EIP-712 签名**（授权 Exchange 合约） → **提交 CLOB**（验证签名/余额/授权/tick size） → 可成交则立即撮合并链上结算，不可成交则挂单等待直到成交/取消/过期。

#### 链上订单数据结构

所有订单在链上以 EIP-712 结构化消息存储。Exchange 合约的 `Order` 结构体关键字段：

```solidity
struct Order {
    uint256 salt; address maker; address signer; address taker;
    uint256 tokenId; uint256 makerAmount; uint256 takerAmount;
    uint256 expiration; uint256 nonce; uint256 feeRateBps;
    Side side;                       // BUY(0) | SELL(1)
    SignatureType signatureType;     // EOA | POLY_PROXY | POLY_GNOSIS_SAFE
    bytes signature;
}
```

撮合类型由 taker/maker 的 `side` 组合决定：

| Taker | Maker | MatchType | 行为 |
| --- | --- | --- | --- |
| BUY | SELL | `COMPLEMENTARY` | 直接交换资产 |
| BUY | BUY | `MINT` | 合并资金铸造代币对 |
| SELL | SELL | `MERGE` | 合并代币赎回 USDC |

#### 订单类型详解

| 类型 | 行为 | 适用场景 | 类别 |
| --- | --- | --- | --- |
| **GTC** | Good Till Cancelled — 挂单直到成交或取消 | 标准限价单 | 限价 |
| **GTD** | Good Till Date — 到指定时间自动过期 | 有时效的订单 | 限价 |
| **FOK** | Fill Or Kill — 全部成交或立即取消 | 要求全额成交 | 市价 |
| **FAK** | Fill And Kill — 成交可成交的部分，取消剩余 | 接受部分成交 | 市价 |

GTD 过期时间有最短 1 分钟（60 秒）的安全阈值——设定的过期时间必须至少在当前时间 60 秒之后，小于该阈值的订单会被拒绝。例如：希望订单存活 30 秒，仍需设置 `expiration = now + 60s`（取最低阈值）；希望存活 90 秒，设置 `expiration = now + 90s`。

#### Post-Only 订单

Post-Only 订单只会作为挂单存在，不会在进入时立即匹配。如果会穿越价差（即可立即成交），则被拒绝而非执行。这保证你始终是 Maker。

- 只能与 GTC / GTD 组合，不能与 FOK / FAK 组合
- 适合做市策略，确保零费用

#### 订单状态

| 状态 | 说明 |
| --- | --- |
| `live` | 订单挂在订单簿上等待对手方 |
| `matched` | 订单立即与挂单撮合成交 |
| `delayed` | 可成交订单进入 3 秒撮合延迟（**仅体育市场**） |
| `unmatched` | 延迟期结束后未成交，放入订单簿（仅体育市场） |

非体育市场订单直接在 `live` 与 `matched` 之间流转，无 `delayed` / `unmatched` 中间态。

#### 交易状态流转

订单撮合后产生交易（Trade），状态流转：`MATCHED → MINED → CONFIRMED`（成功终态），失败或区块重组时进入 `RETRYING` 重试，最终到达 `CONFIRMED` 或 `FAILED`（失败终态）。

| 状态 | 终态？ | 说明 |
| --- | --- | --- |
| `MATCHED` | 否 | 已撮合，发送至执行器进行链上提交 |
| `MINED` | 否 | 交易已被区块链打包，但未达最终性 |
| `CONFIRMED` | 是 | 达到强概率最终性，执行成功 |
| `RETRYING` | 否 | 交易失败（回滚或重组），运营方正在重试 |
| `FAILED` | 是 | 交易永久失败，不再重试 |

#### Maker 与 Taker

| 角色 | 说明 | 触发条件 | 费用 |
| --- | --- | --- | --- |
| **Maker** | 为订单簿提供流动性 | 你的订单挂单后被其他订单成交 | **零费用** |
| **Taker** | 从订单簿获取流动性 | 你的订单立即与挂单成交 | 支付费用 |

价格改善始终有利于 Taker：如果你挂买单出价 $0.55，与挂卖单价格 $0.52 成交，你实际支付 $0.52。

#### 费用结构

费用公式：

```
fee = C × feeRate × p × (1 - p)
```

- `C` = 交易份额数量，`p` = 份额价格
- 费用在 50% 概率时达到峰值，向两端对称递减
- **Maker 不收取任何费用**，只有 Taker 支付

各市场类别费率：

| 类别 | Taker Fee Rate | Maker 返利比例 |
| --- | --- | --- |
| 加密货币 | 0.072 | 20% |
| 体育 | 0.03 | 25% |
| 金融 / 政治 / 科技 | 0.04 | 25% |
| 经济 / 文化 / 天气 | 0.05 | 25% |
| 地缘政治 | **0**（零费用） | — |

启用费用的市场在市场对象上有 `feesEnabled: true`。SDK 自动获取费率并包含在签名中，无需额外操作。如果直接调用 REST API，需手动在订单载荷中包含 `feeRateBps` 字段。

#### 下单前提条件

| 要求 | 说明 |
| --- | --- |
| **余额** | 买入需 USDC.e，卖出需结果代币（在 funder 地址中） |
| **授权（Allowance）** | 已授权 Exchange 合约使用你的资产（`setApprovalForAll`） |
| **API 凭证** | 有效的 L2 API 密钥 |
| **Tick Size** | 价格必须符合市场的最小价格变动单位 |

最大可下单规模受可用余额限制：

$$
\text{maxOrderSize} = \text{balance} - \sum(\text{openOrderSize} - \text{filledAmount})
$$

#### 查询余额与授权

下单前可通过 CLOB API 查询 funder 地址当前的 USDC.e 余额和 Exchange 授权额度，避免因授权不足导致订单被拒：

```bash
# USDC.e 余额 + 对 Exchange 的 ERC-20 allowance
GET /balance-allowance?asset_type=COLLATERAL

# 某个结果代币余额 + ERC-1155 授权状态
GET /balance-allowance?asset_type=CONDITIONAL&token_id=<tokenId>
```

返回示例：

```json
{ "balance": "1250000000", "allowance": "115792089237316195423570985..." }
```

数值按 **USDC.e 6 位精度**（`10^6`），`allowance` 通常是 `uint256.MAX` 表示已完全授权。授权不足时需调用 ERC-20 的 `approve` 或 ERC-1155 的 `setApprovalForAll`——SDK 提供 `updateBalanceAllowance()` 便捷方法。

> Neg Risk 市场需额外授权 Neg Risk CTF Exchange 和 Neg Risk Adapter；标准市场与 Neg Risk 市场**不共享授权**。

#### REST 心跳机制（订单保活）

> Polymarket 有**两类互不相关**的心跳，极易混淆：

| 心跳 | 作用层 | 周期 | 失败后果 | 所在章节 |
| --- | --- | --- | --- | --- |
| **CLOB REST 心跳** | 应用层（订单会话） | 每 ≤5 秒 POST `/heartbeat` | 所有未成交订单被取消 | 本节（§3.4） |
| **WebSocket 连接心跳** | 传输层（保活长连接） | Market/User：客户端每 10s `PING`；Sports：10s 内回 `pong` | 连接断开（订单不受影响） | [§5](#5-实时数据流) |

CLOB 提供心跳端点维护会话存活。如果 10 秒内（最多 5 秒缓冲）未收到有效心跳，**你的所有未成交订单将被取消**。

```typescript
let heartbeatId = "";
setInterval(async () => {
  const resp = await client.postHeartbeat(heartbeatId);
  heartbeatId = resp.heartbeat_id;
}, 5000);
```

每次请求包含最新的 `heartbeat_id`，首次请求使用空字符串。如果发送无效 ID，服务器返回 `400` 并附带正确的 ID。

#### 取消订单

两种取消方式：

- **通过 API** — 调用 CLOB API 取消（即时生效，推荐）
- **链上取消** — 直接在 Exchange 合约上取消（API 不可用时的备选方案）

已部分成交的部分无法取消——只能取消未成交的剩余部分。

#### 常见错误码

| 错误 | 说明 |
| --- | --- |
| `INVALID_ORDER_MIN_TICK_SIZE` | 价格不符合市场的最小价格变动单位 |
| `INVALID_ORDER_NOT_ENOUGH_BALANCE` | 余额或授权额度不足 |
| `INVALID_ORDER_DUPLICATED` | 相同订单已经提交过 |
| `INVALID_POST_ONLY_ORDER` | Post-Only 订单会穿越价差 |
| `FOK_ORDER_NOT_FILLED_ERROR` | FOK 订单无法全额成交 |
| `MARKET_NOT_READY` | 市场尚未接受订单 |

> 深入阅读：[订单生命周期](concepts/order-lifecycle.md) · [订单详解](trading/orders/overview.md) · [创建订单](trading/orders/create.md) · [取消订单](trading/orders/cancel.md) · [费用](trading/fees.md) · [错误码](resources/error-codes.md)

---

### 3.5 判定

#### 判定规则

每个市场都有预设的判定规则，规定了：

- **判定来源** — 结果的认定依据（如官方公告、特定网站）
- **截止日期** — 市场可以进行判定的时间
- **边界情况** — 模糊情况的处理方式

市场标题描述了问题，但**规则才决定如何判定**。交易前务必阅读判定规则。

#### UMA Optimistic Oracle 流程

市场判定由 **UMA Optimistic Oracle** 完成，采用「乐观验证」机制——假设提议正确，除非有人提出争议。提议者提交结果时需缴纳约 $750 USDC.e 保证金，进入 **2 小时质疑期**；无争议则接受，若被质疑则由对方缴纳等额保证金进入二次提议，若再次争议则升级到 **UMA DVM 投票**（24–48h 辩论期 + ~48h 投票）。

| 路径 | 流程 | 总时长 |
| --- | --- | --- |
| 无争议 | 提议 → 质疑期 → 判定 | ~2 小时 |
| 一次争议 | 提议 → 争议 → 二次提议 → 判定 | ~4 小时 |
| 两次争议 | 提议 → 争议 → 二次提议 → 再争议 → DVM 投票 | 4-6 天 |

#### 争议结果与保证金分配

| 投票结果 | 处理方式 | 保证金分配 |
| --- | --- | --- |
| 提议者胜出 | 接受原始提议 | 提议者取回保证金 + 争议方保证金的一半 |
| 争议方胜出 | 提议被否决，需新提议 | 争议方取回保证金 + 提议者保证金的一半 |
| 为时过早 | 事件尚未结束 | 争议方取回保证金 + 提议者保证金的一半 |
| 未知/50-50（罕见） | 两个结果均不适用 | 按 50/50 判定——每个代币可兑换 $0.50 |

#### 判定之后

- **交易停止** — 该市场的代币不再可买卖
- **获胜代币可兑换** — 调用 `redeemPositions()` 将获胜代币按每个 $1.00 兑换为 USDC.e
- **失败代币归零** — 价值 $0.00，但仍留在钱包中（可忽略）

```
100 个获胜代币 → $100 USDC.e（通过 CTF 合约的 redeemPositions）
```

#### 补充说明（Clarifications）

少数情况下，交易开始后出现未预见的情况，Polymarket 可能发布「补充说明」：

- 不能改变问题的根本意图
- 通过公告板合约在链上发布
- UMA 投票者在处理争议时应参考这些说明
- 如需请求补充说明，在 [Polymarket Discord](https://discord.com/invite/polymarket) 的 `#market-review` 频道提出

#### 判定相关合约

| 合约 | 地址 |
| --- | --- |
| UmaCtfAdapter v3.0 | `0x157Ce2d672854c848c9b79C49a8Cc6cc89176a49` |
| UmaCtfAdapter v2.0 | `0x6A9D222616C90FcA5754cd1333cFD9b7fb6a4F74` |
| UMA Optimistic Oracle | `0xCB1822859cEF82Cd2Eb4E6276C7916e692995130` |

#### 相关资源

- [UMA Oracle 门户](https://oracle.uma.xyz/) — 查看并参与提议
- [UMA 文档](https://docs.uma.xyz/) — Optimistic Oracle 详解
- [Polymarket Discord](https://discord.com/invite/polymarket) — 讨论判定与请求补充说明
- [UmaCtfAdapter 源代码](https://github.com/Polymarket/uma-ctf-adapter)

> 深入阅读：[判定](concepts/resolution.md) · [兑换代币](trading/ctf/redeem.md)

---

### 3.6 链上合约事件与数据解析（进阶）

> **面向读者**：构建索引器、数据分析面板、链上监控系统的开发者。若你只用 REST/WebSocket API 做交易或读市场数据，可直接跳到 [§4 API 体系](#4-api-体系)。

本节涵盖 Exchange 合约的核心事件定义和解析要点。

#### 核心交易事件

**OrderFilled（订单成交）** — 每次订单成交时触发，是最核心的业务事件。

```solidity
event OrderFilled(
    bytes32 indexed orderHash,  // EIP-712 计算的订单唯一哈希
    address indexed maker,       // 挂单方地址
    address indexed taker,       // 吃单方地址
    uint256 makerAssetId,        // maker 提供的资产 Token ID（0 = USDC 抵押品）
    uint256 takerAssetId,        // taker 提供的资产 Token ID（0 = USDC 抵押品）
    uint256 makerAmountFilled,   // maker 侧实际成交数量
    uint256 takerAmountFilled,   // taker 侧实际成交数量
    uint256 fee                  // 本次交易收取的手续费
);
```

触发场景（3 种）：
1. **`_fillOrder`**（普通填充）：`msg.sender` 作为 taker 直接与 maker 的订单成交
2. **`_matchOrders`**（撮合 - taker 订单）：taker order 整体被匹配，此时 taker 地址为 Exchange 合约自身
3. **`_fillMakerOrder`**（撮合 - maker 订单）：撮合过程中每个 maker order 的独立成交

**其他 Exchange 事件**（仅列签名，完整定义见[合约源码](https://polygonscan.com/address/0xc5d563a36ae78145c45a50134d48a1215220f80a#code)）：

| 事件 | 触发场景 | 关键参数 |
| --- | --- | --- |
| `OrdersMatched` | 仅 `matchOrders` 中触发，紧跟 `OrderFilled` | takerOrderHash、双侧 assetId/Amount |
| `OrderCancelled` | maker 取消订单 | orderHash |
| `TokenRegistered` | 管理员注册新交易对（每次触发**两次**建立双向关系） | token0、token1、conditionId |
| `FeeCharged` | 手续费从成交中扣除 | receiver、tokenId、amount |
| `TradingPaused/Unpaused` | 管理员紧急暂停/恢复 | pauser |

#### 条件代币框架（CTF）事件

来自底层 Gnosis CTF 合约（`0x4D97DCd97eC945f40cF65F87097ACe5EA0476045`）：

| 事件 | 含义 |
| --- | --- |
| `ConditionPreparation` | 条件创建：conditionId、oracle、questionId、outcomeSlotCount |
| `ConditionResolution` | 条件裁决：记录 payoutNumerators 赔付向量 |
| `PositionSplit` | 仓位拆分 USDC → Yes/No 代币对 |
| `PositionsMerge` | 仓位合并 Yes/No 代币对 → USDC |
| `PayoutRedemption` | 判定后赎回获胜代币 → USDC |

#### 权限与工厂事件

Admin/Operator 二层权限管理（`NewAdmin`、`RemovedAdmin`、`NewOperator`、`RemovedOperator`）和代理钱包工厂地址更新（`ProxyFactoryUpdated`、`SafeFactoryUpdated`），通常仅运维监控需要关注。

#### 事件解析优先级

| 优先级 | 事件 | 解析必要性 |
|--------|------|-----------|
| **P0** | `OrderFilled` | 核心交易事件，必须解析 |
| **P0** | `OrdersMatched` | 撮合交易事件，与 OrderFilled 配合理解撮合逻辑 |
| **P1** | `OrderCancelled` | 订单生命周期管理 |
| **P1** | `TokenRegistered` | 新交易对上线 |
| **P1** | `FeeCharged` | 手续费追踪 |
| **P2** | `TradingPaused/Unpaused` | 系统运维监控 |
| **P2** | `ConditionResolution` | 预测市场结果裁决 |
| **P2** | `PositionSplit/Merge` | 仓位铸造/赎回 |
| **P3** | `PayoutRedemption` | 最终赔付 |
| **P3** | 权限管理/工厂更新事件 | 管理运维类 |

#### 解析要点

**assetId 含义**：
- `makerAssetId = 0`：资产为 USDC 抵押品（collateral），非 ERC-1155 条件代币
- `makerAssetId ≠ 0`：资产为 CTF ERC-1155 条件代币，值为 tokenId

**从 OrderFilled 计算代币价格**：

`OrderFilled` 类似 DEX 的 Swap 事件，但始终围绕 USDC.e 作为定价锚点——事件中必有一侧 assetId 为 0（USDC.e），另一侧为条件代币。价格即 USDC.e 数量与代币数量的比值：

```typescript
function calcPrice(event: OrderFilledEvent): number {
  const { makerAssetId, takerAssetId, makerAmountFilled, takerAmountFilled } = event;
  if (makerAssetId === 0n) {
    return Number(makerAmountFilled) / Number(takerAmountFilled);
  }
  return Number(takerAmountFilled) / Number(makerAmountFilled);
}
```

```python
def calc_price(event: dict) -> float:
    if event["makerAssetId"] == 0:
        return event["makerAmountFilled"] / event["takerAmountFilled"]
    return event["takerAmountFilled"] / event["makerAmountFilled"]
```

USDC.e 和条件代币均为 6 位小数精度，比值直接就是单价（范围 0~1，即市场隐含概率），无需额外 decimal 调整。

以 3.2 节的 MINT 撮合实例验证：

| 订单 | assetId=0 侧 | 计算 | 单价 |
|------|-------------|------|------|
| Maker（BUY Token Y） | `makerAssetId=0` | 253,694 / 63,423,500 | **0.004**（0.4 分） |
| Taker（BUY Token X） | `makerAssetId=0` | 63,169,806 / 63,423,500 | **0.996**（99.6 分） |

互补验证：0.004 + 0.996 = **1.00** ✓ — 代币对总价等于 $1，符合 CTF 恒等关系。

三种撮合类型下的 assetId 分布：

| 撮合类型 | Taker 的 OrderFilled | Maker 的 OrderFilled |
|---------|---------------------|---------------------|
| **COMPLEMENTARY**（BUY vs SELL） | `makerAssetId=0, takerAssetId=tokenId` | `makerAssetId=tokenId, takerAssetId=0` |
| **MINT**（BUY vs BUY） | `makerAssetId=0, takerAssetId=tokenId` | `makerAssetId=0, takerAssetId=tokenId` |
| **MERGE**（SELL vs SELL） | `makerAssetId=tokenId, takerAssetId=0` | `makerAssetId=tokenId, takerAssetId=0` |

与 DEX Swap 的关键区别：DEX 是任意代币对互换，需外部预言机或 LP 池定价；Polymarket 始终以 USDC.e 为基准，价格直接表示概率（0~1），且受 Yes + No ≈ $1 的恒等约束。

**matchOrders 事件顺序**：每个 maker order 先发出一次 `OrderFilled`，接着 taker order 发出 `OrderFilled`，最后发出一次 `OrdersMatched`。

**USDC.e 精度**：USDC.e 为 6 位小数精度，链上数值需除以 10^6 转换为美元金额（例如 `63,423,500` = $63.423500）。

> 深入阅读：[合约源码](https://polygonscan.com/address/0xc5d563a36ae78145c45a50134d48a1215220f80a#code) · [合约地址](resources/contract-addresses.md)

---

## 4. API 体系

Polymarket 由四套独立 API 组成，各自处理不同领域：

| API | Base URL | 职责 | 认证要求 |
| --- | --- | --- | --- |
| **Gamma API** | `https://gamma-api.polymarket.com` | 市场发现、事件、标签、搜索、体育 | 无需认证 |
| **Data API** | `https://data-api.polymarket.com` | 持仓、交易历史、持有者、未平仓合约 | 无需认证 |
| **CLOB API** | `https://clob.polymarket.com` | 订单簿、价格、下单/撤单 | 公开端点无需认证；交易端点需 L1+L2 |
| **Bridge API** | `https://bridge.polymarket.com` | 充值、提现（fun.xyz 代理） | 依端点而定 |

### Gamma / Data / CLOB 常用端点速查

| API | 端点 | 用途 |
| --- | --- | --- |
| Gamma | `GET /events?slug=…` / `?tag_id=…` / `?active=true` | 按 slug / 标签 / 状态查事件 |
| Gamma | `GET /events/slug/{slug}` | 单事件详情（含所有子市场） |
| Gamma | `GET /markets?condition_id=…` | 市场展示信息（描述、图片、标签） |
| Gamma | `GET /tags` · `GET /public-search?q=…` | 标签体系与全文搜索 |
| Data | `GET /positions?user=…` | 用户当前持仓（每个市场分 Yes/No 两条） |
| Data | `GET /closed-positions?user=…` | 已平仓历史（含判定后 redeem） |
| Data | `GET /trades?user=…` / `?market=…` | 成交历史（按用户或市场筛选） |
| Data | `GET /activity?user=…` | 用户活动流（下单/成交/撤单/充值） |
| Data | `GET /holders?market=…` | 市场持有者分布 |
| Data | `GET /value?user=…` | 账户净值（含未实现盈亏） |
| CLOB | `GET /markets` · `GET /markets/{conditionId}` | 市场交易参数（tick、negRisk、reward 等） |
| CLOB | `GET /book?token_id=…` · `GET /books` | 单/批订单簿快照（含 `hash`） |
| CLOB | `GET /price?token_id=…&side=BUY\|SELL` | 最优买价或卖价 |
| CLOB | `GET /midpoint?token_id=…` · `GET /midpoints` | 中间价 |
| CLOB | `GET /prices-history?market=…&interval=1h` | 历史价格（K 线） |
| CLOB | `GET /tick-size?token_id=…` · `GET /neg-risk?token_id=…` | 市场最小价格单位与 Neg Risk 标志 |
| CLOB | `GET /fee-rate?token_id=…` | 当前市场费率（bps） |
| CLOB | `GET /balance-allowance?asset_type=…` | Funder 余额与 Exchange 授权（需 L2） |

### 认证机制

CLOB 交易端点使用两级认证：

| 级别 | 方法 | 用途 |
| --- | --- | --- |
| **L1** | EIP-712 签名（私钥） | 一次性：创建或派生 API 凭证 |
| **L2** | HMAC-SHA256（API key / secret / passphrase） | 日常：下单、撤单、查询交易 |

即使使用 L2 认证，创建订单仍需私钥进行 EIP-712 订单载荷签名。L2 凭证验证请求本身，订单必须由密钥签名。

#### L2 请求所需的 5 个 HTTP Header

直接调用 REST 时（使用 SDK 则无需关心），每个需要认证的请求必须带齐：

| Header | 说明 |
| --- | --- |
| `POLY_ADDRESS` | Polygon 签名者地址（EOA） |
| `POLY_SIGNATURE` | 用 `secret` 生成的 HMAC-SHA256 签名 |
| `POLY_TIMESTAMP` | 当前 UNIX 时间戳（秒） |
| `POLY_API_KEY` | API 凭证的 `apiKey` 字段 |
| `POLY_PASSPHRASE` | API 凭证的 `passphrase` 字段 |

HMAC 签名的消息体为 `timestamp + method + requestPath + body`，参考实现见 [TS hmac.ts](https://github.com/Polymarket/clob-client/blob/main/src/signing/hmac.ts) / [Python hmac.py](https://github.com/Polymarket/py-clob-client/blob/main/py_clob_client/signing/hmac.py)。

### 签名类型

| 钱包类型 | ID | 场景 | Funder 地址 |
| --- | --- | --- | --- |
| EOA | `0` | 独立钱包，自付 gas | 你的 EOA 地址 |
| POLY_PROXY | `1` | Magic Link 登录的 Polymarket 账户 | 代理钱包地址 |
| GNOSIS_SAFE | `2` | 浏览器钱包 / 嵌入式钱包登录 | 代理钱包地址 |

> 🔑 **EOA / 代理钱包 / Bridge 充值地址是三个不同的东西**，混用会导致资金发错方向。完整辨析见 [场景 6 – 三类地址辨析](#三类地址辨析重要)。

### 速率限制

| 范围 | 突发（10s 窗口） | 持续（10min 窗口） |
| --- | --- | --- |
| 一般请求 | 15,000 req / 10s | — |
| `POST /order` | 3,500 req / 10s（≈350/秒） | 36,000 req / 10min（≈60/秒） |
| `POST /orders`（批量） | 1,000 req / 10s（≈100/秒） | 15,000 req / 10min（≈25/秒） |
| `DELETE /order` | 3,000 req / 10s（≈300/秒） | 30,000 req / 10min（≈50/秒） |
| `DELETE /orders`（批量） | 1,000 req / 10s | 15,000 req / 10min |
| `DELETE /cancel-all` | 250 req / 10s | 6,000 req / 10min |
| `DELETE /cancel-market-orders` | 1,000 req / 10s | 1,500 req / 10min |

超限返回 HTTP `429`，请实现指数退避。完整分端点限制见 [速率限制](api-reference/rate-limits.md)。

### Bridge API（充值与提现）

Bridge API（由 fun.xyz 代理）支持从 Ethereum、Solana、Bitcoin 等多链充值资产到 Polygon USDC.e，也支持反向提现。核心流程：

- **充值**：请求生成唯一充值地址 → 从源链发送资产 → 自动桥接并兑换为 USDC.e
- **提现**：指定目标链/代币/地址 → 生成配置地址 → 发送 USDC.e → 自动桥接到目标链

大额提现（>$50,000）建议拆分成多笔，以减少滑点。

### 构建者计划（Builder Program）

构建者是将用户订单路由到 Polymarket 的第三方平台。加入构建者计划可获得：

| 权益 | 说明 |
| --- | --- |
| 免 Gas 交易 | 通过 Relayer 代付所有链上操作 gas |
| 订单归因 | 订单归属到你的 Builder 账户，在排行榜上竞争奖励 |
| 收益分成 | 从路由订单中赚取手续费分成 |

### 免 Gas 交易

通过 Polymarket 的 Relayer Client，用户无需持有 POL 来支付 gas——钱包部署、授权、CTF 操作、代币转移等链上操作均由 Relayer 代付。使用免 Gas 交易需要 Builder API Keys 或 Relayer API Keys。

最小初始化示例：

```typescript
import { RelayerClient } from "@polymarket/builder-relayer-client";
import { Wallet } from "ethers"; // v5

const relayClient = new RelayerClient({
  host: "https://relayer.polymarket.com",
  signer: new Wallet(process.env.PRIVATE_KEY),
  funderAddress: "<代理钱包地址>",
  apiKey: process.env.RELAYER_API_KEY,
});

await relayClient.execute(
  [{ to: CTF_ADDRESS, data: encodedCalldata, value: "0" }],
  "Redeem winning tokens"
);
```

```python
from py_builder_relayer_client import RelayerClient

relay = RelayerClient(
    host="https://relayer.polymarket.com",
    key=os.getenv("PRIVATE_KEY"),
    funder=FUNDER_PROXY_ADDRESS,
    api_key=os.getenv("RELAYER_API_KEY"),
)

relay.execute(
    [{"to": CTF_ADDRESS, "data": encoded_calldata, "value": "0"}],
    "Redeem winning tokens",
)
```

`relayClient.execute(txs, description)` 接受一组 meta-tx，由 EOA 签名后以代理钱包为发起者上链，Relayer 代付 gas。适用于 `redeemPositions`、`splitPosition`、ERC-20/1155 授权等所有链上操作。

> 深入阅读：[API 简介](api-reference/introduction.md) · [认证](api-reference/authentication.md) · [速率限制](api-reference/rate-limits.md) · [地理限制](api-reference/geoblock.md) · [充值](trading/bridge/deposit.md) · [提现](trading/bridge/withdraw.md) · [构建者计划](builders/overview.md) · [免 Gas 交易](trading/gasless.md) · [订单归因](trading/orders/attribution.md)

---

## 5. 实时数据流

Polymarket 提供 WebSocket 频道用于实时推送订单簿、交易和赛事数据。

### 四个频道

| 频道 | 端点 | 认证 | 数据内容 |
| --- | --- | --- | --- |
| **Market** | `wss://ws-subscriptions-clob.polymarket.com/ws/market` | 否 | 订单簿快照、价格变化、最新成交、最优买卖价、新市场、判定 |
| **User** | `wss://ws-subscriptions-clob.polymarket.com/ws/user` | 是（L2 凭证） | 个人交易生命周期（MATCHED→CONFIRMED）、订单状态 |
| **Sports** | `wss://sports-api.polymarket.com/ws` | 否 | 实时比赛分数、时段、状态 |
| **RTDS** | `wss://ws-live-data.polymarket.com` | 可选 | 评论流、加密价格流（Binance/Chainlink） |

### 订阅格式

**Market 频道**（按 asset ID 订阅）：

```json
{
  "assets_ids": ["<token_id_1>", "<token_id_2>"],
  "type": "market",
  "custom_feature_enabled": true
}
```

**User 频道**（按 condition ID 订阅，需认证）：

```json
{
  "auth": { "apiKey": "...", "secret": "...", "passphrase": "..." },
  "markets": ["<condition_id>"],
  "type": "user"
}
```

### WebSocket 连接心跳

> 传输层保活心跳（与 [§3.4 REST 心跳机制](#rest-心跳机制订单保活) 的订单保活**完全不同**，详见该节的对比表）。

- **Market / User**：客户端每 10 秒发送 `PING`，服务器回复 `PONG`
- **Sports**：服务器每 5 秒发送 `ping`，客户端需 10 秒内回复 `pong`，否则断连

支持动态订阅/取消订阅，无需重连。断开后订单不受影响——订单状态由 REST 心跳机制保护。

> 深入阅读：[WebSocket 概述](market-data/websocket/overview.md) · [Market 频道](market-data/websocket/market-channel.md) · [User 频道](market-data/websocket/user-channel.md)

---

## 6. 开发者工具链

### 环境准备

动手前请确认以下先决条件（初次接触的开发者建议按顺序完成）：

#### 链与网络

| 项 | 值 |
| --- | --- |
| 网络 | Polygon 主网（PoS） |
| Chain ID | `137` |
| 推荐 RPC | `https://polygon-rpc.com` 或 Alchemy / Infura / QuickNode |
| 区块浏览器 | [polygonscan.com](https://polygonscan.com) |

#### 资产

| 资产 | 作用 | 获取方式 |
| --- | --- | --- |
| **USDC.e**（`0x2791Bca1...4174`，6 位小数） | 抵押品，买入结果代币时使用 | Bridge API、Polymarket.com 充值、DEX 兑换 |
| **POL**（原 MATIC） | 仅 **EOA 签名类型（`0`）** 需要，用于支付 Polygon 链上 gas | 交易所提币 / 桥 |

> ⚠️ **USDC.e vs 原生 USDC**：Polygon 上同时存在原生 USDC（`0x3c499c542...1359`）和桥接 USDC.e。Polymarket **仅接受 USDC.e**。从 Polymarket.com UI 充入原生 USDC 会提示"激活资金"（内部转为 USDC.e），直接调 API 建议全程操作 USDC.e 以减少误操作。

#### 钱包与账户

- **EOA 模式**：自己的 EVM 私钥，同时作为签名者 + funder，自付 gas。适合独立做市/套利程序。
- **代理钱包模式（POLY_PROXY / GNOSIS_SAFE）**：EOA 仅签名，真正持仓与 USDC.e 在**代理钱包**（1-of-1 多签合约）中。代理钱包在用户**首次登录 Polymarket.com 时自动部署**——若仅通过 API 访问，可使用 SDK 代为部署，或引导用户先访问一次 Polymarket.com。详见 [Polymarket 101 – 代理钱包](polymarket-101.md)。

#### 开发工具

- Node.js 18+ 或 Python 3.10+
- **ethers.js 必须是 v5**（CLOB SDK 未适配 v6，强制依赖 `ethers@5`）
- 私钥通过环境变量或 KMS 注入，**严禁硬编码或提交 git**

### 官方 SDK

| 语言 | 包名 | 安装命令 | 仓库 |
| --- | --- | --- | --- |
| TypeScript | `@polymarket/clob-client` | `npm install @polymarket/clob-client ethers@5` | [clob-client](https://github.com/Polymarket/clob-client) |
| Python | `py-clob-client` | `pip install py-clob-client` | [py-clob-client](https://github.com/Polymarket/py-clob-client) |
| Rust | `polymarket-client-sdk` | `cargo add polymarket-client-sdk` | [rs-clob-client](https://github.com/Polymarket/rs-clob-client) |

> ⚠️ **TypeScript 用户必须使用 ethers v5**（SDK 未适配 v6）。安装时请显式锁定 `ethers@5`，否则签名逻辑会失败。

SDK 自动处理 EIP-712 签名、HMAC 认证头、费用计算、nonce 管理等复杂逻辑，强烈建议使用而非直接调用 REST API。

### Builder / Relayer SDK（可选）

用于构建者归因、免 Gas 交易的补充 SDK（需申请 Builder API Keys）：

| 用途 | TypeScript | Python |
| --- | --- | --- |
| 订单归因签名 | `@polymarket/builder-signing-sdk` | `py_builder_signing_sdk` |
| Relayer（免 Gas 提交） | `@polymarket/builder-relayer-client` | `py-builder-relayer-client` |

### 核心合约地址（Polygon 主网）

| 合约 | 地址 | 说明 |
| --- | --- | --- |
| CTF Exchange | `0x4bFb41d5B3570DeFd03C39a9A4D8dE6Bd8B8982E` | 标准市场撮合合约 |
| Neg Risk CTF Exchange | `0xC5d563A36AE78145C45a50134d48A1215220f80a` | 多结果市场撮合合约 |
| Neg Risk Fee Module 2 | `0xB768891e3130F6dF18214Ac804d4DB76c2C37730` | Neg Risk 手续费模块 |
| Neg Risk Adapter | `0xd91E80cF2E7be2e162c6513ceD06f1dD0dA35296` | No → 多 Yes 转换、USDC.e ↔ WCOL 包装 |
| Wrapped Collateral (WCOL) | `0x3A3BD7bb9528E159577F7C2e685CC81A765002E2` | Neg Risk 使用的 USDC.e 包装版本 |
| CTF (ERC1155) | `0x4D97DCd97eC945f40cF65F87097ACe5EA0476045` | Gnosis 条件代币框架 |
| USDC.e | `0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174` | 抵押品（6 位小数） |
| UmaCtfAdapter v3.0 | `0x157Ce2d672854c848c9b79C49a8Cc6cc89176a49` | 判定提议/争议入口 |
| UMA Optimistic Oracle | `0xCB1822859cEF82Cd2Eb4E6276C7916e692995130` | 乐观预言机主合约 |

### 链上数据资源

| 工具 | 说明 |
| --- | --- |
| [Goldsky](https://goldsky.com/) | Subgraph 索引服务 |
| [Dune Analytics](https://dune.com/) | SQL 查询链上数据 |
| [Allium](https://allium.so/) | 区块链数据平台 |

> 深入阅读：[客户端与 SDK](api-reference/clients-sdks.md) · [合约地址](resources/contract-addresses.md) · [链上数据](resources/blockchain-data.md)

---

## 7. 开发者场景指南

以下 6 个场景覆盖了最常见的开发者需求。每个场景包含前置知识、关键 API、最小代码路径、注意事项和深入阅读链接。

**选用建议**：

| 你想做什么 | 直接看 |
| --- | --- |
| 拉一个市场列表 / 订单簿 | [场景 1](#场景-1读取市场数据) |
| 跑通一次下单 → 成交 | [场景 2](#场景-2程序化下单) |
| 双向挂单 / 稳定做市 | [场景 3](#场景-3做市) |
| 实时订单簿 / 成交推送 | [场景 4](#场景-4监听实时数据) |
| 判定完成后兑换代币 | [场景 5](#场景-5理解结算流程) |
| 把其它链资产搬进/搬出 Polymarket | [场景 6](#场景-6充值与提现) |

> 场景之间并非串联——按需跳读即可。如果这是你第一次接入，建议按 **1 → 2 → 4 → 5** 的顺序走完典型交易全流程。

---

### 场景 1：读取市场数据

> **目标**：通过 API 发现市场、获取价格和订单簿信息

**前置知识**：
- 市场与事件的关系（第 3.1 节）
- 价格 = 概率（第 3.3 节）

**涉及 API**：
- Gamma API（市场发现，无需认证）
- CLOB API 公开端点（价格/订单簿，无需认证）
- Data API（持仓/交易历史，无需认证）

**关键端点**：

| 端点 | 说明 |
| --- | --- |
| `GET gamma-api/events?slug=...` | 按 slug 获取事件 |
| `GET gamma-api/events?limit=10&active=true` | 获取活跃事件列表 |
| `GET gamma-api/markets?id=...` | 获取单个市场详情 |
| `GET clob/book?token_id=...` | 获取代币订单簿 |
| `GET clob/price?token_id=...` | 获取代币价格 |
| `GET clob/midpoint?token_id=...` | 获取中间价 |
| `GET clob/prices-history?...` | 获取历史价格 |
| `GET data-api/positions?user=...` | 查询用户持仓 |

**最小代码路径**：

```typescript
import { ClobClient, Side } from "@polymarket/clob-client";

const client = new ClobClient("https://clob.polymarket.com", 137);

const { data: markets, next_cursor } = await client.getMarkets();
if (next_cursor !== "LTE=") {
  const { data: page2 } = await client.getMarkets(next_cursor);
}

const book = await client.getOrderBook("TOKEN_ID");

const bestAsk = await client.getPrice("TOKEN_ID", Side.SELL);
const bestBid = await client.getPrice("TOKEN_ID", Side.BUY);
const mid = await client.getMidpoint("TOKEN_ID");
```

```python
from py_clob_client.client import ClobClient
from py_clob_client.order_builder.constants import BUY, SELL

client = ClobClient("https://clob.polymarket.com", chain_id=137)

resp = client.get_markets(next_cursor="")
markets, next_cursor = resp["data"], resp["next_cursor"]

book = client.get_order_book("TOKEN_ID")

best_ask = client.get_price("TOKEN_ID", SELL)
best_bid = client.get_price("TOKEN_ID", BUY)
mid = client.get_midpoint("TOKEN_ID")
```

> `getMarkets` / `get_markets` 返回分页游标 `next_cursor`；`"LTE="` 表示已到末页。`getPrice` 必须指定方向（`Side.BUY` 取最优买价、`Side.SELL` 取最优卖价），若要中间价用 `getMidpoint`。

**获取历史价格（K 线）**：

```bash
# interval: 1m / 1h / 6h / 1d / 1w / max
# fidelity: 采样粒度（分钟）
curl "https://clob.polymarket.com/prices-history?market=<tokenId>&interval=1h&fidelity=60"
```

```typescript
const history = await client.getPricesHistory({
  market: "TOKEN_ID",
  interval: "1h",
  fidelity: 60,
});
```

返回 `{ history: [{ t: <unix秒>, p: <价格> }, ...] }`，适合绘制 K 线或概率曲线。

**注意事项**：
- Gamma API 和 Data API 完全公开，无需认证
- 分页参数：`limit`（每页条数）、`offset`（偏移量）
- `outcomePrices` 是字符串化的 JSON 数组，需要解析
- 只有 `enableOrderBook` 为 `true` 的市场才支持 CLOB 交易
- 体育市场有专用 `GET /sports` 端点获取元数据

**深入阅读**：
- [市场数据概览](market-data/overview.md) — 三套 API 的端点汇总
- [获取市场](market-data/fetching-markets.md) — 按 slug、标签、活跃状态查询
- [订单簿 API](trading/orderbook.md) — book/price/mid/spread/历史等端点详解

---

### 场景 2：程序化下单

> **目标**：通过 API/SDK 完成限价单的创建、查询和取消

**前置知识**：
- 市场与事件 → 找到目标 `tokenID`（第 3.1 节）
- 价格与订单簿 → 理解 tick size 和买卖价差（第 3.3 节）
- 订单生命周期 → maker/taker、状态流转（第 3.4 节）
- 认证机制 → L1 派生凭证、L2 签名请求（第 4 节）

**涉及 API**：
- CLOB API 交易端点（需 L1 + L2 认证）
- Gamma API（查找目标市场的 `clobTokenIds`）

**最小代码路径**：

```typescript
import { ClobClient, Side, OrderType } from "@polymarket/clob-client";
import { Wallet } from "ethers";

const signer = new Wallet(process.env.PRIVATE_KEY);

// 1. 派生 API 凭证
const tempClient = new ClobClient("https://clob.polymarket.com", 137, signer);
const creds = await tempClient.createOrDeriveApiKey();

// 2. 初始化交易客户端
const client = new ClobClient(
  "https://clob.polymarket.com", 137, signer, creds,
  0,               // EOA 签名类型
  signer.address,  // funder 地址
);

// 3. 创建限价单
const resp = await client.createAndPostOrder(
  { tokenID: "TOKEN_ID", price: 0.50, size: 10, side: Side.BUY },
  { tickSize: "0.01", negRisk: false },
  OrderType.GTC,
);

// 4. 查询 & 取消
const orders = await client.getOpenOrders();
await client.cancelOrder(resp.orderID);
```

```python
from py_clob_client.client import ClobClient
from py_clob_client.clob_types import OrderArgs, OrderType
from py_clob_client.order_builder.constants import BUY
import os

key = os.getenv("PRIVATE_KEY")

# 1. 派生 API 凭证
temp = ClobClient("https://clob.polymarket.com", key=key, chain_id=137)
creds = temp.create_or_derive_api_creds()

# 2. 初始化交易客户端
client = ClobClient(
    "https://clob.polymarket.com", key=key, chain_id=137,
    creds=creds, signature_type=0, funder="YOUR_WALLET",
)

# 3. 创建限价单
resp = client.create_and_post_order(
    OrderArgs(token_id="TOKEN_ID", price=0.50, size=10, side=BUY),
    options={"tick_size": "0.01", "neg_risk": False},
    order_type=OrderType.GTC,
)

# 4. 查询 & 取消
orders = client.get_orders()
client.cancel_order(order_id=resp["orderID"])  # 或 client.cancel(order_id=...) 取决于 SDK 版本
```

**注意事项**（更完整的下单前检查清单见 [§3.4 下单前提条件](#下单前提条件)）：
- **`negRisk` 标志必须正确**：Neg Risk 市场传 `negRisk: true`，标准市场传 `false`——值错误会导致签名对应错的 Exchange 合约而被拒。建议用 SDK 的 `getTickSize()` / `getNegRisk()` 动态获取
- 体育市场在开赛时未成交订单会被自动取消（参见 §3.4 订单状态表）
- `POST /order` 速率限制：突发 3,500 req/10s、持续 36,000 req/10min
- 地理限制地区无法下单：详见 [地理限制](api-reference/geoblock.md)

**深入阅读**：
- [交易快速开始](trading/quickstart.md) — 端到端下单教程
- [创建订单](trading/orders/create.md) — 订单类型、批量、GTD、体育市场行为
- [取消订单](trading/orders/cancel.md) — 单/多/全部取消、链上取消回退
- [费用](trading/fees.md) — 费用结构与各类别费率
- [认证](api-reference/authentication.md) — L1/L2 认证详解

---

### 场景 3：做市

> **目标**：在 Polymarket 上进行双向报价，赚取价差和流动性奖励

**前置知识**：
- 场景 2 的全部前置知识
- 代币操作 → split/merge/redeem 管理库存（第 3.2 节）
- Maker/Taker 机制 → Maker 零费用（第 3.4 节）

**涉及 API**：
- CLOB API 交易端点（批量下单/撤单）
- CTF 合约（拆分/合并/兑换操作）
- WebSocket Market 频道（实时订单簿更新）
- Gamma API（市场元数据）

**关键操作**：

| 操作 | API / 方法 | 说明 |
| --- | --- | --- |
| 批量下单 | `POST /orders`（`postOrders`） | 一次提交多个双向报价 |
| 批量撤单 | `DELETE /orders` | 快速清空挂单 |
| 拆分 USDC.e | `splitPosition()` | 创建 Yes/No 库存 |
| 合并代币 | `mergePositions()` | 回收 USDC.e |
| 兑换获胜代币 | `redeemPositions()` | 判定后赎回 |

**最小代码路径**（双向报价；`splitPosition`/`mergePositions` 库存操作通过 Relayer 调用，见[库存管理](market-makers/inventory.md)）：

```typescript
await client.postOrders([
  await client.createOrder(
    { tokenID, price: 0.48, size: 100, side: Side.BUY },
    { tickSize: "0.01", negRisk: false },
  ),
  await client.createOrder(
    { tokenID, price: 0.52, size: 100, side: Side.SELL },
    { tickSize: "0.01", negRisk: false },
  ),
]);
```

**注意事项**：
- **Post-Only 保证 Maker 身份**：订单类型选 Post-Only，任何成为 Taker 的部分会被拒，从而始终享受 Maker 零手续费
- **避免负价差**：买价 > 卖价时每次成交都会亏损，策略中至少校验 `bid < ask` 再下单
- **split/merge/redeem 分合约**：标准市场走 `ConditionalTokens`，Neg Risk 市场走 Neg Risk Adapter——二者**地址不同**，混用会 revert。地址见 [§6 核心合约地址](#核心合约地址polygon-主网)
- **流动性奖励 & Maker 返利**：双重收入来源（奖励按评分公式，返利按类别比例），细节见下方深入阅读
- **撮合维护窗口**：每周一次、期间返回 HTTP 425，**必须**实现指数退避重试

**深入阅读**：
- [做市概述](market-makers/overview.md) — 角色、入门与快速参考
- [做市入门](market-makers/getting-started.md) — 钱包部署、授权、API 凭证
- [做市交易](market-makers/trading.md) — 双向报价、策略与最佳实践
- [库存管理](market-makers/inventory.md) — split/merge/redeem 操作
- [流动性奖励](market-makers/liquidity-rewards.md) — 评分公式与计算示例
- [Maker 返利](market-makers/maker-rebates.md) — 返利比例与资格

---

### 场景 4：监听实时数据

> **目标**：通过 WebSocket 获取实时订单簿更新、交易推送和赛事比分

**前置知识**：
- 市场标识符 → asset ID（代币 ID）vs condition ID（第 3.1 节）
- 认证机制（仅 User 频道需要 L2 凭证）（第 4 节）

**涉及 API**：
- WebSocket Market 频道（无需认证）
- WebSocket User 频道（需 L2 凭证）
- WebSocket Sports 频道（无需认证）
- WebSocket RTDS 频道（可选认证）

**四频道速查**：

| 频道 | 订阅标识 | 消息类型 |
| --- | --- | --- |
| Market | `assets_ids`（token ID） | `book`、`price_change`、`last_trade_price`、`best_bid_ask`、`tick_size_change`、`new_market`、`market_resolved` |
| User | `markets`（condition ID） | `trade`（MATCHED→CONFIRMED）、`order` |
| Sports | 自动推送 | `sport_result`（分数、时段、状态） |
| RTDS | 主题订阅 | 评论事件、加密价格流 |

**最小代码路径**：

```typescript
import WebSocket from "ws";

const ws = new WebSocket(
  "wss://ws-subscriptions-clob.polymarket.com/ws/market"
);

ws.on("open", () => {
  // 订阅 Market 频道
  ws.send(JSON.stringify({
    assets_ids: ["<token_id>"],
    type: "market",
    custom_feature_enabled: true,
  }));

  // 心跳
  setInterval(() => ws.send("PING"), 10000);
});

ws.on("message", (data) => {
  const msg = JSON.parse(data.toString());
  if (msg.event_type === "book") {
    // 完整订单簿快照
  } else if (msg.event_type === "price_change") {
    // 增量价格更新
  }
});
```

```python
import asyncio
import websockets
import json

async def listen():
    uri = "wss://ws-subscriptions-clob.polymarket.com/ws/market"
    async with websockets.connect(uri) as ws:
        await ws.send(json.dumps({
            "assets_ids": ["<token_id>"],
            "type": "market",
            "custom_feature_enabled": True,
        }))

        async def heartbeat():
            while True:
                await ws.send("PING")
                await asyncio.sleep(10)

        asyncio.create_task(heartbeat())

        async for message in ws:
            data = json.loads(message)
            print(data.get("event_type"), data)

asyncio.run(listen())
```

**注意事项**：
- 连接后必须立即发送订阅消息，否则服务器会超时断连
- Market 频道用 `assets_ids`（token ID）订阅，User 频道用 `markets`（condition ID）订阅——不要混淆
- 启用 `best_bid_ask`、`new_market`、`market_resolved` 需设置 `custom_feature_enabled: true`
- 心跳必须严格维护：Market/User 每 10 秒 `PING`，Sports 需 10 秒内回复 `pong`
- 支持动态订阅（`operation: "subscribe"`）和取消订阅（`operation: "unsubscribe"`），无需重连
- User 频道的交易状态机：`MATCHED` → `MINED` → `CONFIRMED`（终态）或 `RETRYING` → `FAILED`（终态）

**断线重连与状态重建**：

WebSocket 是尽力而为的传输——增量消息可能乱序或在网络抖动中丢失，**永远不要假设本地订单簿与服务端一致**。健壮的消费者应按如下流程处理：

```
        ┌──────────────────────────────┐
        │  1. 建立 WS 连接，发送订阅       │
        └──────────────┬───────────────┘
                       ▼
        ┌──────────────────────────────┐
        │  2. 立即调 REST GET /book     │
        │     拿完整快照（含 hash 字段）  │
        └──────────────┬───────────────┘
                       ▼
        ┌──────────────────────────────┐
        │  3. 以快照为基线应用后续增量    │
        │     每条增量的 hash 必须等于    │
        │     上一次应用后的本地 hash     │
        └──────────────┬───────────────┘
                       ▼
              ┌────────┴────────┐
              │  hash 不一致？   │
              │  or 断线重连？   │
              └────────┬────────┘
                       │ 是
                       ▼
        ┌──────────────────────────────┐
        │  4. 丢弃本地状态，回到步骤 2    │
        └──────────────────────────────┘
```

关键点：

- 本地维护「上一次快照/更新后的 hash」，每收到 `book` 或 `price_change` 消息与其 `hash` 字段比对
- 不一致立刻触发 REST 重拉——这是**正常流程**而非异常路径，做市程序应常态化处理
- 重连之后**不要依赖**缓存的订单簿继续挂单；先同步快照再恢复报价
- User 频道断连期间若有成交，重连后可通过 `GET /trades?user=…&after=<lastSeenTs>` 补齐

**深入阅读**：
- [WebSocket 概述](market-data/websocket/overview.md) — 频道汇总、连接与排错
- [Market 频道](market-data/websocket/market-channel.md) — 所有消息类型的字段详解
- [User 频道](market-data/websocket/user-channel.md) — 交易与订单状态推送
- [Sports 频道](market-data/websocket/sports.md) — 赛事数据与运动枚举
- [RTDS 频道](market-data/websocket/rtds.md) — 评论流与加密价格流

---

### 场景 5：理解结算流程

> **目标**：弄清市场判定后如何兑换获胜代币，以及多结果市场的特殊处理

**前置知识**：[§3.5 判定](#35-判定)（UMA 流程、时间线、争议机制）、[§3.2 代币操作 – redeem](#代币生命周期与操作)。

**涉及组件**：
- CTF 合约 `redeemPositions`（标准市场 + Neg Risk 市场都走此方法）
- Neg Risk Adapter（仅当需要 No → 多个 Yes 重组时使用）
- Data API（`GET /positions` 查询待兑换持仓）

**判定完成信号**（三选一监听）：
- WebSocket Market 频道 `market_resolved` 事件（需 `custom_feature_enabled: true`）
- Gamma API 市场对象的状态字段
- [UMA Oracle 门户](https://oracle.uma.xyz/) 人工查看

**兑换代码路径**（通过 Relayer 调用 CTF 的 `redeemPositions`）：

```typescript
import { ethers } from "ethers";
import { Interface } from "ethers/lib/utils";

const CTF_ADDRESS = "0x4D97DCd97eC945f40cF65F87097ACe5EA0476045";
const USDCe_ADDRESS = "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174";

const ctfInterface = new Interface([
  "function redeemPositions(address collateralToken, bytes32 parentCollectionId, bytes32 conditionId, uint[] indexSets)",
]);

const redeemTx = {
  to: CTF_ADDRESS,
  data: ctfInterface.encodeFunctionData("redeemPositions", [
    USDCe_ADDRESS,
    ethers.constants.HashZero,
    conditionId,
    [1, 2],
  ]),
  value: "0",
};

await relayClient.execute([redeemTx], "Redeem winning tokens");
```

Neg Risk 市场调用同一 CTF 方法即可——代币余额会按赔付向量自动转换。若需要执行 `No → 多个 Yes` 的重组，则改用 Neg Risk Adapter 的专用方法（详见 [Negative Risk](advanced/neg-risk.md)）。

**注意事项**：
- 判定完成后交易停止、代币不再可买卖，必须兑换后资金才回到 USDC.e
- 兑换前检查市场状态字段，避免对未判定市场调用 `redeemPositions`（会被合约 revert）
- Clarifications 可能在判定前更新规则——关注 Polymarket Discord 的 `#market-review`
- 持仓奖励：符合条件市场的持仓享有年化奖励，每小时采样、按天发放

**深入阅读**：
- [判定](concepts/resolution.md) — UMA 完整流程、时间线与争议机制
- [兑换代币](trading/ctf/redeem.md) — `redeemPositions` 参数与赔付向量
- [CTF 概述](trading/ctf/overview.md) — Position ID 计算、标准 vs neg risk
- [Negative Risk](advanced/neg-risk.md) — 多结果市场的资金高效交易机制
- [错误码](resources/error-codes.md) — 常见 CLOB 错误排查

---

### 场景 6：充值与提现

> **目标**：通过 Bridge API 将资金从其他链转入 Polymarket，或将 USDC.e 提现到外部链

**前置知识**：
- Polymarket 使用 Polygon 上的 USDC.e 作为抵押品（第 1 节）
- API 体系中的 Bridge API（第 4 节）

**涉及 API**：
- Bridge API（`https://bridge.polymarket.com`，由 fun.xyz 代理）

#### 三类地址辨析（重要）

实际操作前必须区分清楚以下三种地址——混用会导致资金发往错误地方：

| 地址 | 谁生成 | 作用 | 是否持有资产 | 是否可签名 |
| --- | --- | --- | --- | --- |
| **EOA（签名钱包）** | 用户自己（钱包软件 / `new Wallet()`） | 对订单进行 EIP-712 签名；EOA 模式下也付 gas | EOA 模式下持 USDC.e；代理模式下仅付 gas（或由 Relayer 代付） | 是（持有私钥） |
| **代理钱包（Polymarket Proxy / Gnosis Safe）** | Polymarket 在首次登录时**自动派生并部署** | 持有 USDC.e 和 CTF 结果代币，是下单时的 `funder` 地址 | **是**（主要资金所在处） | 否（需 EOA 签 meta-tx 触发） |
| **充值/提现地址（Bridge 地址）** | Bridge API（fun.xyz 代理）按需生成 | 仅作跨链桥接**中转**——接收源链资产或提现 USDC.e | 仅桥接过程中临时持有 | 否 |

**关键要点**：

- Polymarket.com 页面上显示的"My Wallet"地址就是**代理钱包**（对应 `POLY_PROXY` 或 `GNOSIS_SAFE` 签名类型），不是你的 EOA 地址
- Bridge 充值地址**每条源链都不同**（EVM / SVM / BTC / TVM 各一），且**不是**你的 Polymarket 钱包地址——它们只是中转站
- 调用 `POST /deposit` 时传入的 `address` 参数是**代理钱包地址**（告诉 Bridge 桥接后应把 USDC.e 打给谁）
- 资金最终落点始终是代理钱包：`源链资产 → 充值地址（中转） → 自动桥接 → USDC.e → 代理钱包`
- 下单、split/merge/redeem 等所有业务操作都以代理钱包为 funder；EOA 仅负责签名授权

**充值流程**：

- **充值**：`POST /deposit` 获取充值地址（EVM / SVM / BTC）→ 向该地址发送资产 → 自动桥接为 USDC.e 到**代理钱包**
- **提现**：`POST /withdraw` 指定目标链/代币/接收地址获取配置地址 → 从**代理钱包**发送 USDC.e 到该地址 → 自动桥接到目标钱包

**最小代码路径**：

```bash
# 充值：生成充值地址
curl -X POST https://bridge.polymarket.com/deposit \
  -H "Content-Type: application/json" \
  -d '{"address": "0xYourPolymarketWallet"}'

# 提现：生成提现地址
curl -X POST https://bridge.polymarket.com/withdraw \
  -H "Content-Type: application/json" \
  -d '{"address": "0xYourPolymarketWallet", "toChainId": "1", "toTokenAddress": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"}'
```

**注意事项**：
- `POST /deposit` 和 `POST /withdraw` 中传入的 `address` 必须是**代理钱包地址**（不是 EOA），否则资金到账方向会错
- 支持多链充值：Ethereum、Arbitrum、Base、Optimism（EVM）、Solana（SVM）、Bitcoin
- 提现时 USDC.e 通过 Uniswap v3 池兑换为 USDC（原生），池流动性不足时可能失败——可拆分金额或直接提现 USDC.e
- 大额提现（>$50,000）建议拆分成多笔以减少滑点
- 提现地址为临时配置，不要预先生成——只在准备执行时生成
- 可通过 `GET /status` 端点查询充值/提现的处理状态

**深入阅读**：
- [充值](trading/bridge/deposit.md) — 创建充值地址、支持的链与代币
- [提现](trading/bridge/withdraw.md) — 创建提现地址、流动性注意事项
- [支持的资产](trading/bridge/supported-assets.md) — 所有支持的链与代币列表
- [状态查询](trading/bridge/status.md) — 查询交易处理进度
- [报价](trading/bridge/quote.md) — 查询兑换汇率

---

## 附录：常见坑与易错点

> 这里汇总了开发过程中最容易踩的坑，遇到问题时可以按分类对号入座。每条都给出**现象 → 原因 → 修复**三要素。

### A. 地址与签名（最高频）

| 现象 / 错误 | 原因 | 修复 |
| --- | --- | --- |
| `the order owner has to be the owner of the API KEY` | `maker` / `funder` 地址填错：常见是填了 EOA 而不是代理钱包地址 | `funder` 填 **代理钱包**（Polymarket.com 显示的那个），EOA 仅用作签名者；`signatureType` 与之一致（`GNOSIS_SAFE = 2` 最常见） |
| `Invalid L1 Request headers` | L1 EIP-712 签名错误或时间戳过期 | 检查签名 payload 是否与服务端期望一致；系统时钟同步到 NTP |
| 签名通过本地校验但服务端一直拒绝 | EIP-712 domain 的 `chainId` 写成了 `1`（Ethereum 主网）而不是 `137`（Polygon） | domain 必须用 `chainId: 137`；SDK 会自动处理，手写签名时特别留意 |
| 订单签名始终失败（未报明显错） | Neg Risk 市场但下单时漏传 `negRisk: true` | 用 `client.getNegRisk(tokenID)` 动态查询并传入 order options |
| `order is invalid. Price breaks minimum tick size rule` | 价格未按市场的 `tickSize` 对齐（0.01 / 0.001 等） | 先调 `GET /tick-size` 获取市场精度，再把价格 round 到该精度 |
| `order is invalid. Size lower than the minimum` | 订单数量低于市场最小值 | 查询市场 min order size，批量下单时统一校验 |
| `invalid nonce` / `INVALID_ORDER_DUPLICATED` | 使用 SDK 时几乎不会遇到；直接调 REST 时是相同订单被重复提交 | SDK 会自动维护；手写 REST 时每个新订单生成一个新 `salt`（随机 uint256），**不要手动递增 nonce**（`nonce=0` 对大多数订单就够了） |
| Bridge 充值后 USDC.e 没到账 | `POST /deposit` 的 `address` 填成了 EOA 而非代理钱包 | **务必填代理钱包地址**；并用 `GET /status` 跟进处理进度 |

### B. 订单与撮合

| 现象 / 错误 | 原因 | 修复 |
| --- | --- | --- |
| GTD 订单被立刻拒绝 | 设置的 `expiration < now + 60s`（有 60 秒最低阈值） | 即使只想存活 10 秒，`expiration` 也必须 `= now + 60s` |
| `invalid post-only order: order crosses book` | Post-Only 限价单价格穿越了对手最优价 | 调整价格使其只挂单不吃单；或改用 GTC |
| FOK 订单频繁被拒（`order couldn't be fully filled`） | FOK 要求**全部成交或全部取消** | 大单改用 FAK（部分成交即可）或拆小单用 GTC |
| 未成交订单突然全部被取消 | 未按约定发心跳，CLOB 判定客户端失联 | 至少每 10 秒调一次心跳端点（有 5 秒缓冲，详见 3.4 "REST 心跳机制"） |
| `not enough balance / allowance` | USDC.e 余额够但 exchange 授权额度不够，或卖单对应 CTF 代币未授权 | 调 `GET /balance-allowance` 确认，必要时授权 `CTF Exchange` 或 `Neg Risk Exchange` 的 ERC-20 / ERC-1155 额度 |
| Neg Risk 市场下单后订单薄位置不对 | 忘记对 Neg Risk 市场使用 `Neg Risk Exchange` 合约/选项 | 订单选项中 `negRisk: true` 必须与市场属性一致；两套 exchange 合约不可混用 |

### C. Token ID 与数值精度

| 现象 / 错误 | 原因 | 修复 |
| --- | --- | --- |
| Token ID 在 JS 中显示为 `3.45...e+76` 或精度丢失 | Token ID 是 `uint256`，远超 JS `Number` 安全整数 (`2^53-1`) | 始终作为**字符串**传递；需要运算用 `BigInt` / `ethers.BigNumber` |
| 资金计算对不上 | USDC.e 是 **6 位精度**（`10^6`），而非 ETH 的 18 位 | 所有金额乘 `10^6` 写入链上；UI 显示除 `10^6` |
| 0.1 + 0.2 != 0.3 类浮点误差 | JS / Python `float` 都有二进制浮点误差 | 价格/金额运算用 `Decimal`（Python）或 `bignumber.js`（JS）；落盘前 round 到 tickSize |
| `Invalid token id` | 把 condition ID 当 token ID 用了（或反过来） | condition ID 标识**市场**，token ID 标识**某一面（Yes/No）**，二者不可互换 |

### D. 资金流转与结算

| 现象 / 错误 | 原因 | 修复 |
| --- | --- | --- |
| 市场已 resolve 但 USDC.e 没回来 | **Redeem 不是自动的**，需主动调 CTF `redeemPositions` | 参考场景 5：`RelayClient.execute` 调 `redeemPositions` 把结果代币换回 USDC.e |
| Neg Risk 市场赎回失败 | 用了标准 CTF `redeemPositions`，但 Neg Risk 需用 `NegRiskAdapter` | Neg Risk 市场通过 `NegRiskAdapter.redeemPositions` 赎回；普通市场才用 CTF |
| 提现到外链后金额对不上 / 失败 | USDC.e → USDC 经 Uniswap v3 兑换，池流动性不足或滑点高 | 大额（>$50k）拆多笔提现；或直接提 USDC.e；流动性不足时改提 Polygon 原生 USDC |
| 充值时 USDC.e 和 USDC 混淆 | Polygon 上同时存在原生 USDC 和桥接 USDC.e，Polymarket 仅用 USDC.e | 充值原生 USDC 后需在 UI "激活资金"（内部转 USDC.e）；编程场景建议直接操作 USDC.e |
| 分红/奖励忽然消失 | 持仓奖励是**浮动利率**，官方可随时调整 | 不要硬编码利率；以 Polymarket.com 公布为准 |

### E. API 使用

| 现象 / 错误 | 原因 | 修复 |
| --- | --- | --- |
| `429 Too Many Requests` | 超过 Cloudflare 速率限制（例如 `POST /order` 突发 3500 req/10s） | 指数退避重试；批量下单用 `POST /orders` 合并请求；读数据优先走 WebSocket |
| L1 / L2 认证混用 | L1（EIP-712）仅用于派生/管理 API key；日常操作用 L2（HMAC-SHA256） | 创建 key 一次用 L1；之后所有下单/查询/取消都用 L2 header |
| 刚下的单 `GET /orders` 查不到 | CLOB 是最终一致，REST 查询有约 1 秒延迟 | 下单后用返回的 `orderID` 直接跟进；或订阅 WebSocket `user` 频道拿实时状态 |
| WebSocket 数据断流 | 未发心跳或被服务端判定离线 | 每 10 秒发 WebSocket PING；断线后**重连 + 拉取 REST 快照补状态**（不要假设增量无丢失） |
| 订单簿快照状态错乱 | 增量更新消息可能乱序或丢失 | 用 `hash` 字段校验快照一致性，不一致时重新拉 `GET /book` |

### F. 环境、合规与账户

| 现象 / 错误 | 原因 | 修复 |
| --- | --- | --- |
| 从某些地区访问 API 返回地理限制错误 | Polymarket 对受限地区（如美国）启用 Geoblock | 参考 `api-reference/geoblock.md`；合规场景下不要绕过 |
| 新 EOA 签名后 funder 不存在 | 代理钱包（`POLY_PROXY` / `GNOSIS_SAFE`）在 **首次登录 Polymarket.com 时才自动部署**，纯 API 用户的 EOA 并不会自动拥有代理钱包 | ① 最简单：引导用户先访问一次 [polymarket.com/settings](https://polymarket.com/settings) 完成一键部署；② 编程方式：通过 `ProxyFactory` / `SafeFactory` 合约（见[合约地址](resources/contract-addresses.md)）以 EOA 为 owner 部署代理钱包；③ 纯 EOA 场景：`signatureType = 0`，funder 直接用 EOA 地址，跳过代理钱包 |
| EOA 模式下交易时 gas 报错 | EOA 签名类型必须自行持有 POL 付 Polygon gas | 代理钱包用户走 Gasless（Relayer 代付）；EOA 模式需预存 POL |
| 私钥泄露风险 | 硬编码到代码、提交到 git | 私钥用环境变量或 KMS/Vault；`.env` 加入 `.gitignore`；密钥只允许服务端使用 |
| `Trading is currently cancel-only` | 交易所进入仅取消模式（维护/风险事件） | 实现降级：仅允许取消；订阅交易所状态通告后再恢复下单 |

> 深入排查时可参考 [错误码完整列表](resources/error-codes.md) 和 [速率限制](api-reference/rate-limits.md)。

---

## 附录：常用资源

| 资源 | 链接 |
| --- | --- |
| 官方文档首页 | [docs.polymarket.com](https://docs.polymarket.com) |
| Polymarket 主站 | [polymarket.com](https://polymarket.com) |
| Builder 排行榜 | [builders.polymarket.com](https://builders.polymarket.com) |
| UMA Oracle 门户 | [oracle.uma.xyz](https://oracle.uma.xyz) |
| GitHub - CLOB Client (TS) | [Polymarket/clob-client](https://github.com/Polymarket/clob-client) |
| GitHub - CLOB Client (Python) | [Polymarket/py-clob-client](https://github.com/Polymarket/py-clob-client) |
| GitHub - CTF Exchange | [Polymarket/ctf-exchange](https://github.com/Polymarket/ctf-exchange) |
| Discord | [discord.com/invite/polymarket](https://discord.com/invite/polymarket) |
| 推荐计划 | [referral-program](resources/referral-program.md) |
