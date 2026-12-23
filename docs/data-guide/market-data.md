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

> Access current institutional order book snapshots and real-time gRPC market data

## Overview

Market data available with the required API scopes:

* **Best Bid/Offer (BBO)** - Current best prices
* **L2 Order Book** - Aggregated order book snapshots
* **gRPC streams** - Aggregated or unaggregated order books

Private trade data (requires account access):

* **Trades** - Executed transactions for your account

## Required Scopes

| Scope | Data Access |
| - | - |
| `read:marketdata` | BBO, streaming market data (including unaggregated books) |
| `read:l2marketdata` | REST L2 order book depth |

## REST API Endpoints

### Get Best Bid/Offer

Retrieve the current best bid and offer for a symbol:

```bash theme={null}
curl -X GET "https://api.preprod.polymarketexchange.com/v1/orderbook/{symbol}/bbo" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Response:**

```json theme={null}
{
  "symbol": "aec-nfl-buf-nyj-2025-01-15",
  "bestBid": {
    "px": "650",
    "qty": "1000"
  },
  "bestOffer": {
    "px": "670",
    "qty": "500"
  },
  "spread": "20",
  "midPrice": "660",
  "state": "INSTRUMENT_STATE_OPEN",
  "transactTime": "2025-01-15T10:30:00Z"
}
```

### Get L2 Order Book

Retrieve the full order book depth:

```bash theme={null}
curl -X GET "https://api.preprod.polymarketexchange.com/v1/orderbook/{symbol}" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

**Response:**

```json theme={null}
{
  "symbol": "aec-nfl-buf-nyj-2025-01-15",
  "bids": [
    {"px": "650", "qty": "1000"},
    {"px": "640", "qty": "2000"},
    {"px": "630", "qty": "1500"}
  ],
  "offers": [
    {"px": "670", "qty": "500"},
    {"px": "680", "qty": "800"},
    {"px": "690", "qty": "1200"}
  ],
  "state": "INSTRUMENT_STATE_OPEN",
  "transactTime": "2025-01-15T10:30:00Z"
}
```

> [!NOTE]
>
> For OHLC/candlestick data generation, see the [Candlestick Data Guide](https://docs.polymarket.us/data-guide/candlestick-data.md).

## Streaming Market Data (gRPC)

For real-time updates, use the gRPC [Market Data Stream](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md).

## Best Practices

### Rate Limits

* REST endpoints are subject to [rate limits](https://docs.polymarket.us/trader-guide/rate-limits.md)
* Use streaming (gRPC) for real-time data to reduce API calls
* Cache instrument metadata separately using [Reference Data](https://docs.polymarket.us/institutional/refdata/overview.md)

### Connection Management

* Implement reconnection logic for streaming connections
* Handle network interruptions gracefully
* Use heartbeats to detect connection issues

### Data Handling

* Validate timestamps to detect stale data
* Replace the local book with each snapshot; intermediate updates can be skipped through coalescing
* Store received snapshots locally if you need a record for analysis


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.