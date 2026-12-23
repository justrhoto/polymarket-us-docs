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

# Market Data

> Real-time institutional order books, best bid/offer, and gRPC streaming

## Available Market Data

* **Best bid/offer (BBO):** The best bid and offer for an instrument.
* **Order books:** Aggregated price levels through REST, or aggregated and unaggregated books through gRPC streaming.
* **Market statistics:** Fields such as last trade price and session volume in market data updates. These are not a tick-by-tick trade tape.

Instrument listings, metadata, contract specifications, trading schedules, and instrument states are documented separately in [Reference Data](https://docs.polymarket.us/institutional/refdata/overview.md).

## Live Market Data Delivery

Use the gRPC [Market Data Stream](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md) for real-time updates. gRPC is language agnostic; the reference includes Python and Go examples.

* **CreateMarketDataSubscription:** Subscribe to a fixed list of symbols or an all-instrument subscription. All-instrument subscriptions exclude combos.
* **BiDirectionalStreamMarketData:** Add and remove symbols on an open stream.

See the [streaming reference](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md) for request fields, response messages, subscription limits, and method-specific behavior.

## Order Books

REST [Order Book API](https://docs.polymarket.us/institutional/orderbook/overview.md) endpoints return aggregated depth: orders at the same price are combined into a single price level.

gRPC market data subscriptions support both formats:

* **Aggregated (default):** `unaggregated=false` combines quantity at each price level.
* **Unaggregated (L3):** `unaggregated=true` requests the raw book instead of combining orders by price.

The public streaming `BookEntry` contains price and quantity; it does not expose order IDs or participant identities. Unaggregated books therefore do not identify your own orders. Use [Order Management](https://docs.polymarket.us/trader-guide/order-management.md) or [Order Streaming](https://docs.polymarket.us/streaming-endpoints/order-stream.md) for your own order lifecycle and executions.

## Market Data Scopes

| Scope | Data Access |
| - | - |
| `read:marketdata` | REST BBO and `CreateMarketDataSubscription`, including unaggregated books |
| `read:l2marketdata` | REST L2 order book depth |

There is no separate L3 scope. Request unaggregated streaming data using `unaggregated=true`; `read:l2marketdata` applies to the REST L2 endpoint, not to selecting the streaming book format.

Reference data uses `read:instruments`; see [Reference Data](https://docs.polymarket.us/institutional/refdata/overview.md).

## Subscribing to Market Data

For example, send this request to `polymarket.v1.MarketDataSubscriptionAPI/CreateMarketDataSubscription`:

```json theme={null}
{
  "symbols": ["tec-nfl-sbw-2026-02-08-kc", "ivcusfhmh-usa500-updown-15m-2026-11-30-1445z"],
  "unaggregated": true,
  "depth": 10,
  "snapshot_only": false
}
```

Use a gRPC client with TLS and Auth0 bearer-token metadata. See [Getting Started with gRPC](https://docs.polymarket.us/streaming-endpoints/getting-started.md) for connection setup and the [Market Data Stream](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md) for complete examples.

## Update Frequency

Book updates are snapshots of the requested book, not order-by-order deltas. Updates can be coalesced: when a newer book for a symbol replaces one waiting to be sent, the intermediate book is skipped. Do not expect a message for every order book change or use the stream as a lossless event history.

Replace the local book for a symbol with each received book update. Heartbeats indicate stream liveness; they are not fresh book snapshots. See [subscription behavior](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#create-subscription-behavior) for slow-reader and reconnection behavior specific to `CreateMarketDataSubscription`.

## Price and Quantity Encoding

REST JSON encodes `int64` price and quantity fields as strings; gRPC uses protobuf integer fields. Decode prices and quantities with the instrument's scaling factors rather than treating the raw values as decimal prices or whole contracts.

See the [shared message reference](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md#shared-message-reference) for field definitions and scaling.

## Trade Tape

Market statistics are not a complete public trade tape. Use [Reporting APIs](https://docs.polymarket.us/trader-guide/reporting.md) for your own trades and [Order Streaming](https://docs.polymarket.us/streaming-endpoints/order-stream.md) for your own executions.

## Best Practices

* Use streaming for continuous updates and REST for occasional snapshots.
* Keep the receive loop running and process book snapshots promptly.
* Implement reconnection with backoff and recreate subscriptions after a disconnect.
* Monitor timestamps and heartbeats to detect stale data.
* Cache instrument metadata separately using [Reference Data](https://docs.polymarket.us/institutional/refdata/overview.md).

## Troubleshooting

**Market data seems stale**

Check whether the connection and subscription are active, whether heartbeats are arriving, and whether the instrument is trading. A slow reader can skip intermediate updates because of coalescing.

**Missing price levels**

For REST depth, check the `read:l2marketdata` scope. For streaming, check the requested `depth` and `unaggregated` options. Confirm there is liquidity at the requested levels.

**Need to identify your own orders**

Public book entries do not include order IDs, even in unaggregated mode. Use [Order Streaming](https://docs.polymarket.us/streaming-endpoints/order-stream.md) or [Order Management](https://docs.polymarket.us/trader-guide/order-management.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.