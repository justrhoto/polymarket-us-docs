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

# Combos API Overview

> Create and read combo instruments through the Retail API

A combo is a user-defined instrument containing 2–50 legs. Each leg identifies an existing market symbol and whether the combo buys or sells that leg. Once open, a combo trades through the normal [Orders API](https://docs.polymarket.us/api-reference/orders/overview.md); an RFQ is optional and provides a price-discovery and paired order-submission workflow over the same order book.

All calls use normal [Retail API authentication](https://docs.polymarket.us/api-reference/authentication.md) at:

```text theme={null}
https://api.polymarket.us
```

## Endpoints

| Method | Endpoint | Description |
| - | - | - |
| `POST` | `/v1/combos` | Create or retrieve the canonical combo for a set of legs |
| `GET` | `/v1/combos?symbol={symbol}` | Get a combo by exact symbol |

On the Retail API, Combo and RFQ creation share an additional [edge rate limit](https://docs.polymarket.us/api-reference/rate-limits.md) of 10 requests per 10 seconds, enforced per API key and per IP.

## Weekly creation limit

Each participant can create 3,000 new combo instruments per week across all accounts and both Retail and Institutional APIs.
The quota resets Monday at 00:00 UTC (Sunday at 8:00 PM EDT or 7:00 PM EST).
Returning an existing canonical combo does not consume this quota.

## Create a Combo

`POST /v1/combos` accepts 2–50 unique legs:

```json theme={null}
{
  "legs": [
    {
      "symbol": "market-a",
      "side": "SIDE_BUY"
    },
    {
      "symbol": "market-b",
      "side": "SIDE_SELL"
    }
  ]
}
```

Leg symbols must be open, tradable, supported instruments. Duplicate symbols and invalid combinations are rejected. Treat the combo symbol as opaque: existing combos use `caoc-...` and new combos use `crossd-...`. Within one product, a canonical set of legs always maps to the same symbol, so creating an existing combo returns that instrument.

```json theme={null}
{
  "combo": {
    "id": "caoc-...",
    "legs": [
      {
        "symbol": "market-a",
        "side": "SIDE_BUY"
      },
      {
        "symbol": "market-b",
        "side": "SIDE_SELL"
      }
    ],
    "state": "INSTRUMENT_STATE_OPEN",
    "createdTime": "2026-07-29T14:00:00Z",
    "tickSize": 0.001
  }
}
```

## Get a Combo

`GET /v1/combos?symbol=caoc-...` requires the exact combo symbol. The response contains a `combos` array; an unknown symbol returns an empty array. This endpoint does not paginate.

## See Also

> [card] [RFQ API](https://docs.polymarket.us/api-reference/rfqs/overview.md)
>
> Create and manage combo RFQs and quotes

> [card] [Authentication](https://docs.polymarket.us/api-reference/authentication.md)
>
> Sign Retail API requests

> [card] [Private WebSocket](https://docs.polymarket.us/api-reference/websocket/private.md#rfq-subscriptions)
>
> Receive RFQ and quote lifecycle events


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.