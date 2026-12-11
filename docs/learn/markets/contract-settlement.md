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

# Market Settlement

> Learn how Polymarket US and Polymarket Clearing settle and finalize event contracts after resolution

Settlement begins once a market's outcome is finalized. Polymarket Clearing processes the settlement and updates balances automatically in your Portfolio.

## After Resolution

When a market resolves:

* Winning contracts settle at **\$1.00**
* Losing contracts settle at **\$0.00**
* Your Portfolio updates automatically when settlement completes

## Alternative Settlement

Some markets include predefined settlement terms that differ from the standard \$1/\$0 structure. When alternative settlement applies, Polymarket Clearing follows the terms in the market's rules, shown under **Market Rules** on the market page.

These terms determine how all positions are processed for that specific market. A common example is settlement at the [last fair market price](https://docs.polymarket.us/learn/markets/last-fair-market-price.md) when an event cannot produce a result.

## Finality of Settlement

All settlements are final in accordance with the [Polymarket US Exchange Rulebook](https://polymarketexchange.com/regulatory.html).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.