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

# Liquidity Incentive Program

> Earn rewards for placing resting orders close to the best price.

> [card] [View polymarket.us/rewards](https://polymarket.us/rewards)
>
> **The live rewards schedule is published at polymarket.us/rewards.** Search and filter rewards on every market — current reward pools, discount factors, target sizes, and eligible markets, always up to date.

This program rewards traders for placing resting limit orders. The closer your orders are to the best price and the larger they are, the more you earn. Every second, the Exchange scores each trader's resting orders based on price and size, and rewards are split proportionally.

| Term | Definition |
| - | - |
| **Time Period** | A window during the event lifecycle (e.g., pre-event, event day, mid-event) with its own reward pool |
| **Discount Factor** | How much orders further from the best price are penalized; closer orders score higher |
| **Target Size** | The minimum number of contracts that must exist on each side of the book for that side to qualify for rewards |
| **Time Period Reward** | The total reward pool for each time period |

## FAQ

### How does scoring work?

Every second, a random snapshot of the order book is taken. Your score for each resting order is:

`Score = Discount Factor ^ (ticks from best price) × Order Size`

For example, with a Discount Factor of 0.30:

* 1,000 contracts at best price: 0.30^0 × 1,000 = **1,000**
* 1,000 contracts 1 tick away: 0.30^1 × 1,000 = **300**
* 1,000 contracts 2 ticks away: 0.30^2 × 1,000 = **90**
* 1,000 contracts 3 ticks away: 0.30^3 × 1,000 = **27**

If these are the only orders on this side, the trader at the best price earns 1,000 / 1,417 = **70.6%** of that snapshot's score on that side, and the trader 3 ticks away earns 27 / 1,417 = **1.9%**. Each snapshot is equally weighted; see "How are snapshots weighted?" below.

With a higher Discount Factor like 0.90 (MLB futures), the penalty is gentler: 1,000 at best price scores **1,000**, one tick away scores **900**, two ticks away scores **810**.

Each side of the book is scored independently, and the formula works the same regardless of tick size (1c or 0.1c); a "tick" is always one minimum price increment. You do not have to quote both sides yourself; once a second qualifies, a one-sided quote still earns on the side it rests on. Each side is scored on its own, even if the other side is empty.

### How are snapshots weighted?

Each snapshot is normalized; the bid side and ask side are each independently normalized to 1.0 per snapshot, provided Target Size is met on that side. Every second of the time period is weighted equally regardless of how much liquidity is on the book. A second during halftime with 1M contracts counts the same as a second during live play with 2K contracts, so long as that second qualifies.

### How does Target Size work?

Target Size is the minimum aggregate size of resting orders (across all participants) needed on a side of the book for that side to qualify. It uses raw size, not discounted size. The exchange walks from the best price outward, accumulating orders until Target Size is reached. All orders within that range score; orders beyond it do not.

If Target Size is reached before your price level, your order will not score, regardless of how close it is to the best price. For example, if Target Size is 20,000 and there are 25,000 contracts resting at the best price, orders at the second-best price receive zero score.

Target Size isn't a per-person cap. Once the threshold is met, all qualifying orders score proportionally. Bigger orders earn more. There's no ceiling on how much size you can have scored.

The price at which the walk reaches Target Size is that side's size-adjusted price. A small order at the best price does not set that price on its own.

### Can size compensate for the Discount Factor?

Yes; a larger order further from the best price can still earn meaningful rewards. However, the discount compounds with each tick, so orders closer to the best price are significantly more capital-efficient. For example, with a Discount Factor of 0.30, an order one tick away needs roughly 3× the size to earn the same score as an order at the best price.

### Can the parameters change?

Yes. Target Size, Discount Factor, and Time Period Reward may be adjusted between time periods as liquidity conditions change. The current schedule for every market is published live at [polymarket.us/rewards](https://polymarket.us/rewards).

### Is there a cap on how much one person can earn?

No. Your payout is purely proportional to your share of the total score. If you're the only one providing liquidity on a second that qualifies, you earn that second's full share of the pool.

### When are rewards paid out?

Rewards are calculated within 5 business days of each time period ending and credited to your account within 2 business days of the end of that calculation.

### What do the time periods mean?

* **Early / Pre-game (pre-day):** From market listing until 6 hours before the event
* **Day-of / Pre-game:** From 6 hours before until the event starts
* **Live:** From event start until settlement
* **Daily (per event):** A per-day pool on an event without a fixed start (e.g. futures), running midnight to midnight Eastern Time (ET)

### Is there a minimum payout?

Yes. Rewards under \$1.00 are not paid out.

### What about canceled or postponed games?

No rewards are distributed for canceled or postponed games.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.