---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.polymarket.us/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.polymarket.us/llms.txt
> Use this file to discover all available pages before exploring further.

# Orders API Overview

> Create, cancel, and manage orders

# Orders API

The Orders API provides order entry and management capabilities for trading on markets.

> [!NOTE]
>
> [YES-book limit orders](#yes-book-limit-orders) use BID/ASK and YES prices through Orders v2.

> [!WARNING]
>
> **Authentication Required**
>
> All Orders API endpoints require API key authentication. See the [Authentication guide](https://docs.polymarket.us/api/authentication.md) for details on signing requests.

## Base URL

```
https://api.polymarket.us
```

## Endpoints

### Order Entry

| Method | Endpoint | Description |
| - | - | - |
| `POST` | `/v1/orders` | Create a new order |
| `POST` | `/v2/orders` | Create a YES-book limit order |
| `POST` | `/v1/order/preview` | Preview order before submission |
| `POST` | `/v1/order/close-position` | Close an existing position |

### Order Query

| Method | Endpoint | Description |
| - | - | - |
| `GET` | `/v1/orders/open` | Get all open orders |
| `GET` | `/v2/orders/open` | Get open orders in the YES-book format |
| `GET` | `/v1/order/{orderId}` | Get a specific order by ID |
| `GET` | `/v2/order/{orderId}` | Get an order in the YES-book format |

### Order Management

| Method | Endpoint | Description |
| - | - | - |
| `POST` | `/v1/order/{orderId}/modify` | Modify an existing order |
| `POST` | `/v2/order/{orderId}/modify` | Modify an existing order |
| `POST` | `/v1/order/{orderId}/cancel` | Cancel a specific order |
| `POST` | `/v1/orders/open/cancel` | Cancel all open orders |

### Batched Operations

Up to 20 orders per call.

| Method | Endpoint | Description |
| - | - | - |
| `POST` | `/v1/orders/batched` | Create up to 20 orders in a single request |
| `POST` | `/v1/orders/batched/cancel` | Cancel up to 20 specific orders by ID |
| `POST` | `/v1/orders/batched/modify` | Modify up to 20 existing orders (each forwarded to the exchange as a cancel-replace) |

Note: `/v1/orders/open/cancel` submits cancellations for **all** of your open orders (optionally filtered by market). Use `/v1/orders/batched/cancel` when you want to cancel a specific list of order IDs.

> [!WARNING]
>
> **Cancellation responses do not confirm final state.**
>
> * A successful `/v1/orders/open/cancel` response lists orders accepted for asynchronous cancellation. If it returns an error, some cancels may still have been accepted; reconcile open orders and the private order stream before retrying.
> * Gateway validation is atomic: if any entry fails request-shape checks (missing `orderId`, batch > 20, etc.), the whole batch is rejected with `400`.
> * The exchange processes entries independently. An unknown `orderId` in a batched cancel or modify is silently ignored.
> * `canceledOrderIds` and `modifiedOrderIds` echo the request; they do not certify that each ID was acted on. For real outcomes, subscribe to the [Private WebSocket order stream](https://docs.polymarket.us/api-reference/websocket/private.md) and watch for `EXECUTION_TYPE_REPLACE`, `EXECUTION_TYPE_CANCELED`, and `EXECUTION_TYPE_REJECTED`.
> * `createdOrderIds` from `/v1/orders/batched` are real exchange-assigned IDs, but per-order accept/fill/reject events still come via the order stream.

## Order Types

All enum values are passed as **strings** in the request body:

| Value | Description |
| - | - |
| `ORDER_TYPE_LIMIT` | Limit order at specified price |
| `ORDER_TYPE_MARKET` | Market order executed at best available price |

**Example:**

```json theme={null}
{
  "type": "ORDER_TYPE_LIMIT"
}
```

## Order Intent

Orders require an intent indicating position direction. Pass these as **string** values:

| Value | Description |
| - | - |
| `ORDER_INTENT_BUY_LONG` | Buy YES contracts (go long on Yes outcome) |
| `ORDER_INTENT_SELL_LONG` | Sell YES contracts (close long Yes position) |
| `ORDER_INTENT_BUY_SHORT` | Buy NO contracts (go long on No outcome) |
| `ORDER_INTENT_SELL_SHORT` | Sell NO contracts (close long No position) |

**Example - Buy NO contracts:**

```json theme={null}
{
  "marketSlug": "your-market-slug",
  "type": "ORDER_TYPE_LIMIT",
  "price": { "value": "0.45", "currency": "USD" },
  "quantity": 10,
  "tif": "TIME_IN_FORCE_GOOD_TILL_CANCEL",
  "intent": "ORDER_INTENT_BUY_SHORT"
}
```

### Alternative: Outcome Side + Action

Instead of `intent`, you can specify the equivalent `outcomeSide` + `action` pair. Both forms are accepted on `CreateOrder` and the batched variants. If both are sent, `outcomeSide`+`action` wins.

| `outcomeSide` | `action` | Equivalent `intent` |
| - | - | - |
| `OUTCOME_SIDE_YES` | `ORDER_ACTION_BUY` | `ORDER_INTENT_BUY_LONG` |
| `OUTCOME_SIDE_YES` | `ORDER_ACTION_SELL` | `ORDER_INTENT_SELL_LONG` |
| `OUTCOME_SIDE_NO` | `ORDER_ACTION_BUY` | `ORDER_INTENT_BUY_SHORT` |
| `OUTCOME_SIDE_NO` | `ORDER_ACTION_SELL` | `ORDER_INTENT_SELL_SHORT` |

**Example: same "buy NO contracts" order, expressed with outcomeSide + action:**

```json theme={null}
{
  "marketSlug": "your-market-slug",
  "type": "ORDER_TYPE_LIMIT",
  "price": { "value": "0.45", "currency": "USD" },
  "quantity": 10,
  "tif": "TIME_IN_FORCE_GOOD_TILL_CANCEL",
  "outcomeSide": "OUTCOME_SIDE_NO",
  "action": "ORDER_ACTION_BUY"
}
```

The `Order` returned by `GET /v1/order/{orderId}` and `GET /v1/orders/open` includes both `intent` and `outcomeSide`+`action`, so you can read whichever you prefer. The price-vs-side rules below apply to both forms.

### Understanding Price with Order Intent

Only the long side (YES) is directly tradable. The short side (NO) is synthetic exposure created through positions in the long side. The `price.value` field always represents the long side's price, regardless of which order intent you use. In the market slug, the first team is always the long/YES side and the second team is the short/NO side. A common mistake is attempting to buy both YES at 0.60 and NO at 0.40, which causes a self-match error. Since YES and NO prices must sum to \$1.00, buying NO at 0.40 is equivalent to buying YES at 0.60 - you're placing two buy orders at the same price level on the same instrument. If you want exposure to both sides, use different price levels (e.g., buy YES at 0.55 and buy NO at 0.50).

**Example:** For market `aec-cbb-usc-iowa-2026-01-28`:

* YES (long side) = USC
* NO (short side) = Iowa
* `price.value` always refers to USC's price

**How This Affects Your Orders:**

| You Want To | Order Intent | price.value |
| - | - | - |
| Buy USC at 0.83 | ORDER\_INTENT\_BUY\_LONG | 0.83 |
| Sell USC at 0.83 | ORDER\_INTENT\_SELL\_LONG | 0.83 |
| Buy Iowa at 0.83 | ORDER\_INTENT\_BUY\_SHORT | 0.17 |
| Sell Iowa at 0.83 | ORDER\_INTENT\_SELL\_SHORT | 0.17 |

In binary markets, YES and NO are inverses: buying NO at 0.83 is equivalent to buying YES at 0.17 (1.00 - 0.83). Since `price.value` always represents the YES side, you must set it to 0.17 when trading Iowa (NO) at 0.83. To trade the NO side at any price X, set `price.value = 1.00 - X`.

## Price Validation

Orders must have `price.value` between 0.01 and 0.99 (the exchange's absolute price limits).

**Invalid prices (below 0.01 or above 0.99) are restricted at the exchange level.** Since the order is sent to the exchange, you will still receive an orderID, but the order will never fill because it gets rejected during validation.

**Example:**

```json theme={null}
{
  "price": {"value": "45", "currency": "USD"}  // Invalid - will receive orderID but order rejected
}
```

Always validate price bounds client-side before submission to avoid unnecessary orderIDs for rejected orders.

If `price.value` or `cashOrderQty` is too large to process (for example, a 20-digit number), the order is rejected right away with a `400` error and no orderID.

### Quantity and Tick Size by Market

Markets can differ in both minimum order quantity and minimum price increment. Read these fields from the market response before submitting or modifying an order:

| Market field | Use |
| - | - |
| `minimumTradeQty` | Smallest valid `quantity`, expressed in contracts. A value of `0.01` means 1% of a contract. |
| `orderPriceMinTickSize` | Smallest valid `price.value` increment. A value of `0.005` means half-cent ticks. |

The `quantity` field on order requests and order responses is a number and can contain decimals for partial-contract markets. Submit `quantity` and `price.value` already aligned to the market's `minimumTradeQty` and `orderPriceMinTickSize`.

* **Quantity:** extra decimals may be cut off. For example, on a market with `minimumTradeQty: 0.01`, a `quantity` of `0.015` is accepted and becomes `0.01`.
* **Price:** extra decimals are never rounded. A price that doesn't match the market's tick size is rejected.

## Order Side

The order side indicates buy or sell direction:

| Value | Description |
| - | - |
| `ORDER_SIDE_BUY` | Buy order |
| `ORDER_SIDE_SELL` | Sell order |

## Order States

Orders progress through these states:

```
PENDING_NEW → PARTIALLY_FILLED → FILLED
                    ↓
                CANCELED / REJECTED / EXPIRED
```

| State | Value | Description |
| - | - | - |
| `ORDER_STATE_PENDING_NEW` | 7 | Order received, not yet processed by matching engine |
| `ORDER_STATE_NEW` | 0 | Order accepted by matching engine and resting on the book |
| `ORDER_STATE_PENDING_REPLACE` | 8 | Modify request received, not yet processed |
| `ORDER_STATE_PENDING_CANCEL` | 9 | Cancel request received, not yet processed |
| `ORDER_STATE_PENDING_RISK` | 10 | Order pending risk approval |
| `ORDER_STATE_PARTIALLY_FILLED` | 1 | Order partially executed |
| `ORDER_STATE_FILLED` | 2 | Order fully executed |
| `ORDER_STATE_CANCELED` | 3 | Order canceled |
| `ORDER_STATE_REPLACED` | 4 | Order replaced via modify (cancel-replace) |
| `ORDER_STATE_REJECTED` | 5 | Order rejected by exchange |
| `ORDER_STATE_EXPIRED` | 6 | Order expired (GTD orders) |

## Time in Force

| Value | Description |
| - | - |
| `TIME_IN_FORCE_DAY` | DAY - Expires at the end of the trading day |
| `TIME_IN_FORCE_GOOD_TILL_CANCEL` | GTC - Remains active until filled or canceled |
| `TIME_IN_FORCE_GOOD_TILL_DATE` | GTD - Expires at specified `goodTillTime` |
| `TIME_IN_FORCE_IMMEDIATE_OR_CANCEL` | IOC - Fills immediately available quantity, cancels rest |
| `TIME_IN_FORCE_FILL_OR_KILL` | FOK - Must fill entirely or cancel completely |

> [!WARNING]
>
> **DAY orders do not automatically cancel at 5pm during trade day rolls.**
>
> The Exchange team is working on improving the DAY order types performance. While the Exchange makes improvement, DAY orders will not automatically cancel at 5pm during trade day rolls. Please use GTD orders with the desired timestamp. GTD orders will remain functional with the good-til-time specified.

## Manual Order Indicator

Required to indicate whether the order is placed by a human or automated system:

| Value | Description |
| - | - |
| `MANUAL_ORDER_INDICATOR_MANUAL` | Order placed manually by a user |
| `MANUAL_ORDER_INDICATOR_AUTOMATIC` | Order placed by an automated trading system |

## Execution Types

Execution events returned in synchronous order responses:

| Value | Description |
| - | - |
| `EXECUTION_TYPE_NEW` | Order accepted (new working order confirmation) |
| `EXECUTION_TYPE_PARTIAL_FILL` | Order partially filled |
| `EXECUTION_TYPE_FILL` | Order fully filled |
| `EXECUTION_TYPE_CANCELED` | Order canceled |
| `EXECUTION_TYPE_REPLACE` | Order replaced/modified |
| `EXECUTION_TYPE_REJECTED` | Order rejected |
| `EXECUTION_TYPE_EXPIRED` | Order expired |
| `EXECUTION_TYPE_DONE_FOR_DAY` | Order done for the trading day |

## Order Reject Reasons

If an order is rejected, the reason will be one of:

| Value | Description |
| - | - |
| `ORD_REJECT_REASON_EXCHANGE_OPTION` | Generic exchange-defined reason (used when no more specific code applies) |
| `ORD_REJECT_REASON_UNKNOWN_MARKET` | Unknown or invalid market |
| `ORD_REJECT_REASON_EXCHANGE_CLOSED` | Exchange/market is closed |
| `ORD_REJECT_REASON_INCORRECT_QUANTITY` | Invalid quantity |
| `ORD_REJECT_REASON_INVALID_PRICE_INCREMENT` | Price not on valid increment |
| `ORD_REJECT_REASON_INCORRECT_ORDER_TYPE` | Invalid order type for market |
| `ORD_REJECT_REASON_PRICE_OUT_OF_BOUNDS` | Price outside valid range |
| `ORD_REJECT_REASON_NO_LIQUIDITY` | No liquidity for market order |
| `ORD_REJECT_REASON_INSUFFICIENT_CREDIT_LIMIT` | Insufficient buying power for the order |

## Slippage Tolerance

For market orders or close position orders, you can specify slippage tolerance:

```json theme={null}
{
  "slippageTolerance": {
    "currentPrice": { "value": "0.50", "currency": "USD" },
    "ticks": 5
  }
}
```

| Field | Type | Description |
| - | - | - |
| `currentPrice` | Amount | Reference price for slippage calculation |
| `bips` | integer | Slippage tolerance in basis points (1 bip = 0.01%) |
| `ticks` | integer | Slippage tolerance in price ticks (takes priority over bips) |

### Default Values

`slippageTolerance` is optional and defaults to:

* **Market orders**: Unlimited (no slippage protection by default)
* **Limit orders**: Not applicable (price is fixed)

Slippage tolerance defines the maximum price movement you'll accept. For example, if you submit a market order to buy at current price 0.50 with `ticks: 5`, the order will reject if the best ask moves above 0.55 before execution.

> [!TIP]
>
> **Real-Time Order Updates**
>
> After submitting orders via REST, use the [WebSocket Private Stream](https://docs.polymarket.us/api-reference/websocket/private.md) to receive real-time updates on order status, fills, and cancellations.

## Idempotency and Ambiguous Retries

Send the `Idempotency-Key` header with every `POST /v1/orders` request. The value must be non-empty and no more than 255 bytes. Generate a new value for each new placement intent, and reuse the same value only when retrying that same order request.

> [!WARNING]
>
> Earlier versions of this page said to send `idempotencyKey`. The Retail API ignores that spelling, so those requests got no retry protection. Use `Idempotency-Key`.

After a successful placement, the API retains the response for 24 hours and returns that recorded response when the same authenticated user retries with the same key. A concurrent retry while the original request is still processing can return `ABORTED`; wait briefly and retry with the same key.

If a request has an ambiguous outcome, do not immediately submit the order with a new key. Retry with the same key and reconcile the original attempt through the [Private WebSocket order stream](https://docs.polymarket.us/api-reference/websocket/private.md), `GET /v1/orders/open`, and recent fills before deciding whether to place a new order.

## Complete Create Order Example

```json theme={null}
{
  "marketSlug": "your-market-slug",
  "type": "ORDER_TYPE_LIMIT",
  "price": {
    "value": "0.555",
    "currency": "USD"
  },
  "quantity": 0.5,
  "tif": "TIME_IN_FORCE_GOOD_TILL_CANCEL",
  "intent": "ORDER_INTENT_BUY_LONG",
  "manualOrderIndicator": "MANUAL_ORDER_INDICATOR_MANUAL",
  "participateDontInitiate": false
}
```

## Rate Limits

The API enforces a global rate limit of **20 requests per second** per API key across all endpoints.

> [!WARNING]
>
> **Rate Limit Exceeded**
>
> When rate limits are exceeded, the API returns HTTP status `429 Too Many Requests`.

**Notes:**

* Rate limits are enforced at the edge (Cloudflare) before requests reach the API
* Limits are applied per API key
* Implement exponential backoff and request throttling in your application

## Best Practices

1. **Use string enum values** - All enums are passed as strings (e.g., `"ORDER_TYPE_LIMIT"`, not `1`)
2. **Use WebSocket for updates** - Subscribe to order updates instead of polling
3. **Preview before submit** - Use the preview endpoint for order validation
4. **Handle rejects** - Implement proper error handling for rejected orders
5. **Use asynchronous execution for limit orders** - For market-making and resting limit orders, avoid `synchronousExecution: true` as it can wait up to the server's five-second maximum for final order state. A lower positive `maxBlockTime` shortens that wait; values above five seconds are capped. Instead, submit orders asynchronously (the default) and use the private order stream or `GET /v1/order/{orderId}` to check status. Only use synchronous execution for immediately-fillable orders where you need to wait for fill confirmation.
6. **Specify manual order indicator** - Required for regulatory compliance
7. **Respect rate limits** - Implement request throttling to stay within rate limits and avoid 429 errors

## YES-book limit orders

### Price and direction

| Side | Exchange action | Limit |
| - | - | - |
| `BID` | Buy YES | Maximum YES price you will pay |
| `ASK` | Sell YES | Minimum YES price you will receive |

> [!WARNING]
>
> ASK and BID orders change your net position. An ASK first reduces any long YES position, then opens a short one. A BID first reduces a short position, then opens a long one.

### Trading NO

Prices are always YES prices, including `price.value`, `avgPx` and `lastPx`.

| NO trade at price `q` | `side` | `price.value` |
| - | - | - |
| Buy NO | `ASK` | `1 - q` |
| Sell NO | `BID` | `1 - q` |

For `q = 0.83`, use `price.value: "0.17"` in both cases.

* **Positions.** A NO holding has a negative `netPositionDecimal` in [positions](https://docs.polymarket.us/api-reference/portfolio/overview.md#position-fields). Buying NO while holding YES sells the YES first.
* **Fills.** The NO price per share is `1 - lastPx.value`, before fees. A YES fill at `0.1700` corresponds to NO at `0.83`.
* **Order book.** Resting NO buys appear as YES `offers` at `1 - q`.
* **Self-match.** Avoid placing a BID at or above your own ASK. Buying YES at `0.60` and NO at `0.40` places opposing orders at the same YES price.
* **From v1.** `ORDER_INTENT_BUY_SHORT` becomes `ASK` and `ORDER_INTENT_SELL_SHORT` becomes `BID`, keeping the YES `price.value`.

### Create a limit order

Orders are limits sized in shares. The exchange checks your credit and trading eligibility for the full quantity.

Create waits for the exchange within the server's wait limit. If the exchange rejects the order during that wait, the POST returns HTTP 400, including for insufficient funds.

Send `quantity` as a positive decimal string matching the market's share increment. Create and modify submit the validated share quantity exactly.

**Bid at a maximum YES price of 0.17:**

```json theme={null}
{
  "marketSlug": "your-market-slug",
  "side": "BID",
  "price": { "value": "0.17", "currency": "USD" },
  "quantity": "10"
}
```

Send this body to `POST /v2/orders`. Use API-key authentication and sign the **v2 path**.

**Ask at a minimum YES price of 0.05:**

```json theme={null}
{
  "marketSlug": "your-market-slug",
  "side": "ASK",
  "price": { "value": "0.05", "currency": "USD" },
  "quantity": "10",
  "time_in_force": "TIME_IN_FORCE_GOOD_TILL_CANCEL",
  "post_only": true
}
```

Set `post_only` to require maker-only execution. An order that would take liquidity returns HTTP 400 with `POST_ONLY_WOULD_CROSS` in the `reason` of an `ErrorInfo` entry in `details`. Post-only orders require GTC or GTD.

Prices must be greater than 0 and less than 1, in USD and on the market's tick size. A missing or invalid `side` returns HTTP 400.

Omitting `time_in_force` selects `TIME_IN_FORCE_GOOD_TILL_CANCEL`. For `TIME_IN_FORCE_GOOD_TILL_DATE`, set `expiration_time_ms` to a whole Unix millisecond value, such as `1798761600000` for January 1, 2027 at midnight UTC. You can send a JSON integer or its quoted equivalent. Fractional values return HTTP 400. Other lifetimes reject a supplied expiry.

`TIME_IN_FORCE_FILL_OR_KILL` requires the full quantity to fill immediately. If an order expires without a fill, create returns HTTP 409 with `FOK_NOT_FILLED` in an `ErrorInfo` detail. A zero-fill IOC returns HTTP 200. When FOK is disabled, create and modify return HTTP 400 with the message `FOK orders are disabled`.

#### Placement responses and retries

HTTP 200 means the exchange accepted the order. The request waits up to 5 seconds for the order to fill, expire or be canceled, and `executions` lists the order's events up to then: its acknowledgement, any fills and its final state. An order still resting when the wait ends returns with its events so far. If the order's events could not be read in time, the response has the `id`, an empty `executions` list and `pending: true`. Use `GET /v2/order/{orderId}` or watch the private order stream for the outcome. Stream rejections use `execution.order.state: "ORDER_STATE_REJECTED"`, with the reason in `execution.orderRejectReason` and `execution.text`.

Send an `Idempotency-Key` with each placement. After an `ORDER_OUTCOME_UNKNOWN` error, a timeout or a lost connection, reconcile by order ID before retrying with the same key.

### Modify and reconcile

Modify uses the exchange order's BID or ASK side, including for orders created through v1. Send a new YES price and a new total quantity, including shares already filled.

```json theme={null}
{
  "marketSlug": "your-market-slug",
  "price": { "value": "0.17", "currency": "USD" },
  "quantity": "12",
  "time_in_force": "TIME_IN_FORCE_GOOD_TILL_CANCEL"
}
```

Send it to `POST /v2/order/{orderId}/modify`. Specify `time_in_force` for every replacement. Set `post_only` to require maker-only execution. For `TIME_IN_FORCE_GOOD_TILL_DATE`, also set `good_till_time_ms` to a whole Unix millisecond value using the same format as `expiration_time_ms`. Reconcile the order to confirm the replacement, including after timeout or unavailable responses.

### Order and execution responses

`GET /v2/order/{orderId}` returns one of your orders. `GET /v2/orders/open` returns your open orders; use `slugs` or `eventIds` to filter them.

Both reads return `side`, YES limit and average prices, decimal strings for total, filled and remaining shares, state, lifetime, timestamps and collected commissions. Orders created through v1 return in the same format. The response field `time_in_force` reports the order lifetime.

Synchronous create responses can include executions, each with an order snapshot. A fill at 0.17 appears as `lastPx.value="0.1700"`.

All v2 order and execution timestamps use whole Unix milliseconds. JSON responses return them as quoted integers, for example `"transact_time_ms": "1798761600123"`. Sub-millisecond precision is dropped. The response omits timestamps that are unavailable.

### Using v2 with v1

Cancel orders through `/v1/order/{orderId}/cancel`, `/v1/orders/open/cancel`, or batched cancellation. Private WebSocket updates use the v1 order shape. The TypeScript and Python SDKs support v1 orders. Idempotency keys are per user and shared across v1 and v2.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.