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

# Welcome

> Polymarket US

[Looking for Polymarket International documentation?
Visit International Docs →](https://docs.polymarket.com)

# Polymarket US ![US flag](https://mintcdn.com/polymarketusdocs/SEXtdqzXAX6KiYUU/icons/us-flag.svg?fit=max\&auto=format\&n=SEXtdqzXAX6KiYUU\&q=85\&s=662eb668d07aa4a45fd6731b88b61261) Documentation

Build on the world's largest prediction market.

## Developer Quickstart

Set up your API keys, find a market, and place your first order.

[Get Started →](https://docs.polymarket.us/getting-started/quickstart.md)

Read-only balance check

```typescript TypeScript theme={null}
import { PolymarketUS } from 'polymarket-us';

const client = new PolymarketUS({
  keyId: process.env.POLYMARKET_KEY_ID,
  secretKey: process.env.POLYMARKET_SECRET_KEY,
});

const { balances = [] } = await client.account.balances();
console.log(`Balance entries: ${balances.length}`);
```

```python Python theme={null}
import os
from polymarket_us import PolymarketUS

with PolymarketUS(
    key_id=os.environ["POLYMARKET_KEY_ID"],
    secret_key=os.environ["POLYMARKET_SECRET_KEY"],
) as client:
    response = client.account.balances()
    balances = response.get("balances", [])
    print(f"Balance entries: {len(balances)}")
```

## Get Familiar with Polymarket US

Learn the fundamentals, explore our APIs, and start building on the world's largest prediction market.

> [card] [Get Started](https://docs.polymarket.us/getting-started/quickstart.md)
>
> Find a market and place your first order with the API.

> [card] [Core Concepts](https://docs.polymarket.us/concepts/events-and-markets.md)
>
> Understand markets, events, and how trading works.

> [card] [API Reference](https://docs.polymarket.us/api-reference/introduction.md)
>
> Explore REST endpoints, WebSocket streams, and authentication.

> [card] [SDKs](https://docs.polymarket.us/api-reference/sdks/introduction.md)
>
> Official Python and TypeScript libraries for faster development.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.