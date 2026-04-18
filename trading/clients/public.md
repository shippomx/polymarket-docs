# 公共方法

> 这些方法无需签名者或用户凭证即可调用。用于读取市场数据、价格和订单簿。

## 客户端初始化

公共方法需要使用主机 URL 和 Polygon 链 ID 来初始化客户端。

## TypeScript

```typescript
import { ClobClient } from "@polymarket/clob-client";

const client = new ClobClient(
  "https://clob.polymarket.com",
  137
);

// 可以调用公共方法了
const markets = await client.getMarkets();
```

## Python

```python
from py_clob_client.client import ClobClient

client = ClobClient(
    host="https://clob.polymarket.com",
    chain_id=137
)

# 可以调用公共方法了
markets = client.get_markets()
```

---

## 健康检查

---

### getOk

健康检查端点，用于验证 CLOB 服务是否正常运行。

```typescript
async getOk(): Promise<any>
```

---

## 市场

---

### getMarket

根据 condition ID 获取单个市场的详细信息。

```typescript
async getMarket(conditionId: string): Promise<Market>
```

市场开始接受订单的时间戳，如果未设置则为 null。

市场当前是否接受订单。

市场是否处于活跃状态。

市场是否已归档。

市场是否已关闭。

市场的唯一 condition ID。

市场的人类可读描述。

是否为该市场启用了订单簿。

市场的 ISO 8601 结束日期。

固定乘积做市商 (FPMM) 合约地址。

底层游戏或事件的开始时间。

市场图标图片的 URL。

市场图片的 URL。

市场是否具有 50/50 等概率结果。

向做市商收取的基础费率（以基点为单位）。

用于 URL 的 slug 标识符。

该市场允许的最小订单量。

该市场允许的最小价格增量。

市场是否使用负风险（二元互补代币）。

负风险市场标识符（如适用）。

负风险请求标识符（如适用）。

是否为该市场启用了通知。

市场问题文本。

市场问题的唯一标识符。

包含奖励配置的对象：`max_spread`（数字）、`min_size`（数字）、`rates`（任意类型）。

订单处理前的延迟秒数。

与市场关联的标签列表。

向吃单方收取的基础费率（以基点为单位）。

市场代币数组，每个元素包含 `outcome`（字符串）、`price`（数字）、`token_id`（字符串）和 `winner`（布尔值）。

---

### getMarkets

分页获取多个市场的详细信息。

```typescript
async getMarkets(): Promise<PaginationPayload>
```

每页最大结果数。

返回的市场总数。

Market 对象数组。完整的 Market 结构请参见 `getMarket()`。

---

### getSimplifiedMarkets

分页获取简化的市场数据，以加快加载速度。

```typescript
async getSimplifiedMarkets(): Promise<PaginationPayload>
```

每页最大结果数。

返回的市场总数。

简化市场对象数组，每个元素包含 `accepting_orders`（布尔值）、`active`（布尔值）、`archived`（布尔值）、`closed`（布尔值）、`condition_id`（字符串）、`rewards`（包含 `rates`、`min_size`、`max_spread` 的对象）和 `tokens`（SimplifiedToken[]），其中包含 `outcome`（字符串）、`price`（数字）、`token_id`（字符串）。

---

### getSamplingMarkets

获取符合采样/流动性奖励条件的市场。

```typescript
async getSamplingMarkets(): Promise<PaginationPayload>
```

---

### getSamplingSimplifiedMarkets

获取符合采样/流动性奖励条件的市场的简化数据。

```typescript
async getSamplingSimplifiedMarkets(): Promise<PaginationPayload>
```

---

## 订单簿与价格

---

### calculateMarketPrice

计算给定数量的市价单的预估价格。

```typescript
async calculateMarketPrice(
  tokenID: string,
  side: Side,
  amount: number,
  orderType: OrderType = OrderType.FOK
): Promise<number>
```

要计算市场价格的 token ID。

订单方向。可选值：`BUY`、`SELL`

要计算价格的订单数量。

订单类型。可选值：`GTC`（撤销前有效）、`FOK`（全部成交或取消）、`GTD`（指定日期前有效）、`FAK`（部分成交后取消剩余）。默认为 `FOK`。

给定订单数量的预估市场价格。

---

### getOrderBook

获取指定 token ID 的订单簿。

```typescript
async getOrderBook(tokenID: string): Promise<OrderBookSummary>
```

市场 condition ID。

此订单簿的 token/资产 ID。

订单簿快照的时间戳。

买单条目数组，每个条目包含 `price`（字符串）和 `size`（字符串）。

卖单条目数组，每个条目包含 `price`（字符串）和 `size`（字符串）。

该市场的最小订单量。

该市场的最小价格增量。

市场是否使用负风险。

订单簿状态的哈希值。

---

### getOrderBooks

获取多个 token ID 的订单簿。

```typescript
async getOrderBooks(params: BookParams[]): Promise<OrderBookSummary[]>
```

要获取订单簿的 token ID。

要查询的订单簿方向。可选值：`BUY`、`SELL`

OrderBookSummary 对象数组。完整结构请参见 `getOrderBook()`。

---

### getPrice

获取指定 token ID 的当前最优买入或卖出价格。

```typescript
async getPrice(
  tokenID: string,
  side: "BUY" | "SELL"
): Promise<any>
```

请求方向的当前最优价格。

---

### getPrices

获取多个 token ID 的当前最优价格。

```typescript
async getPrices(params: BookParams[]): Promise<PricesResponse>
```

token ID 到价格的映射。每个条目包含可选的 `BUY`（字符串）和/或 `SELL`（字符串）价格。

---

### getMidpoint

获取指定 token ID 的中间价（最优买价和最优卖价的平均值）。

```typescript
async getMidpoint(tokenID: string): Promise<any>
```

中间价，计算方式为最优买价和最优卖价的平均值。

---

### getMidpoints

获取多个 token ID 的中间价。

```typescript
async getMidpoints(params: BookParams[]): Promise<any>
```

token ID 到中间价字符串的映射。每个键为 token ID，值为中间价字符串。

---

### getSpread

获取指定 token ID 的价差（最优卖价与最优买价之差）。

```typescript
async getSpread(tokenID: string): Promise<SpreadResponse>
```

价差值，计算方式为最优卖价与最优买价之差。

---

### getSpreads

获取多个 token ID 的价差。

```typescript
async getSpreads(params: BookParams[]): Promise<SpreadsResponse>
```

token ID 到价差字符串的映射。每个键为 token ID，值为价差字符串。

---

### getPricesHistory

获取代币的历史价格数据。

```typescript
async getPricesHistory(params: PriceHistoryFilterParams): Promise<MarketPrice[]>
```

要获取价格历史的 token ID。

可选的价格历史范围起始时间戳（Unix 秒）。

可选的价格历史范围结束时间戳（Unix 秒）。

可选的价格历史数据精度/分辨率。

价格历史的时间间隔。可选值：`max`、`1w`、`1d`、`6h`、`1h`

价格数据点的 Unix 时间戳。

对应时间戳的价格值。

---

## 交易

---

### getLastTradePrice

获取指定代币最近一笔交易的价格。

```typescript
async getLastTradePrice(tokenID: string): Promise<LastTradePrice>
```

最近一笔交易的价格。

最近一笔交易的方向。

---

### getLastTradesPrices

获取多个代币的最近交易价格。

```typescript
async getLastTradesPrices(params: BookParams[]): Promise<LastTradePriceWithToken[]>
```

该代币最近一笔交易的价格。

最近一笔交易的方向。

此交易价格对应的 token ID。

---

### getMarketTradesEvents

获取市场的近期交易事件。

```typescript
async getMarketTradesEvents(conditionID: string): Promise<MarketTradeEvent[]>
```

交易事件类型。

包含市场信息的对象：`condition_id`（字符串）、`asset_id`（字符串）、`question`（字符串）、`icon`（字符串）、`slug`（字符串）。

包含用户信息的对象：`address`（字符串）、`username`（字符串）、`profile_picture`（字符串）、`optimized_profile_picture`（字符串）、`pseudonym`（字符串）。

交易方向。可选值：`BUY`、`SELL`

交易数量。

交易的费率（以基点为单位）。

交易的成交价格。

交易代币的结果标签。

市场中结果的索引。

交易的链上交易哈希。

交易事件发生的时间戳。

---

## 市场参数

---

### getFeeRateBps

获取指定代币的费率（以基点为单位）。

```typescript
async getFeeRateBps(tokenID: string): Promise<number>
```

指定代币的费率（以基点为单位）。

---

### getTickSize

获取市场的 tick size（最小价格增量）。

```typescript
async getTickSize(tokenID: string): Promise<TickSize>
```

市场的 tick size。可选值：`0.1`、`0.01`、`0.001`、`0.0001`

---

### getNegRisk

检查市场是否使用负风险（二元互补代币）。

```typescript
async getNegRisk(tokenID: string): Promise<boolean>
```

市场是否使用负风险。

---

## 时间与服务器信息

### getServerTime

获取当前服务器时间戳。

```typescript
async getServerTime(): Promise<number>
```

表示当前服务器时间的 Unix 时间戳（秒）。

---

## 另请参阅

## L1 方法

使用私钥认证来创建或派生 API 凭证。

## L2 方法

下单、撤单以及查询交易记录。

## REST API 参考

完整的 REST 端点文档。

## WebSocket

实时市场数据流。
