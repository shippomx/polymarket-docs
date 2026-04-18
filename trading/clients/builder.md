# Builder 方法

> 使用 Builder API 凭证查询订单和交易的方法。

## 客户端初始化

Builder 方法需要客户端使用单独的 builder 配置进行初始化，凭证从 [Polymarket.com](https://polymarket.com/settings?tab=builder) 获取，并使用 `@polymarket/builder-signing-sdk` 包。

## 本地 Builder 凭证

```typescript
import { ClobClient } from "@polymarket/clob-client";
import { BuilderConfig, BuilderApiKeyCreds } from "@polymarket/builder-signing-sdk";

const builderConfig = new BuilderConfig({
  localBuilderCreds: new BuilderApiKeyCreds({
    key: process.env.BUILDER_API_KEY,
    secret: process.env.BUILDER_SECRET,
    passphrase: process.env.BUILDER_PASS_PHRASE,
  }),
});

const clobClient = new ClobClient(
  "https://clob.polymarket.com",
  137,
  signer,
  apiCreds, // 用户通过 L1 认证获取的 API 凭证
  signatureType,
  funderAddress,
  undefined,
  false,
  builderConfig
);
```

```python
from py_clob_client.client import ClobClient
from py_builder_signing_sdk.config import BuilderConfig, BuilderApiKeyCreds
import os

builder_config = BuilderConfig(
    local_builder_creds=BuilderApiKeyCreds(
        key=os.getenv("BUILDER_API_KEY"),
        secret=os.getenv("BUILDER_SECRET"),
        passphrase=os.getenv("BUILDER_PASS_PHRASE"),
    )
)

clob_client = ClobClient(
    host="https://clob.polymarket.com",
    chain_id=137,
    key=os.getenv("PRIVATE_KEY"),
    creds=creds, # 用户通过 L1 认证获取的 API 凭证
    signature_type=signature_type,
    funder=funder,
    builder_config=builder_config
)
```

## 远程 Builder 签名

```typescript
import { ClobClient } from "@polymarket/clob-client";
import { BuilderConfig } from "@polymarket/builder-signing-sdk";

const builderConfig = new BuilderConfig({
  remoteBuilderConfig: { url: "http://localhost:3000/sign" }
});

const clobClient = new ClobClient(
  "https://clob.polymarket.com",
  137,
  signer,
  apiCreds, // 用户通过 L1 认证获取的 API 凭证
  signatureType,
  funder,
  undefined,
  false,
  builderConfig
);
```

```python
from py_clob_client.client import ClobClient
from py_builder_signing_sdk.config import BuilderConfig, RemoteBuilderConfig
import os

builder_config = BuilderConfig(
    remote_builder_config=RemoteBuilderConfig(
        url="http://localhost:3000/sign"
    )
)

clob_client = ClobClient(
    host="https://clob.polymarket.com",
    chain_id=137,
    key=os.getenv("PRIVATE_KEY"),
    creds=creds, # 用户通过 L1 认证获取的 API 凭证
    signature_type=signature_type,
    funder=funder,
    builder_config=builder_config
)
```

有关 builder 签名的更多信息，请参阅 [订单归因](https://docs.polymarket.com/trading/orders/attribution)。

---

## 方法

---

### getOrder

通过订单 ID 使用 builder 认证获取特定订单的详细信息。当从配置了 builder 的客户端调用时，请求将使用 builder 请求头进行认证，并返回归属于该 builder 的订单。

```typescript
async getOrder(orderID: string): Promise<OpenOrder>
```

当存在 `BuilderConfig` 时，客户端会自动发送 builder 请求头。如果 builder 认证不可用，则会回退到标准 L2 请求头。

```typescript
const order = await clobClient.getOrder("0xb816482a...");
console.log(order);
```

```python
order = clob_client.get_order("0xb816482a...")
print(order)
```

---

### getOpenOrders

获取归属于该 builder 的所有未完成订单。当从配置了 builder 的客户端调用时，返回的是通过该 builder 下的订单，而非认证用户拥有的订单。

```typescript
async getOpenOrders(
  params?: OpenOrderParams,
  only_first_page?: boolean,
): Promise<OpenOrder[]>
```

**参数**

| 参数 | 说明 |
| --- | --- |
| `id` | 可选。按订单 ID 筛选。 |
| `market` | 可选。按市场条件 ID 筛选。 |
| `asset_id` | 可选。按 token ID 筛选。 |

```typescript
// 获取该 builder 的所有未完成订单
const orders = await clobClient.getOpenOrders();

// 按市场筛选
const marketOrders = await clobClient.getOpenOrders({
  market: "0xbd31dc8a...",
});
```

---

### getBuilderTrades

检索归属于您的 builder 账户的所有交易。使用此方法可追踪哪些交易是通过您的平台路由的。

```typescript
async getBuilderTrades(
  params?: TradeParams,
): Promise<BuilderTradesPaginatedResponse>
```

**参数 (`TradeParams`)**

| 参数 | 说明 |
| --- | --- |
| `id` | 可选。按交易 ID 筛选。 |
| `maker_address` | 可选。按 maker 地址筛选。 |
| `market` | 可选。按市场条件 ID 筛选。 |
| `asset_id` | 可选。按资产（token）ID 筛选。 |
| `before` | 可选。返回此游标值之前创建的交易。 |
| `after` | 可选。返回此游标值之后创建的交易。 |

**响应 (`BuilderTradesPaginatedResponse`)**

| 字段 | 说明 |
| --- | --- |
| `data` | 归属于该 builder 账户的交易数组。 |
| `next_cursor` | 用于获取下一页结果的游标字符串。 |
| `limit` | 每页返回的最大交易数。 |
| `count` | 本次响应中返回的交易总数。 |

**`BuilderTrade` 字段**

| 字段 | 说明 |
| --- | --- |
| `id` | 交易的唯一标识符。 |
| `type` | 交易类型。 |
| `taker_order_id` | 与此交易关联的 taker 订单哈希。 |
| `builder` | 归因此交易的 builder 地址。 |
| `market` | 此交易所属市场的条件 ID。 |
| `asset_id` | 交易资产的 token ID。 |
| `side` | 交易方向（例如 BUY 或 SELL）。 |
| `size` | 交易的份额数量。 |
| `price` | 交易执行价格。 |
| `status` | 交易的当前状态。 |
| `outcome` | 与交易资产关联的结果标签。 |
| `outcome_index` | 结果在市场中的索引。 |
| `owner` | 订单所有者（taker）的地址。 |
| `maker_address` | 交易中 maker 的地址。 |
| `transaction_hash` | 交易的链上交易哈希。 |
| `match_time` | 交易撮合的时间戳。 |
| `bucket_index` | 用于交易分组的桶索引。 |
| `fee_rate_bps` | 以份额计价的交易手续费。 |
| `fee_amount_usdc` | 以 USDC 计价的交易手续费。 |
| `error` | 可选。如果交易遇到问题则为错误信息，否则为 null。 |
| `created_at` | 交易记录创建的时间戳，如不可用则为 null。 |
| `updated_at` | 交易记录最后更新的时间戳，如不可用则为 null。 |

---

### revokeBuilderApiKey

撤销用于认证当前请求的 builder API 密钥。撤销后，该密钥将无法再用于 builder 认证请求。

```typescript
async revokeBuilderApiKey(): Promise<any>
```

返回撤销请求的响应。

---

## 另请参阅

- [Builders 计划](https://docs.polymarket.com/trading/builders) — 了解 Builders 计划及其权益。
- [订单归因](https://docs.polymarket.com/trading/orders/attribution) — 将订单归因到您的 builder 账户。
- [L2 方法](https://docs.polymarket.com/trading/clients/l2) — 使用 API 凭证下单和管理订单。
- [免 Gas 交易](https://docs.polymarket.com/trading/gasless) — 无需支付 gas 费用即可执行链上操作。
