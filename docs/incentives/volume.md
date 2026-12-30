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

# Volume Incentive Program

> Earn rewards based on your share of trading volume on eligible contracts.

This program rewards traders based on their share of trading volume on eligible contracts. The more you trade, the more you earn. Reward amounts for each contract will be published here.

| Term | Definition |
| - | - |
| **Eligible Term** | How long the reward runs |
| **Eligible Volume** | Taker-side notional only. Only trades executed between 3c and 97c (inclusive) count. |
| **Volume Reward** | The total reward amount for each contract |
| **Volume Multiplier** | A bonus applied during certain time windows to encourage trading |

### Example

A contract has a \$100,000 reward pool. If total eligible taker notional volume in the market is \$1M, and your share is \$100k, you receive \$10,000 (10%) of the pool.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.