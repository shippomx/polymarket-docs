# 订单簿

> 读取订单簿、价格、价差和中间价

订单簿是公开端点——无需认证。你可以通过 SDK 或直接调用 REST API 来读取价格和流动性数据。

```typescript
import { ClobClient } from "@polymarket/clob-client";

const client = new ClobClient("https://clob.polymarket.com", 137);
```

```python
from py_clob_client.client import ClobClient

client = ClobClient("https://clob.polymarket.com", chain_id=137)
```

```rust
use polymarket_client_sdk::clob::Client;

let client = Client::default(); // https://clob.polymarket.com
```

```bash
# 所有订单簿端点的基础 URL
https://clob.polymarket.com
```

---

## 获取订单簿

获取某个代币的完整订单簿，包括所有挂单中的买价和卖价层级：

```typescript
const book = await client.getOrderBook("TOKEN_ID");

console.log("Best bid:", book.bids[0]);
console.log("Best ask:", book.asks[0]);
console.log("Tick size:", book.tick_size);
```

```python
book = client.get_order_book("TOKEN_ID")

print("Best bid:", book["bids"][0])
print("Best ask:", book["asks"][0])
print("Tick size:", book["tick_size"])
```

```rust
use polymarket_client_sdk::clob::types::request::OrderBookSummaryRequest;

let token_id = "TOKEN_ID".parse()?;
let request = OrderBookSummaryRequest::builder().token_id(token_id).build();
let book = client.order_book(&request).await?;

println!("Best bid: {:?}", book.bids[0]);
println!("Best ask: {:?}", book.asks[0]);
println!("Tick size: {:?}", book.tick_size);
```

```bash
curl "https://clob.polymarket.com/book?token_id=TOKEN_ID"
```

### 响应

```json
{
  "market": "0xbd31dc8a...",
  "asset_id": "52114319501245...",
  "timestamp": "2023-10-21T08:00:00Z",
  "bids": [
    { "price": "0.48", "size": "1000" },
    { "price": "0.47", "size": "2500" }
  ],
  "asks": [
    { "price": "0.52", "size": "800" },
    { "price": "0.53", "size": "1500" }
  ],
  "min_order_size": "5",
  "tick_size": "0.01",
  "neg_risk": false,
  "hash": "0xabc123..."
}
```

| 字段 | 说明 |
| --- | --- |
| `market` | 市场的 Condition ID |
| `asset_id` | Token ID |
| `bids` | 买单，按价格降序排列（最高价在前） |
| `asks` | 卖单，按价格升序排列（最低价在前） |
| `tick_size` | 该市场的最小价格变动单位 |
| `min_order_size` | 该市场的最小订单数量 |
| `neg_risk` | 是否为多结果（neg risk）市场 |
| `hash` | 订单簿状态的哈希值——可用于检测变化 |

---

## 价格

获取买入或卖出某个代币的最优价格：

```typescript
const buyPrice = await client.getPrice("TOKEN_ID", "BUY");
console.log("Best ask:", buyPrice.price);

const sellPrice = await client.getPrice("TOKEN_ID", "SELL");
console.log("Best bid:", sellPrice.price);
```

```python
buy_price = client.get_price("TOKEN_ID", "BUY")
print("Best ask:", buy_price["price"])

sell_price = client.get_price("TOKEN_ID", "SELL")
print("Best bid:", sell_price["price"])
```

```rust
use polymarket_client_sdk::clob::types::{Side, request::PriceRequest};

let token_id = "TOKEN_ID".parse()?;

let buy_req = PriceRequest::builder().token_id(token_id).side(Side::Buy).build();
let buy_price = client.price(&buy_req).await?;
println!("Best ask: {}", buy_price.price);

let sell_req = PriceRequest::builder().token_id(token_id).side(Side::Sell).build();
let sell_price = client.price(&sell_req).await?;
println!("Best bid: {}", sell_price.price);
```

```bash
curl "https://clob.polymarket.com/price?token_id=TOKEN_ID&side=BUY"
curl "https://clob.polymarket.com/price?token_id=TOKEN_ID&side=SELL"
```

---

## 中间价

中间价是最优买价和最优卖价的平均值。这也是 Polymarket 在页面上显示的市场隐含概率对应的价格。

```typescript
const midpoint = await client.getMidpoint("TOKEN_ID");
console.log("Midpoint:", midpoint.mid);
```

```python
midpoint = client.get_midpoint("TOKEN_ID")
print("Midpoint:", midpoint["mid"])
```

```rust
use polymarket_client_sdk::clob::types::request::MidpointRequest;

let token_id = "TOKEN_ID".parse()?;
let request = MidpointRequest::builder().token_id(token_id).build();
let midpoint = client.midpoint(&request).await?;
println!("Midpoint: {}", midpoint.mid);
```

```bash
curl "https://clob.polymarket.com/midpoint?token_id=TOKEN_ID"
```

如果买卖价差超过 $0.10，Polymarket 会显示最近成交价而非中间价。

---

## 价差

价差是最优卖价与最优买价之间的差值。更窄的价差意味着市场流动性更好。

```typescript
const spread = await client.getSpread("TOKEN_ID");
console.log("Spread:", spread.spread);
```

```python
spread = client.get_spread("TOKEN_ID")
print("Spread:", spread["spread"])
```

```rust
use polymarket_client_sdk::clob::types::request::SpreadRequest;

let token_id = "TOKEN_ID".parse()?;
let request = SpreadRequest::builder().token_id(token_id).build();
let spread = client.spread(&request).await?;
println!("Spread: {}", spread.spread);
```

```bash
curl -X POST "https://clob.polymarket.com/spreads" \
  -H "Content-Type: application/json" \
  -d '[{"token_id": "TOKEN_ID"}]'
```

---

## 历史价格

获取某个代币在不同时间区间的历史价格数据：

```typescript
import { PriceHistoryInterval } from "@polymarket/clob-client";

const history = await client.getPricesHistory({
  market: "TOKEN_ID",
  interval: PriceHistoryInterval.ONE_DAY,
  fidelity: 60,
});

history.forEach((point) => {
  console.log(`${new Date(point.t * 1000).toISOString()}: ${point.p}`);
});
```

```python
history = client.get_prices_history(
    market="TOKEN_ID",
    interval="1d",
    fidelity=60,
)

for point in history:
    print(f"{point['t']}: {point['p']}")
```

```rust
use polymarket_client_sdk::clob::types::{Interval, TimeRange, request::PriceHistoryRequest};

let token_id = "TOKEN_ID".parse()?;
let request = PriceHistoryRequest::builder()
    .market(token_id)
    .time_range(TimeRange::Interval { interval: Interval::OneDay })
    .fidelity(60)
    .build();
let history = client.price_history(&request).await?;

for point in &history.history {
    println!("{}: {}", point.t, point.p);
}
```

```bash
curl "https://clob.polymarket.com/prices-history?market=TOKEN_ID&interval=1d&fidelity=60"
curl "https://clob.polymarket.com/prices-history?market=TOKEN_ID&startTs=1697875200&endTs=1697961600"
```

| 时间区间 | 说明 |
| --- | --- |
| `1h` | 最近 1 小时 |
| `6h` | 最近 6 小时 |
| `1d` | 最近 1 天 |
| `1w` | 最近 1 周 |
| `1m` | 最近 1 个月 |
| `max` | 所有可用数据 |

`interval` 是相对于当前时间的。如需指定绝对时间范围，请使用 `startTs` / `endTs`。两者互斥——不要同时使用。

---

## 预估成交价

计算给定数量的市价单的有效成交价，考虑订单簿深度带来的滑点：

```typescript
import { Side, OrderType } from "@polymarket/clob-client";

const price = await client.calculateMarketPrice(
  "TOKEN_ID",
  Side.BUY,
  500,
  OrderType.FOK,
);

console.log("Estimated fill price:", price);
```

```python
from py_clob_client.clob_types import OrderType

price = client.calculate_market_price(
    token_id="TOKEN_ID",
    side="BUY",
    amount=500,
    order_type=OrderType.FOK,
)

print("Estimated fill price:", price)
```

```rust
let order = client
    .market_order()
    .token_id("TOKEN_ID".parse()?)
    .amount(Amount::usdc(dec!(500))?)
    .side(Side::Buy)
    .order_type(OrderType::FOK)
    .build()
    .await?;
```

此方法会遍历订单簿来预估滑点。适用于在提交市价单之前估算订单规模的影响。

---

## 批量请求

所有订单簿查询都提供批量变体，支持在单次请求中获取多个代币的数据（最多 500 个代币）：

| 单个请求 | 批量请求 | REST |
| --- | --- | --- |
| `getOrderBook()` | `getOrderBooks()` | `POST /books` |
| `getPrice()` | `getPrices()` | `POST /prices` |
| `getMidpoint()` | `getMidpoints()` | `POST /midpoints` |
| `getSpread()` | `getSpreads()` | `POST /spreads` |
| `getLastTradePrice()` | `getLastTradesPrices()` | — |

批量订单簿请求的 `BookParams` 接受 `token_id` 和可选的 `side` 参数，用于按买方或卖方筛选。

```typescript
import { Side } from "@polymarket/clob-client";

const prices = await client.getPrices([
  { token_id: "TOKEN_A", side: Side.BUY },
  { token_id: "TOKEN_B", side: Side.BUY },
]);
```

```python
prices = client.get_prices([
    {"token_id": "TOKEN_A", "side": "BUY"},
    {"token_id": "TOKEN_B", "side": "BUY"},
])
```

```rust
use polymarket_client_sdk::clob::types::{Side, request::PriceRequest};

let token_a = "TOKEN_A".parse()?;
let token_b = "TOKEN_B".parse()?;
let requests = vec![
    PriceRequest::builder().token_id(token_a).side(Side::Buy).build(),
    PriceRequest::builder().token_id(token_b).side(Side::Buy).build(),
];
let prices = client.prices(&requests).await?;
```

```bash
curl -X POST "https://clob.polymarket.com/prices" \
  -H "Content-Type: application/json" \
  -d '[
    {"token_id": "TOKEN_A", "side": "BUY"},
    {"token_id": "TOKEN_B", "side": "BUY"}
  ]'
```

---

## 最近成交价

获取某个代币最近一次成交的价格和方向：

```typescript
const lastTrade = await client.getLastTradePrice("TOKEN_ID");
console.log(lastTrade.price, lastTrade.side);
```

```python
last_trade = client.get_last_trade_price("TOKEN_ID")
print(last_trade["price"], last_trade["side"])
```

```rust
use polymarket_client_sdk::clob::types::request::LastTradePriceRequest;

let token_id = "TOKEN_ID".parse()?;
let request = LastTradePriceRequest::builder().token_id(token_id).build();
let last_trade = client.last_trade_price(&request).await?;
println!("{} {:?}", last_trade.price, last_trade.side);
```

---

## 实时更新

如需获取实时订单簿数据，请使用 WebSocket API 而非轮询。`market` 频道会实时推送订单簿变更、价格更新和成交事件。

### 建立连接

```typescript
const ws = new WebSocket(
  "wss://ws-subscriptions-clob.polymarket.com/ws/market",
);

ws.onopen = () => {
  ws.send(
    JSON.stringify({
      type: "market",
      assets_ids: ["TOKEN_ID"],
      custom_feature_enabled: true,
    }),
  );
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  switch (data.event_type) {
    case "book":
    case "price_change":
    case "last_trade_price":
    case "tick_size_change":
    case "best_bid_ask":
    case "new_market":
    case "market_resolved":
  }
};
```

### 动态订阅与取消订阅

连接建立后，你可以在不断开连接的情况下更改订阅：

```typescript
ws.send(
  JSON.stringify({
    assets_ids: ["NEW_TOKEN_ID"],
    operation: "subscribe",
  }),
);

ws.send(
  JSON.stringify({
    assets_ids: ["OLD_TOKEN_ID"],
    operation: "unsubscribe",
  }),
);
```

### 事件类型

| 事件 | 触发条件 | 关键字段 |
| --- | --- | --- |
| `book` | 订阅时 + 成交影响订单簿时 | `bids[]`, `asks[]`, `hash`, `timestamp` |
| `price_change` | 新订单挂出或订单取消 | `price_changes[]`，包含 `price`, `size`, `side`, `best_bid`, `best_ask` |
| `last_trade_price` | 成交执行 | `price`, `side`, `size`, `fee_rate_bps` |
| `tick_size_change` | 价格超过 >0.96 或 <0.04 | `old_tick_size`, `new_tick_size` |
| `best_bid_ask` | 最优买卖价变化 | `best_bid`, `best_ask`, `spread` |
| `new_market` | 市场创建 | `question`, `assets_ids`, `outcomes` |
| `market_resolved` | 市场结算 | `winning_asset_id`, `winning_outcome` |

`best_bid_ask`、`new_market` 和 `market_resolved` 需要在订阅消息中设置 `custom_feature_enabled: true`。

`tick_size_change` 事件对交易机器人至关重要。如果最小价格变动单位发生变化而你继续使用旧的值，你的订单将被拒绝。

---

## 下一步

## 下单

使用订单簿数据创建和提交订单

## 获取市场数据

查找你想交易的市场的 token ID
