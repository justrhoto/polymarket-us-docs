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

# Last Fair Market Price

> How a market settles when its event cannot produce a result

Most markets settle at **\$1.00** for the winning side and **\$0.00** for the losing side. Some markets cannot settle that way, because the event did not happen as the contract requires. For example, a match is walked over, a game is cancelled, or a player does not participate in the specified event.

When that happens, the market's rules may provide that it settles at its **last fair market price** (LFMP). This is a price between \$0.00 and \$1.00 that reflects what the market was worth just before the event that triggered LFMP became known.

> [!NOTE]
>
> **Your market's rules decide.** Each market's rules, shown under **Market Rules** on the market page, say exactly when LFMP applies. Those rules override anything on this page.

## What the settlement price means

A settlement at **\$0.64** means:

* Each **Yes** contract pays **\$0.64**.
* Each **No** contract pays **\$0.36**.

The two sides always add up to \$1.00.

In an event with several outcomes, such as a soccer match with Team A, Draw and Team B, each outcome is priced the same way. Only one outcome could have occurred, so the prices are adjusted in proportion so they total exactly \$1.00.

## When a market settles at LFMP

Only the market's rules can trigger LFMP. The most common cases are:

* **The event never starts.** A walkover, withdrawal, cancellation or forfeit before play begins.
* **A postponement that runs past the window.** The rules give a window from the originally scheduled date and time. If the event is rescheduled outside it, or is never rescheduled, the market settles at LFMP. The window is two weeks for tennis and golf, and 48 hours for most other major games. Check your market's rules.
* **A player prop where the player does not participate**, when the rules say so.
* **The event starts but is never completed, and no official result is declared.** For example, a soccer match abandoned at half-time and not replayed. Markets that can be unconditionally settled based on play already completed may settle accordingly during the event. For example, "over 0.5 goals" after a goal was scored may have already settled during the match. All other markets listed for the event settle at LFMP.
* **A tennis match that is not completed.** If a player retires or is disqualified, the match winner market settles on the official winner. Other markets on the match settle on the play only where the completed play already decided them, such as a completed set. Markets that have not been definitively determined, such as the score of a set that was never played, settle at LFMP. So certain markets in one match can settle on the result, while other markets settle at LFMP.
* **A part of a match that is never reached**, such as an esports map that is not played because the series was already decided.

### When a market does not settle at LFMP

* **Rescheduled inside the window.** The market stays open and settles on the result of the rescheduled event.
* **The event is completed and has an official result.** The market settles on that result, even if something unusual happened. This includes a game the governing body declares official after stopping it early, such as a rain-shortened baseball game.
* **The rules name a different value.** Some situations, such as a tie in certain sporting events, settle at a fixed \$0.50 because the rules say so. That is a result, not LFMP.

## How the price is set

The price reflects what the market was worth **just before the event that triggered LFMP first became known to, or was reasonably anticipated by, market participants**. It starts from the market's own trading and also weighs prices for the same outcome on other platforms, along with other information available to the market at the time.

A market may stay open after a postponement or cancellation is announced. Any trades placed after the announcement still stand, but they don't affect the settlement price.

### Why not just \$0.50?

\$0.50 says both sides were equally likely. That is rarely true. If one side was a strong favorite before the news, settling at \$0.50 would move money from holders of the favorite to holders of the underdog without regard to how the market was priced. A fair price returns each position to roughly what it was worth before the event was cancelled, postponed or stopped.

## Examples

> [!NOTE]
>
> These examples are made up for illustration.

### A walkover before the match

A tennis match between **Player A** and **Player B** is scheduled for 3:00 PM ET. The rules say a walkover settles at the last fair market price.

| Time (ET) | What happens | Price of "Player A wins" |
| - | - | - |
| 10:00 AM – 1:30 PM | Normal trading, with Player A the underdog | Between \$0.09 and \$0.11 |
| 1:40 PM | The tournament announces that Player B has withdrawn | |
| 1:45 PM – 2:15 PM | Trades after the news, from traders expecting Player A to advance | About \$0.95 |

* **Cut-off:** 1:40 PM, when the withdrawal was announced.
* **Settlement:** roughly **\$0.10**, from the trading before the cut-off. Player A contracts pay \$0.10 each, and Player B contracts pay \$0.90.
* The trades at roughly \$0.95 after the withdrawal are not used. A trader who bought Player A at \$0.95 after the announcement receives \$0.10 per contract.

### A soccer match abandoned during play

**Team A** is heavily favored over **Team B**. There are three markets: Team A wins, Draw, and Team B wins. The rules say that if the match is abandoned and not replayed within the window, the markets settle at the last fair market price.

| When | What happens | Team A | Draw | Team B |
| - | - | - | - | - |
| Before kickoff | Normal trading | \$0.75 | \$0.17 | \$0.08 |
| 30th minute | Team A scores, 1–0 | \$0.88 | \$0.09 | \$0.03 |
| 66th minute | Last trading before the stoppage | \$0.90 | \$0.08 | \$0.02 |
| 67th minute | The match is abandoned and not replayed within the window | | | |

* **The moment that counts** is the abandonment in the 67th minute, not kickoff.
* **Settlement:** Team A **\$0.90**, Draw **\$0.08**, Team B **\$0.02**, the prices just before play stopped. The three sum to \$1.00.
* **Markets already decided still settle on the play.** A market on "over 0.5 goals" was decided by Team A's goal, so it settles Yes.
* **Why not the pre-match price?** Play had already happened, and Team A was leading. Settling at the \$0.75 from before kickoff would ignore the 67 minutes that were played.
* Trades placed after the abandonment do not impact LFMP.

## FAQs

### What is "last fair market price"?

It is the price a market settles at when its event cannot produce a result. It reflects what the market was worth just before the event that triggered LFMP became known, not the last trade before the market closed.

### Why did my market settle at a price instead of Yes or No?

Something happened that the market's rules treat as a "no result", such as a walkover, a cancellation or a postponement past the postponement window. In that case the rules specify that the market settles at its last fair market price rather than \$1.00 or \$0.00.

### When does a market settle at LFMP?

Check your market's rules first: they list the exact situations. The most common are an event that never starts, a postponement past the rules' window, and a player prop where the player does not participate.

### The game was postponed. Will my market be voided?

No. If the event is rescheduled inside the postponement window in the rules, the market stays open and settles on the rescheduled result. If it is rescheduled outside the postponement window, or is never rescheduled, the market settles at LFMP. Windows differ by market (two weeks for tennis and golf, 48 hours for most other major games), so check your market's rules.

### The match started but was abandoned. What happens?

Your market's rules always govern, so check them first. If the governing body declares an official result, markets settle on the official result. If the match is never completed and no official result is declared, markets that can be unconditionally settled based on play already completed will settle based on that play. All other markets settle at LFMP, priced from the moment play stopped, not from before the match.

### A player retired mid-match. What happens to my positions?

The match winner market settles on the official winner. Other markets on the match settle on the result where the completed play already decided them, such as a completed set. Markets that have not been definitively determined settle at LFMP. So certain markets in one match can settle on the result, while other markets settle at LFMP.

### My player didn't play. What happens to my prop?

If the rules say a player who does not participate settles at the last fair market price, the prop settles at the price from before the news that the player was out, such as an injury report or the lineup announcement. Check the rules: some props require the player to start, others only to participate.

### How is the price worked out?

From the market's own trading before the event that triggered LFMP became known. Prices for the same outcome on other platforms are taken into account, along with other information available to the market at the time.

### What is the cut-off, and why don't trades after the news impact LFMP?

The cut-off is the moment the event that triggered LFMP first became known, or could reasonably be anticipated. If that moment can't be pinned down, the earliest time shown by public reports or trading is used. Trades after it are made with knowledge the market had not yet priced. Those trades still stand, but they settle at LFMP.

### I traded after the news broke. Will my trade be cancelled?

No. Markets can stay open for a short time after an announcement, and all completed trades stand. They settle at LFMP, the same as every other contract in the market.

### Why isn't it just 50/50?

Because the two sides are rarely equally likely. A fair price returns each position to roughly what it was worth before the event was cancelled, postponed or stopped.

### How does LFMP affect a combo?

The leg stays in the combo priced at LFMP, and the combo's payout is multiplied by that price. A leg at LFMP never rescues a combo that already has a losing leg. See the [Combos FAQs](https://docs.polymarket.us/faqs/combos-faqs.md).

### Will the same event settle at the same price on Polymarket's international platform?

Not necessarily. Both use the same approach, but each market's price starts from its own trading, so the two can differ. Each market also follows its own rules, so the same situation can settle at LFMP on one and at a fixed value, such as \$0.50, on the other.

### Can a postponement settle differently here than elsewhere?

Yes. Each market's rules set its own postponement window, and other platforms may have a different postponement window. A market on a match rescheduled three days after its originally scheduled date and time can stay open on one platform and settle at LFMP on another.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.