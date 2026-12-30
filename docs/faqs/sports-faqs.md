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

# Sports FAQs

> Frequently asked questions about trading sports Contracts on Polymarket US

## General Rules

### What kinds of markets are offered?

Polymarket US offers several types of sports Contracts:

| Contract | What it covers | Example |
| - | - | - |
| **Winner (w/o ties)** | Which team or player wins a game | “Which team will win, Lakers vs Celtics?” |
| **Winner (w/ ties)** | Which team or player wins a game or match where a draw is a standard outcome (e.g. soccer) | “Will Man City vs Arsenal end in a draw?” |
| **Spread** | Whether a team wins by a certain margin | “Will the Chiefs win by more than 7.5?” |
| **Total** | Whether the combined score is over or under a threshold | “Will the total score in Patriots vs Chiefs be over 47.5?” |
| **Future** | Who will win a championship, award, or tournament | “Will the Lakers win the 2026 NBA Championship?” |
| **Qualifier** | Whether a team or player qualifies for an event | “Will Duke make the NCAA Tournament Final Four?” |
| **Player Prop** | Whether an individual player’s stat reaches a threshold | “Will LeBron score over 25.5 points vs the Celtics?” |

### How are markets settled?

All markets are settled using the official result obtained through a hierarchy of sources:

* **Primary source.** The official governing body or sanctioning organization responsible for the event.
* **Secondary sources.** If the primary source is unavailable, Polymarket US may reference official competition scorecards, referee or umpire reports, press releases, and results databases maintained by the governing body.
* **Tertiary sources.** If secondary sources are unavailable, Polymarket US may reference the Associated Press, Reuters, ESPN, BBC Sport, official team and league websites, and major sports wire services or data providers.

Settlement is delayed if the official result is under review. If no official result is declared by the Contract’s expiration date, the Contract settles at last fair market prices.

### What is “last fair market price” and how does it differ from the last traded price?

Last fair market price (LFMP) is what the market was worth just before the event that triggered LFMP became known, such as a cancellation or walkover. It is **not** the last traded price at market close. See [Last Fair Market Price](https://docs.polymarket.us/learn/markets/last-fair-market-price.md) for how it is set, with examples. Markets may remain open for a period after an announcement, and trades that occur during this window are executed at the trader’s own risk. The settlement price reflects LFMP as of just before the news, not any prices that print afterward. Traders are responsible for monitoring official announcements prior to and during trading.

### How do ties and draws work?

It depends on the Contract type:

* **Winner (w/o tie):** If the game ends in a tie with no winner declared, the Contract settles at \$0.50.

  Example: an NFL game enters overtime and no team scores. The game ends in a tie and each Contract settles at \$0.50.

* **Winner (w/ tie):** Three Contracts per game (Team A Win, Team B Win, Draw). Exactly one settles at \$1.00, the others at \$0.00.

  Example: an EPL match is tied after 90 minutes plus stoppage time. The Draw Contract settles at \$1.00 and the two team Contracts settle at \$0.00.

* **Spread:** Half-point spreads (e.g. -3.5) are used to avoid ties.

  Example: the Chiefs are -3.5 vs the Eagles. The Chiefs Contract settles at \$1.00 if they win by 4 or more. The Eagles Contract settles at \$1.00 if they lose by 3 or fewer or win outright.

* **Total:** Half-point totals (e.g. 47.5) are used to avoid ties.

  Example: total of 47.5 in Chiefs vs Eagles. If the combined score is 47 or fewer, Under settles at \$1.00. If 48 or more, Over settles at \$1.00.

* **Co-winners:** If multiple participants are declared co-winners by the governing body without a playoff or tiebreaker, each winner’s Contract settles at \$1.00 divided by the number of winners, rounded down to the nearest tick. All non-winning Contracts settle at \$0.00.

### How does overtime work?

For game-level Contracts (Athletic Event, Athletic Spread, Total Score), overtime, extra time, extra innings, penalty shootouts, and tiebreakers are **included** by default unless otherwise specified in the Contract Terms. The official final result governs settlement.

The exception is **soccer**: for league matches (e.g. EPL, MLS regular season) the result at the end of regulation time (90 minutes plus stoppage) governs. Extra time and penalties are excluded because draws are a valid outcome.

Sport-specific overtime mechanics (e.g. NHL regular-season vs playoff overtime, NBA continuous overtime) are described in each sport’s section.

### What if a game is postponed or rescheduled?

If a game is postponed before the start of play and rescheduled before the Contract’s expiration date (typically 48 hours from the original event date, or two days on Contracts listed before November 20, 2026, 5:00 PM ET, unless the sport’s section below sets a different window), the official result of the rescheduled game governs settlement. If the rescheduled game falls outside the expiration date, all Contracts on the original game settle at last fair market prices.

Some sports set their own postponement window, described in that sport’s section below: Tennis, Golf, and MMA. Which window applies depends on when the match, tournament, or fight was originally scheduled to start.

Postponed games do not automatically carry over to the rescheduled date.

### What if a game is suspended, abandoned, or shortened mid-play?

Settlement depends on whether the game has reached the **official game threshold** required by the governing body to declare a result (each sport defines its own threshold):

* **Threshold reached at the time of stoppage.** The official result at the time of stoppage governs settlement for all markets.
* **Threshold not reached and game completed before expiration.** The official final result governs settlement.
* **Threshold not reached and game not completed before expiration.** Contracts already decided by completed play settle on that play. All other Contracts settle at last fair market prices.

### What if a game is canceled and never replayed?

If a game is canceled and not rescheduled before the Contract’s expiration date, the Contract settles at last fair market prices, as of just before the cancellation first became known. This includes games abandoned or suspended mid-play without the governing body declaring an official result; for those, the price is taken from the moment play stopped. See [Last Fair Market Price](https://docs.polymarket.us/learn/markets/last-fair-market-price.md).

Fights are different. Once the opening bell sounds, a fight never settles at last fair market prices. See [MMA](#mma).

### What if a player doesn’t play?

For player props, if the player does not take part in the game at all, the Contract settles at last fair market prices. If the player takes part and then leaves, the Contract settles on the official stats. For protected player props in combos, see [Combos FAQs](https://docs.polymarket.us/faqs/combos-faqs.md).

### What if a participant withdraws?

It depends on the Contract type and the timing of the withdrawal:

* **Game-level Contracts (Winner, Spread, Total).** Pre-event participant withdrawal: Contract settles at last fair market prices.
* **Futures and Qualifiers.** The withdrawn participant’s Contract settles at \$0.00. Sport-specific definitions of when a participant has “entered” the event (e.g. tee-off in golf, first serve in tennis, opening bell in MMA) are described in each sport’s section.

If a participant retires, defaults, or is disqualified mid-event and the governing body declares a winner or official result, that result governs settlement.

### What if there’s a forfeit?

The participant awarded the forfeit is the winner. For Spread and Total Contracts, the official forfeit score (e.g. 9-0 in baseball) governs. For Winner (w/ tie) Contracts, the participant awarded the forfeit settles at \$1.00 and the “Tie” Contract settles at \$0.00.

### What if there’s a no contest?

If the governing body declares a no contest, each market settles under its own rules. For fights, see [No contest](#no-contest) in the MMA section.

### What about replayed or protested games?

If a game is replayed in its entirety pursuant to a protest or governing body decision before the Contract’s expiration date, the replay result governs. If the replay happens after expiration, the original result stands and a new market is created for the replayed game.

### Does a venue change affect Contracts?

A venue change has no impact on any active markets. All Contracts remain valid and orders remain open regardless of any change to the location, including changes to a neutral site or different stadium.

***

## Futures & Qualifiers

### How does settlement work?

A Futures market is settled using results from multiple games or rounds, such as a championship or season-long award. Futures settle on the participant officially declared winner by the governing body, typically at the moment of the trophy presentation or final awards announcement. A team or player Contract may settle at \$0.00 as soon as it is mathematically impossible for them to win or qualify and that elimination has been officially recognized by the governing body.

A Qualifier Contract settles at \$1.00 when the governing body officially declares that the participant has met the qualification criteria for the event. Qualification may be determined through any officially recognized path: league standings or points accumulation, tournament progression, direct selection or invitation by the governing body, or performance-based criteria.

### What if a team is rebranded, relocated, or renamed?

Futures placed before the change remain valid and follow the team under its new name or location, as long as the governing body continues to recognize the team as the same competitive entity.

### How do elimination and qualification work?

* **Futures.** If a team is eliminated from a championship (e.g. knocked out of the playoffs), the Contract settles at \$0.00.
* **Qualifiers.** If a team cannot qualify for the specified event or round (e.g. eliminated during the tournament stage and cannot make the playoffs), the Contract settles at \$0.00.

### What if a qualification is reversed before expiration?

If a participant initially qualifies or is eliminated and that determination is later reversed, vacated, or reassigned before the Contract’s expiration date, the Contract settles based on the final official determination as of the expiration date. Reversals announced after expiration do not affect settlement.

***

## Sport-Specific FAQs

All game-level rules in *General Rules* apply to both pregame and in-game trading unless explicitly stated otherwise in a sport-specific section.

***

## Tennis (WTA, ATP, ITF, & UTR)

### When does a match officially begin?

A tennis match officially begins when the first serve is struck. Anything happening before the first serve (cancellation, walkover, withdrawal) is treated as a pre-event scenario and Contracts settle at last fair market prices as of just before the news. This applies to all tennis, including ITF and UTR matches, for matches originally scheduled to start on or after November 22, 2026.

On ITF Men’s and Women’s and UTR matches originally scheduled to start before November 22, 2026, a cancellation, walkover, or withdrawal settles at \$0.50 per Contract.

### Postponement

If a match is postponed and not completed within two weeks of its originally scheduled date and time, all Contracts settle at last fair market prices. This applies to all tennis, including ITF and UTR matches, for matches originally scheduled to start on or after November 22, 2026. Matches originally scheduled to start before that date keep the postponement window in their Contract Terms (two days).

### Mid-match retirement, default, or disqualification

If a player retires, defaults or is disqualified after the first serve, the winner market settles on the official result: whoever is awarded the win settles at \$1.00.

Other markets settle on the play already completed, but only if no possible finish to the match could change the answer. If any finish could, they settle at last fair market prices.

Example: Player A leads 6-4, 2-1 when Player B retires, so 13 games have been played.

| Market | Settles | Why |
| - | - | - |
| Player A to win | \$1.00 | Player A is awarded the match |
| Over 15.5 total games | Yes | The shortest possible finish, 6-4, 6-1, is 17 games |
| Under 15.5 total games | No | Same reason |
| Over 17.5 total games | LFMP | The match could have ended on exactly 17 or gone longer |
| Player A to win the first set | Yes | The first set was completed |
| Player A to win the second set | LFMP | The second set was not finished |
| Player B to win 2-0 in sets | No | Player B already lost the first set |
| Player A to win 2-0 in sets | LFMP | Depends on the unfinished second set |
| Over 2.5 total sets | LFMP | The match could have ended in two sets or gone to three |
| Player A −1.5 games | LFMP | Player B could still have won sets 2 and 3 and led on games |

### Untraditional format

If a match format differs from traditional WTA, ATP, or ITF format, or if formats are updated mid-tournament, all markets stand and resolve on the official governing-body result.

### Venue or surface change

If a match is moved to a different venue, court type, or surface but continues to be played before the expiration date between the same players, the market remains open and trading continues.

***

## Baseball (MLB)

### Game threshold and universal settlement rule

If MLB declares an official result, that result governs settlement for all markets (Winner, Spread, Total) regardless of how many innings were played. The official score at the time of the MLB ruling governs all market settlement.

Example: a game is called due to weather and MLB awards an official result with a score of 1-0. The team leading 1-0 wins the Winner market, +1.5 on the spread settles at \$1.00, and the Totals market settles based on a score of 1-0.

### Doubleheaders

Each game in a doubleheader is an independent Contract. If one game of a scheduled doubleheader is not played on the original date and is not rescheduled before the Contract’s expiration date, that game’s Contracts settle at LFMP. The completed game settles per the official MLB result.

For non-standard doubleheader formats (e.g. seven-inning doubleheaders), the official game threshold is per MLB’s rules for that format.

### Player doesn’t play

If the player doesn’t participate at all, the Contract settles at LFMP.

### Player leaves the game early

Stats accumulated up to that point count per the official box score. If the threshold was already crossed, the Contract settles at \$1.00. If it can no longer be met, it settles at \$0.00.

### Settlement source for awards

Awards settle on the official announcement by the relevant governing body. For BBWAA awards (MVP, Cy Young, Rookie of the Year), the official BBWAA vote result governs settlement.

### Player traded between leagues

If a player is traded between the AL and NL, they are no longer eligible for the league-specific award tied to the league they left. Their Contract for that award (e.g. AL MVP) settles at \$0.00. Applies to MVP, Cy Young, and Rookie of the Year.

***

## Soccer

### Result is regulation time

All markets are based on the result at the end of 90 minutes plus stoppage, unless explicitly stated otherwise. Extra time, golden goals, and penalty shootouts are not included unless the Contract Terms specify otherwise. For any market in which a draw is a listed outcome (league or group-stage matches), the market refers to regulation time only.

### Postponement with home/away flip

If a postponed match is rescheduled with the home and away team designations reversed, the original Contract settles at LFMP because the nature of the match has fundamentally changed.

### Soccer Futures

Unless explicitly designated as a regular-season winner market, Soccer Futures settle on the final competition winner including playoff rounds.

***

## Golf

### How tournament winners are settled

Playoffs are included: if two or more players are tied at the end of regulation and a playoff is conducted, the playoff winner is the tournament winner for settlement purposes.

### Dead heat rules

If two or more players are declared co-winners without a playoff, each winner’s Contract settles at \$1.00 divided by the number of winners, rounded down to the nearest tick. All other player Contracts settle at \$0.00.

### Tournament shortened or canceled

If the governing body declares an official winner, that result governs regardless of how many holes or rounds were completed. If the tournament does not reach the minimum threshold required by the governing body to declare an official winner, all Contracts settle at LFMP.

### Postponement

If a tournament is not completed within two weeks of the originally scheduled date of its final round, all Contracts settle at last fair market prices. This applies to tournaments originally scheduled to start on or after November 27, 2026. Tournaments originally scheduled to start before that date keep the postponement window in their Contract Terms (two days).

***

## MMA

### When does a fight settle at last fair market price?

Only if it never starts. A fight settles at last fair market prices if it is cancelled before the opening bell, or not held within 48 hours of its scheduled time. Once the opening bell sounds, every market settles on the official result, whether that is a win, a draw or a no contest.

### Draws and technical draws

A draw occurs when the judges’ scorecards are equal at the end of the bout. A technical draw occurs when a fight is stopped before the scheduled distance due to an accidental foul and the scorecards are used to determine the result. Both are treated the same way: the winner market settles at \$0.50 for each fighter.

### No contest

If a bout is declared a no contest, each market settles under its own rules. In a typical UFC fight:

* **Winner:** each fighter’s Contract settles at \$0.50, the same as a draw.
* **Markets that need a fighter to win**, such as method of victory, round of victory, or goes the distance: No.
* **Markets that name a no contest**, such as “Will the fight end in a draw or no contest?”: Yes.
* **Timing markets**, such as “Will the fight end before Round 3?”: settle on when the fight stopped.
* **Stat markets**, such as significant strikes: settle on the official stats.

Example: Fighter A vs Fighter B is stopped in Round 2 after an accidental low blow and declared a no contest. Fighter A had landed 23 significant strikes. The winner market settles at \$0.50 each. “Fighter A wins by KO” settles No. “Ends in a draw or no contest” settles Yes. “Ends before Round 3” settles Yes. “Fighter A lands 13+ significant strikes” settles Yes.

### Disqualification or retirement between rounds

If a fighter is disqualified during a bout, the opponent is declared the winner and the opponent’s Contract settles at \$1.00. If a fighter retires between rounds and does not answer the bell for the next round, the bout is deemed to have ended at the conclusion of the previous round and the opponent wins.

### Substitutions and bout changes

* **Fighter substitution.** Contracts on the original fight settle at last fair market prices and a new market is created for the new fight.
* **Round count change** (3 ↔ 5). All existing Winner Contracts remain active and settle on the official result declared by the promotion or sanctioning body.
* **Weight miss or catchweight.** All existing Contracts remain active and settle on the official result declared by the promotion or sanctioning body.

### Postponement

If a fight is not held within 48 hours of its originally scheduled date and time, all Contracts settle at last fair market prices. This applies to fights originally scheduled to start on or after December 5, 2026. Fights originally scheduled to start before that date keep the postponement window in their Contract Terms (two weeks).

***

## NHL

### Overtime and shootouts

* **Regular season.** If tied after 60 minutes of regulation, a 5-minute 3-on-3 sudden-death overtime is played. If still tied, a shootout determines the winner. All Winner, Spread, and Total markets include overtime and shootout results unless explicitly stated otherwise. The shootout winner is credited with one goal in the official NHL recorded score, and that score governs settlement for all markets.
* **Playoffs.** Full 5-on-5 sudden-death overtime periods continue until a goal is scored. There is no shootout. All overtime periods count toward Winner, Spread, and Total markets.

***

## Basketball (NBA / NCAA)

### Overtime

All Winner, Spread, and Total markets include overtime unless explicitly stated. Overtime periods continue until a winner is determined; there are no ties. The official final score after all overtime periods governs settlement.

### NBA player prop stat corrections

NBA player prop Contracts no longer settle on the first official game book. Stat corrections the NBA makes before a Contract settles are reflected in its settlement. Stat corrections made after settlement do not affect it. This applies to NBA player prop Contracts created on or after December 19, 2026 at 4:00 PM ET.

NBA player prop Contracts created before that time settle under the rules they were created with: on the first official game book the NBA releases after the game concludes, and stat corrections made after that game book is released do not affect settlement. That rule covers Points, Assists, Rebounds, Points+Rebounds+Assists, Threes, Blocks, Steals, Double-Double, and Triple-Double markets on games played from November 16, 2026.

***

## Cricket

### Tie, draw, or no-result

If a match ends in a tie, draw, no result (NR), abandonment, or cancellation and no official winner is declared, all markets settle at \$0.50.

### Forfeit, disqualification, or concession

* **Before the match begins.** All markets settle at \$0.50.
* **After the match has begun.** If the governing body declares an official winner, the market settles based on that result.

### Insufficient play

If play begins but insufficient play occurs to determine an official result, all markets settle at \$0.50.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.