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

# Trader Guide Overview

> Connect to the Polymarket Exchange for direct market access trading

## Who Is This For?

The Trader Guide is designed for:

* **Institutional traders** accessing markets directly
* **Proprietary trading firms** executing strategies programmatically
* **Market makers** providing liquidity
* **Quantitative traders** building automated trading systems

## What You Can Do

With trading access, you can:

| Action | Description | Access Method |
| - | - | - |
| **Place Orders** | Submit limit orders, market orders | REST API, gRPC |
| **Cancel Orders** | Cancel individual or bulk orders | REST API, gRPC |
| **Monitor Positions** | Track your positions and balances | REST API, gRPC Streaming |
| **Access Market Data** | Real-time quotes, order book, statistics | REST API, gRPC Streaming |
| **Query Reference Data** | Instruments, symbols, metadata | REST API |

## Key Concepts

### Environments

Polymarket Exchange provides multiple environments for testing and production:

* **Development** - Internal testing environment
* **Pre-production** - UAT environment with test funds
* **Production** - Live trading environment

> [card] [Environments](https://docs.polymarket.us/trader-guide/environments.md)
>
> View API endpoints and configuration

### Rate Limits

API requests are subject to rate limits to ensure fair usage:

* REST API: Request-based limits per endpoint
* gRPC: Connection and message limits

> [card] [Rate Limits](https://docs.polymarket.us/trader-guide/rate-limits.md)
>
> Understand rate limiting policies

### Connection Options

Choose the right protocol for your use case:

* **REST API** - Simple request/response for orders and queries
* **gRPC** - High-performance streaming for market data and order updates
* **FIX** - Industry-standard protocol for institutional trading

> [card] [Connection Options](https://docs.polymarket.us/trader-guide/connection-options.md)
>
> Compare connection protocols

### Schema

Strongly-typed instrument fields for safely identifying sports, crypto, metals, oil and gas, and equity index price markets without parsing symbols or slugs.

> [card] [Sports Schema](https://docs.polymarket.us/trader-guide/sports-schema.md)
>
> Identify sports markets via instrument metadata

> [card] [Crypto Schema](https://docs.polymarket.us/trader-guide/crypto-schema.md)
>
> Identify crypto price markets via instrument metadata

> [card] [Metals Schema](https://docs.polymarket.us/trader-guide/metals-schema.md)
>
> Identify gold and silver price markets via instrument metadata

> [card] [Asset Up/Down Schema](https://docs.polymarket.us/trader-guide/asset-updown-schema.md)
>
> Identify WTI, natural gas and equity index price markets via instrument metadata


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.