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

# Interest on Open Positions

> Earn 3.5% a year on the cash locked up in your open positions.

Polymarket US pays 3.5% a year on the cash locked up in your open positions. Any account with \$25,000 or more in open positions earns interest on that balance. Interest accrues daily, is paid monthly, and arrives as cash in your account. It has been accruing since Wednesday, December 9, 2026.

## Summary

| Term | Details |
| - | - |
| **Rate** | 3.5% a year, accrued every calendar day |
| **Qualifying positions** | All open positions in any market, whatever the close date or purchase date |
| **Threshold** | \$25,000 or more in open positions at purchase price, measured on your end-of-day balance each day |
| **Accounts** | Sub-accounts are combined. Institutions are counted per clearing firm. |
| **Payout** | Accrues daily, paid monthly as cash |
| **First payout** | End of January 2027, covering every day since December 9, 2026 |
| **Tax forms** | A W-9 or W-8 must be on file before your first credit |

## How your balance is measured

Your balance is the cash locked up in your open positions, measured at purchase price. Price moves after you open a position don't change it.

* **Long positions** earn on what you paid.
* **Short positions** earn on the margin held minus the premium received, which is the cash the exchange actually holds.

**Example:** A standalone short sold at 22¢ earns on 78¢ per contract. The buyer on the other side earns on 22¢ per contract.

If your short positions net within an event, you earn on the smaller amount the exchange holds after netting. See [Mutually Exclusive Collateral Return](https://docs.polymarket.us/market-structure/mutually-exclusive-collateral-return.md) for how offsetting shorts reduce margin, and [Collateral and Margin](https://docs.polymarket.us/market-structure/collateral-and-margin.md) for how the exchange collateralizes long and short positions.

Idle cash in your account doesn't earn interest.

## How interest is calculated

Your balance is measured at end of day. On each day your end-of-day balance is \$25,000 or more, you earn:

`Daily interest = (end-of-day position balance × rate) / 365`

On any day your end-of-day balance is below \$25,000, you earn nothing for that day.

**Example:** You hold \$3,000,000 in open positions for 30 days at 3.5%.

`(3,000,000 × 0.035) / 365 × 30 ≈ $8,630`

## Payout

Interest accrues daily and is paid monthly as a cash credit to your account. The first payout is at the end of January 2027 and covers every day since December 9, 2026. Credits are tradeable and withdrawable once they land.

We need a W-9 (U.S. persons) or W-8 (non-U.S. persons) on file before we can make your first credit.

## FAQ

### Do I need to sign up?

No. Any account that meets the threshold earns interest automatically. Make sure a W-9 or W-8 is on file so your payouts aren't delayed.

### Do my sub-accounts count toward the \$25,000 threshold?

Yes. Sub-accounts are combined when checking the threshold, and institutions are counted per clearing firm.

### Do positions in short-dated markets qualify?

Yes. All open positions qualify, whatever the market's close date or when you bought the position.

### What happens if my balance drops below \$25,000?

You don't earn interest for any day your end-of-day balance is below \$25,000. You start earning again on the next day it's back at or above \$25,000.

### Does a position I open and close on the same day earn interest?

No. Balances are measured at end of day, so a position that opens and closes or settles before end of day doesn't count toward that day's balance.

### Does interest change if the market price moves?

No. Balances are measured at cost, so interest depends on what you paid (or the cash the exchange holds, for shorts), not on the current market price.

### Does idle cash earn interest?

No. Only cash locked up in open positions earns interest.

> [!NOTE]
>
> Rates, thresholds, and eligibility are subject to adjustment at any time at Polymarket's sole discretion.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.