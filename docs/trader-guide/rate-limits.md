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

# Rate Limits

> API rate limits and best practices for integration

The Polymarket US API enforces rate limits to ensure fair usage and system stability. All limits are **per participant firm** unless stated otherwise.

> [!NOTE]
>
> **A new six-tier rate-limit ladder takes effect on December 1, 2026.** Your tier is set by your trailing 30-day [order-book volume share](#how-volume-share-is-measured). Firms whose tier gives them higher limits get them on December 1. Firms that hold FIX today are placed on their share over the 30 days ending **December 15, 2026**; firms below **0.075%** then are placed in Tier 1 and lose FIX access.

## Rate-Limit Tiers

Every firm is placed in one tier, set by your [volume share](#how-volume-share-is-measured). Your tier sets your REST and unary gRPC order-entry limits, your FIX order-entry rate per session, and how many FIX sessions you can hold. RFQ quoting has its own [RFQ tiers](#rfq-rate-limit-tiers).

| Tier | Earn at volume share | Keep at volume share |
| - | -: | -: |
| Tier 6 | 1.0% | 0.8% |
| Tier 5 | 0.5% | 0.4% |
| Tier 4 | 0.25% | 0.2% |
| Tier 3 | 0.125% | 0.1% |
| Tier 2 | 0.075% | 0.06% |
| Tier 1 | None | None |

## Institutional Order Entry

REST and unary gRPC order-entry limits are set by your tier:

| Tier | `InsertOrder` and `CancelReplaceOrder` | `CancelOrder` |
| - | -: | -: |
| Tier 6 | 1,000 req/sec | 3,000 req/sec |
| Tier 5 | 600 req/sec | 1,800 req/sec |
| Tier 4 | 400 req/sec | 1,200 req/sec |
| Tier 3 | 200 req/sec | 600 req/sec |
| Tier 2 | 100 req/sec | 300 req/sec |
| Tier 1 | 30 req/sec | 90 req/sec |

Batch order methods are the same in every tier:

| Method | Limit | Maximum operations per request |
| - | -: | -: |
| `InsertOrderList` | 50 req/sec | 20 orders |
| `CancelOrderList` | 50 req/sec | 20 cancels |
| `CancelReplaceOrderList` | 50 req/sec | 20 replacements |

Each method has its own per-firm rate-limit bucket. Methods displaying the same limit do not share that allowance. Each bucket's capacity equals the published per-second rate and replenishes continuously at that rate. These limits are not averaged over a 1-minute window.

Each batch order request counts once toward that method's rate limit, regardless of the number of operations in the request.

## FIX Protocol

| Tier | Order entry, per session | Max order-entry sessions | Max market-data sessions | Max drop-copy sessions |
| - | -: | -: | -: | -: |
| Tier 6 | 1,000 msg/sec | 8 | 10 | 5 |
| Tier 5 | 800 msg/sec | 5 | 8 | 4 |
| Tier 4 | 600 msg/sec | 3 | 5 | 3 |
| Tier 3 | 400 msg/sec | 2 | 3 | 2 |
| Tier 2 | 200 msg/sec | 1 | 1 | 1 |
| Tier 1 | No FIX | None | None | None |

Market-data and drop-copy sessions are limited to 150 msg/sec per session in every tier.

From Tier 2, you can request FIX sessions up to your tier's maximum using the FIX request form.

FIX limits are configured for each firm's sessions and enforced separately per session on inbound application messages. The exchange can update a session's limit live without disconnecting it.

Each session's limit is checked over a **rolling 1-second window**, not a calendar second or a 1-minute average. You can send up to your session's limit within that window. Heartbeats and other FIX admin messages do not count toward the limit.

The window is measured when the gateway processes each message, not by `SendingTime (52)`, so network or session backlogs can bunch messages together; leave headroom below your limit.

Exceeding the limit starts a **3-second lock** under the current production policy. During the lock, further application messages on that session are rejected with [Business Message Reject (35=j)](https://docs.polymarket.us/institutional/fix-api/fix-reject-reasons.md#business-message-reject-35j), with Text (58) containing `Message rate limit throttled for session`, even if your rate has dropped below the limit. Wait at least 3 seconds after the initial rejection before retrying. A live rate change does not clear an active lock.

## REST API

### Query / Report Endpoints

Each default per-firm limit is a leaky bucket, where rate is the refill in requests per second and burst is the bucket capacity. That bucket is shared across all of the firm's connections and API keys. Shared endpoint and exchange-wide limits also apply, so requests can be throttled before reaching the per-firm rate or burst capacity.

| Endpoint | Default per-firm limit (rate, burst) | Notes |
| - | - | - |
| `SearchOrders` | 5 req/s, burst 10 | Use filters to narrow results |
| `SearchExecutions` | 2 req/s, burst 3 | Use filters to narrow results |
| `GetTradeStats` | 1 req/s, burst 60 | Heavy aggregation query |
| `ListInstruments` | 5 req/s, burst 800 | RefDataAPI (`POST /v1/refdata/instruments`). Shared limits can reduce the effective burst; cache client-side |
| `GetInstrumentSettlement` | 10 req/s, burst 10 | Final settlement lookup; poll after termination, not continuously |

The separate unary gRPC method `MarketDataAPI/ListInstruments` has a default per-firm limit of 10 req/s, burst 10. It has no REST mapping.

`SearchTrades`, `GetTrade`, `ListSymbols`, `GetBBO`, and `GetOrderBook` have shared endpoint limits, and the general per-firm and per-firm-per-endpoint defaults also apply. Cache responses you will reuse, and prefer streaming when you need real-time data.

### Combos Endpoints

Combos endpoints have these per-firm limits:

| Endpoint | Default per-firm limit (rate, burst) | Notes |
| - | - | - |
| `GetCombos` | 100 req/s, burst 100 | Exact combo lookup |
| `CreateCombo` | 1 req/s, burst 1 | Create or retrieve a canonical combo |

### Public (Unauthenticated) Endpoints

| Limit | Value |
| - | - |
| Max requests per second | 20 per IP |

## gRPC Streaming

Unary gRPC order-entry calls use the [Institutional Order Entry](#institutional-order-entry) limits above. The limits in this section apply to streaming connections.

| Setting | Value |
| - | - |
| Max concurrent streams per firm | 20 |
| Ingress message rate (per firm, across all streams) | 100 msg/sec |
| `StreamRFQEvents` new stream opens per firm | 1/sec |
| Egress (server to client) | Unlimited |

Ingress rate is averaged over a 1-minute window, allowing short bursts. Exceeding the average limit will result in throttled or rejected messages. This limit applies to all participants.

The `StreamRFQEvents` limit is checked only when opening a stream. It does not limit server-pushed RFQ or quote events on an established stream.

## RFQ Endpoints

The institutional `polymarket.v1.RFQAPI` endpoints have these per-firm limits, shared across REST and unary gRPC requests:

| Endpoint | Limit | Notes |
| - | - | - |
| `GetRFQUserID` | 1 req/sec | RFQ user ID lookup |
| `GetRFQs` | 10 req/sec | Prefer `StreamRFQEvents` for live RFQ changes |
| `GetQuotes` | 10 req/sec | Prefer `StreamRFQEvents` for live quote changes |
| `GetRFQTrades` | 10 req/sec | [Original RFQ fill history](https://docs.polymarket.us/institutional/rfqs/overview.md#query-rfq-trades) |
| `CreateRFQ` | 1 req/sec | RFQ creation |
| `DeleteRFQ` | 100 req/sec | Close an open RFQ |
| `CreateQuote` | 400–2,000 req/sec | Quote creation; determined by RFQ tier |
| `DeleteQuote` | 400–2,000 req/sec | Quote deletion; determined by RFQ tier |
| `AcceptQuote` | 100 req/sec | Quote acceptance |
| `ConfirmQuote` | 100 req/sec | Last-look quote confirmation |

Each row above has a separate per-firm endpoint bucket with one second of burst capacity. Traffic to one method does not consume another method's endpoint-specific allowance. Exchange-wide limits also apply.

### RFQ Rate-Limit Tiers

Your RFQ tier determines your `CreateQuote` and `DeleteQuote` limits. Each method has its own allowance:

| Tier | `CreateQuote` | `DeleteQuote` |
| - | - | - |
| Tier 1 | 400 req/sec | 400 req/sec |
| Tier 2 | 600 req/sec | 600 req/sec |
| Tier 3 | 800 req/sec | 800 req/sec |
| Tier 4 | 2,000 req/sec | 2,000 req/sec |

### RFQ Volume Share and Tier Requirements

At the start of each calendar month, your RFQ volume share is calculated using the full preceding calendar month, from its first day through its last day. It is your RFQ-originated maker contracts during that month divided by the total RFQ-originated maker contracts across all firms, including retail participants, during the same month. A fill counts when its passive (maker) order originated from an RFQ. Each filled contract counts once, regardless of its price or the number of combo legs. The resulting RFQ tier applies for the new month and is not reassessed daily.

If your volume share meets the Earn requirement at the monthly assessment, you are eligible for that tier's RFQ rate limits for the new month.

You must keep at least the Maintain volume share to stay eligible for your current tier. Maintain is 80% of Earn. If your share falls below Maintain at a monthly assessment, you keep your current RFQ rate limit for that month. If your share is still below Maintain at the next monthly assessment, you move to a lower eligible RFQ tier for that month.

| Tier | Earn | Maintain |
| - | - | - |
| Tier 1 | N/A | N/A |
| Tier 2 | 0.5% | 0.4% |
| Tier 3 | 1% | 0.8% |
| Tier 4 | 5% | 4% |

RFQ tiers use a separate volume measure and eligibility thresholds from the institutional order-entry (REST and unary gRPC) and FIX tiers above.

## How Volume Share Is Measured

Your volume share is the contracts your firm traded over the **trailing 30 days**, as maker and as taker, divided by all contracts traded on the order book across the exchange over the same 30 days, counting both sides of every trade. Each filled contract counts once, regardless of its price.

* **RFQ and combo trades do not count.** They are measured separately for [RFQ tiers](#rfq-volume-share-and-tier-requirements).

## Moving Between Tiers

Tiers are assessed at the end of each calendar month using your trailing 30-day volume share.

* **Moving up:** if your share meets a higher tier's Earn requirement, you move to the highest tier you earn, including more than one tier at once. Higher REST and gRPC limits apply from the assessment. Additional FIX sessions are set up when you request them, up to your new tier's maximum.
* **Moving down:** if your share is below your current tier's Keep requirement, you move to the highest tier whose Keep requirement you still meet. Polymarket US gives you at least 7 days' notice before your limits or sessions are reduced.
* **Staying:** between the Keep and Earn requirements, you stay in your current tier.

### Limits Before the New Ladder

> [accordion] Order-entry and FIX limits before the new ladder
>
> | Method | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
> | - | -: | -: | -: | -: |
> | `InsertOrder` | 30 req/sec | 100 req/sec | 200 req/sec | 400 req/sec |
> | `CancelReplaceOrder` | 30 req/sec | 100 req/sec | 200 req/sec | 400 req/sec |
> | `CancelOrder` | 90 req/sec | 300 req/sec | 600 req/sec | 1,200 req/sec |
> | FIX order entry, per session | 35 msg/sec | 150 msg/sec | 300 msg/sec | 500 msg/sec |
> | Earn at volume share | None | 0.125% | 0.50% | 1.50% |
> | Maintain volume share | None | 0.10% | 0.225% | 1.20% |
>
> These limits apply until your firm is placed on the new ladder: on December 1 if your tier gives you higher limits, otherwise on December 15.

## Summary

| Protocol | Scope | Limit |
| - | - | - |
| Institutional API - orders (`InsertOrder`, `CancelReplaceOrder`) | Per firm, per method | 30–1,000 req/sec by tier (from December 1, 2026) |
| Institutional API - cancels (`CancelOrder`) | Per firm, per method | 90–3,000 req/sec by tier (from December 1, 2026) |
| Institutional API - batch order methods | Per firm, per method | 50 req/sec; up to 20 operations per request |
| REST - query endpoints | Per-firm and shared endpoint limits | See Query / Report Endpoints |
| REST - combos endpoints | Per firm, per endpoint | 1–100 req/sec (see table above) |
| REST - public/unauth | Per IP | 20 req/sec |
| gRPC - `StreamRFQEvents` opens | Per firm | 1 new stream/sec |
| gRPC streaming (ingress) | Per firm (all streams) | 100 msg/sec (1-min avg) |
| gRPC streaming (egress) | Per firm | Unlimited |
| RFQ - REST and unary gRPC endpoints | Per firm, per endpoint | 1–2,000 req/sec (see tables above) |
| FIX order entry | Per session | 200–1,000 msg/sec by tier from December 1, 2026 (Tier 2 and above); configurable (see above) |
| FIX market data and drop copy | Per session | 150 msg/sec default; configurable |

## Rate Limit Response

When rate limited, the REST API returns:

```json theme={null}
{
  "code": 8,
  "message": "rate limit exceeded",
  "details": []
}
```

**HTTP Status:** `429 Too Many Requests`

### Retry Strategy

When receiving a 429 response:

1. Stop making requests immediately
2. Wait 1 second before retrying
3. Implement exponential backoff for repeated 429s
4. Consider reducing your request rate

```python theme={null}
import time

def make_request_with_retry(url, headers, max_retries=3):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)

        if response.status_code == 429:
            wait_time = 2 ** attempt  # 1, 2, 4 seconds
            print(f"Rate limited. Waiting {wait_time}s...")
            time.sleep(wait_time)
            continue

        return response

    raise Exception("Max retries exceeded")
```

## Latency Stopgap on Orders

During periods of increased latency, Polymarket US applies a **5-second stopgap** to inbound orders. If an order has been received by Polymarket US but has not been processed within 5 seconds, we reject it to protect you from a bad fill at a stale price.

> [!WARNING]
>
> These rejects carry the message **`Order Processing Max Delay Exceeded`** (previously **`Global Rate Limit Exceeded`**). Both indicate an exchange processing delay, **not** an actual rate limit. Treat either as a transient latency reject: you may resubmit the rejected request without throttling in response to this message. Reject codes are unchanged. If your client matches on text, handle both strings; historical order and execution reports may contain the old text.

What it applies to:

* **New orders** — rejected if not processed within 5 seconds.
* **Order modifications via cancel/replace** — also subject to the stopgap.
* **Pure cancels are not affected** — a standalone cancel is never rejected by this stopgap.

You can always cancel an order before you have received an acknowledgement, and even before it has been processed.

## Best Practices

### Use Streaming Instead of Polling

The API is designed as a **streaming-first** system. Instead of repeatedly polling for updates, subscribe to real-time streams:

| Don't Poll | Use Streaming Instead |
| - | - |
| Repeated calls to `/v1/report/orders/search` | `CreateOrderSubscription` gRPC stream |
| Repeated calls to `/v1/rfqs` or `/v1/rfqs/quotes` | `StreamRFQEvents` gRPC stream |
| Repeated calls to `/v1/positions` | `CreatePositionSubscription` gRPC stream |
| Repeated calls to `/v1/orderbook` | `CreateMarketDataSubscription` gRPC stream |

> [!NOTE]
>
> Streaming connections don't count against the REST rate limit. One streaming connection can replace hundreds of polling requests. New `StreamRFQEvents` connections are limited to one open attempt per second per firm, so reconnect with backoff.

### Cache Reference Data

Reference data (instruments, symbols, metadata) changes infrequently. `ListInstruments` per-firm limits are in the Query / Report Endpoints table. `ListSymbols` is subject to shared endpoint limits and the general per-firm defaults. Cache responses locally:

```python theme={null}
class InstrumentCache:
    def __init__(self):
        self.instruments = {}
        self.last_refresh = None

    def get_instrument(self, symbol):
        # Refresh cache every 5 minutes
        if self._needs_refresh():
            self._refresh_instruments()
        return self.instruments.get(symbol)

    def _needs_refresh(self):
        if not self.last_refresh:
            return True
        return (time.time() - self.last_refresh) > 300

    def _refresh_instruments(self):
        response = api.list_instruments()
        for inst in response.instruments:
            self.instruments[inst.symbol] = inst
        self.last_refresh = time.time()
```

### Batch Operations

Where possible, batch your operations instead of making individual requests:

* Use `SearchOrders` with filters instead of fetching orders one by one
* Use `ListInstruments` with symbol filters instead of individual lookups
* Subscribe to multiple symbols in a single streaming connection

## Monitoring Your Usage

Track your request patterns to stay within limits:

```python theme={null}
import time
from collections import deque

class RateLimiter:
    def __init__(self, max_requests=100, window_seconds=1):
        self.max_requests = max_requests
        self.window = window_seconds
        self.requests = deque()

    def can_make_request(self):
        now = time.time()
        # Remove old requests outside the window
        while self.requests and self.requests[0] < now - self.window:
            self.requests.popleft()
        return len(self.requests) < self.max_requests

    def record_request(self):
        self.requests.append(time.time())

    def wait_if_needed(self):
        while not self.can_make_request():
            time.sleep(0.05)  # 50ms
        self.record_request()
```

## Abuse Prevention

Patterns that may result in temporary or permanent restrictions:

* Sustained requests above the rate limit
* Polling for data available via streaming
* Requesting the same unchanged data repeatedly
* Automated retry loops without backoff

> [!WARNING]
>
> Abuse of the API may result in temporary or permanent restrictions on your API credentials.

## Troubleshooting Rate Limits

### Consistently Hitting Limits

If you're consistently receiving 429 errors:

* Reduce request frequency
* Batch multiple operations where possible
* Cache responses that don't change frequently (reference data, instrument lists)
* Use streaming endpoints instead of polling
* Request higher limits for production use (see below)

## Next Steps

> [card] [gRPC Streaming](https://docs.polymarket.us/streaming-endpoints/grpc-overview.md)
>
> Replace polling with real-time streams

> [card] [Authentication](https://docs.polymarket.us/trader-guide/authentication-troubleshooting.md)
>
> Set up API authentication


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.