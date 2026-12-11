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

# Data Guide Overview

> Explore market data, reference information, and reports, and choose the right access method

Use this guide to access market data, reference information, and reports without placing orders. It covers institutional REST and gRPC, public and retail data APIs, instrument reference guides, and downloadable reports.

## Who is this for?

* **Research teams** analyzing prediction market data.
* **Analytics platforms** displaying market information.
* **Developers** integrating data into read-only or trading applications.

## Institutional REST and gRPC

These guides assume you already have institutional API credentials with the required permissions. Follow the [institutional Authentication guide](https://docs.polymarket.us/trader-guide/authentication.md) to use those credentials. Read-only data access does not require trading authorization.

### What you can access

| Data | What it includes | Access method |
| - | - | - |
| Market data | Real-time quotes, best bid/offer (BBO), and L2 order book depth | REST and gRPC streaming |
| Order-level market data (L3) | Unaggregated order books | gRPC streaming with `unaggregated=true` |
| Reference data | Instrument definitions and metadata, symbol listings, and server-level exchange metadata | REST |
| Market statistics | Session open, high, low and close prices; last trade price; volume; and open interest | gRPC streaming |
| [Candlestick data (OHLC)](https://docs.polymarket.us/data-guide/candlestick-data.md) | Pre-aggregated historical candles, or candles you build from streamed data | Participant-authenticated REST for trade statistics; gRPC for building candles |

> [!NOTE]
>
> Market-data-only credentials cannot use every historical data method. The trade-statistics REST endpoint requires participant context and `read:reports`. See [Candlestick Data](https://docs.polymarket.us/data-guide/candlestick-data.md) for the requirements and streaming alternative.

### REST endpoints

| Method | Endpoint | Description |
| - | - | - |
| GET | `/v1/orderbook/{symbol}/bbo` | Best bid/offer for a symbol |
| GET | `/v1/orderbook/{symbol}` | L2 order book depth |
| POST | `/v1/refdata/instruments` | Instrument listings |
| POST | `/v1/refdata/symbols` | Symbol listings |
| POST | `/v1/refdata/metadata` | Server-level exchange metadata; instrument-specific metadata is in `/v1/refdata/instruments` |
| POST | `/v1/report/trades/stats` | Pre-aggregated candlestick statistics; requires participant context and `read:reports` |

See [Market Data](https://docs.polymarket.us/data-guide/market-data.md) and [Reference Data](https://docs.polymarket.us/data-guide/reference-data.md) for authentication scopes, request formats, and examples.

### gRPC streaming

Use the [Market Data Stream](https://docs.polymarket.us/streaming-endpoints/market-data-stream.md) for real-time updates:

* Best bid/offer, aggregated L2 order books, and unaggregated L3 order books.
* Session OHLC prices, last trade price and quantity, traded volume, and open interest.

Statistics fields may not always be present. Check field presence before reading them. For historical intervals and building candles, see [Candlestick Data](https://docs.polymarket.us/data-guide/candlestick-data.md).

## Public and retail data

Public market and event REST endpoints do not require API keys. Real-time market WebSocket connections require API-key authentication. These use a different authentication flow from the institutional APIs; follow the [public API Authentication guide](https://docs.polymarket.us/api-reference/authentication.md).

* [Markets API](https://docs.polymarket.us/api-reference/market/overview.md): Market information, order books, BBO, and price history.
* [Events API](https://docs.polymarket.us/api-reference/events/overview.md): Event listings and details.
* [Markets WebSocket](https://docs.polymarket.us/api-reference/websocket/markets.md): Real-time market data and trade updates.
* [Sports Data](https://docs.polymarket.us/data-guide/sports-data.md): Public sports reference data, including players, teams, and events.

## Instrument reference guides

These pages explain the instrument hierarchy and identifiers. Use the API-specific guides above for request and response formats.

* [Asset Master](https://docs.polymarket.us/data-guide/asset-master.md): Categories, series, events, products, and instruments.
* [Naming Conventions](https://docs.polymarket.us/data-guide/asset-naming-conventions.md): Instrument and event IDs, metadata, and sports-team mappings.

## Downloadable reports

Use these guides to find historical CSV reports on the exchange website:

* [Time & Sales Report](https://docs.polymarket.us/faqs/execution-tape.md): Executed trades with time, price, size, and symbol.
* [Daily Market Report](https://docs.polymarket.us/faqs/eod-reporting.md): End-of-day volume, prices, open interest, and settlement information.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.