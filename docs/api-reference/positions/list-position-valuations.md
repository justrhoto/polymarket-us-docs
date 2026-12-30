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

# List position valuations

> Returns each open position's mark price, market value, and unrealized P&L. Requires `read:positions`. For a historical valuation, supply either `asOfTime` or `asOfDate`.

By default the mark is the last trade since midnight UTC. Set `mark_lookback_days=7` to use the latest trade from the previous seven UTC days if there are no trades today. Check `priceSource` before using the result. See [Mark price fallback](/institutional/positions/overview#mark-price-fallback).



## OpenAPI

````yaml /institutional/oapi-schemas/positions-schema.json get /v1/valuations/positions
openapi: 3.0.3
info:
  title: Positions API
  version: v1.0.0
servers:
  - url: https://api.prod.polymarketexchange.com
    description: Production server
security:
  - bearerAuth: []
tags:
  - name: PositionAPI
paths:
  /v1/valuations/positions:
    get:
      tags:
        - Positions
      summary: List position valuations
      description: >-
        Returns each open position's mark price, market value, and unrealized
        P&L. Requires `read:positions`. For a historical valuation, supply
        either `asOfTime` or `asOfDate`.


        By default the mark is the last trade since midnight UTC. Set
        `mark_lookback_days=7` to use the latest trade from the previous seven
        UTC days if there are no trades today. Check `priceSource` before using
        the result. See [Mark price
        fallback](/institutional/positions/overview#mark-price-fallback).
      operationId: ValuationAPI_ListPositionValuations
      parameters:
        - name: name
          description: Full account name.
          in: query
          required: true
          schema:
            type: string
          example: firms/ISV-Alice/accounts/trading
        - name: symbol
          description: Optional. Filter by symbol.
          in: query
          required: false
          schema:
            type: string
        - name: asOfTime
          description: |-
            Optional. Query valuations as of this timestamp.
            If set, returns historical position valuations.
          in: query
          required: false
          schema:
            type: string
            format: date-time
        - name: asOfDate.year
          in: query
          required: false
          schema:
            type: integer
            format: int32
        - name: asOfDate.month
          in: query
          required: false
          schema:
            type: integer
            format: int32
            minimum: 1
            maximum: 12
        - name: asOfDate.day
          in: query
          required: false
          schema:
            type: integer
            format: int32
            minimum: 1
            maximum: 31
        - name: markPriceType
          description: |-
            Optional. Method for determining mark price. Default is LAST.

             - MARK_PRICE_TYPE_LAST: Last traded price
             - MARK_PRICE_TYPE_VWAP: Volume-weighted average price (notional / volume)
             - MARK_PRICE_TYPE_MID: Mid price ((high + low) / 2)
          in: query
          required: false
          schema:
            type: string
            enum:
              - MARK_PRICE_TYPE_LAST
              - MARK_PRICE_TYPE_VWAP
              - MARK_PRICE_TYPE_MID
            default: MARK_PRICE_TYPE_LAST
        - name: includeZeroPositions
          description: Optional. Include positions with zero quantity. Default is false.
          in: query
          required: false
          schema:
            type: boolean
        - name: pageSize
          description: >-
            Omit both paging parameters to return all matching positions. Pages
            normally contain up to 1,000 positions. With
            `comboMarksFromMarketData`, the limit is 5,000 positions and at most
            1,000 non-combos. Pages can be shorter. Follow `nextPageToken` until
            it is empty.
          in: query
          required: false
          schema:
            type: integer
            format: int32
            minimum: 0
        - name: pageToken
          description: >-
            Pass the previous response's `nextPageToken` to fetch the next page
            with the same filters.
          in: query
          required: false
          schema:
            type: string
        - name: excludeCombos
          description: >-
            Optional. Omit combo positions (today: symbols starting with caoc-,
            ccoc-,

            cwoc- or crossd-, case-insensitive). Default is false.
          in: query
          required: false
          schema:
            type: boolean
        - name: markLookbackDays
          description: >-
            Number of earlier UTC days to search when there are no trades on the
            valuation day. Defaults to 0. Values above 90 are capped at 90. The
            most recent day with trades supplies the mark (`TradeStats:prior`).
            If none qualifies, `priceSource` is `no_data`.
          in: query
          required: false
          schema:
            type: integer
            format: int32
            minimum: 0
            default: 0
          example: 7
        - name: comboMarksFromMarketData
          description: >-
            For current valuations only. Use the last trade in each combo's
            market data snapshot. Snapshot marks have `priceSource` set to
            `MarketData`, omit `markTime`, and ignore `markPriceType` and
            `markLookbackDays`. A snapshot without a trade yields `no_data`.
            Combos without snapshot coverage use trade statistics when
            available.
          in: query
          required: false
          schema:
            type: boolean
        - name: includeComboDetails
          description: >-
            Include legs, results, and scales for combos when available. Use
            pagination for large accounts to keep responses within the REST size
            limit.
          in: query
          required: false
          schema:
            type: boolean
      responses:
        '200':
          description: A successful response.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/v1ListPositionValuationsResponse'
components:
  schemas:
    v1ListPositionValuationsResponse:
      type: object
      properties:
        positions:
          type: array
          items:
            $ref: '#/components/schemas/v1PositionValuation'
          title: Position valuations
        summary:
          $ref: '#/components/schemas/v1AccountValuationSummary'
        nextPageToken:
          type: string
          description: >-
            Token for the next page: empty on the last page. Unset when the
            request

            does not page, so unpaged REST responses keep their shape.
          nullable: true
      description: Response with position valuations.
    v1PositionValuation:
      type: object
      properties:
        account:
          type: string
          title: Trading account (e.g., "firms/ISV-Alice/accounts/trading")
        symbol:
          type: string
          title: Trading instrument symbol
        netPosition:
          type: string
          format: int64
          title: Current net position quantity
        cost:
          type: string
          format: int64
          title: Signed cost basis (scaled integer)
          description: Negative for a long position and positive for a short position.
        realized:
          type: string
          format: int64
          title: Realized profit/loss (scaled integer)
        markPrice:
          type: string
          format: int64
          title: Mark price used for valuation (scaled integer)
          description: >-
            Divide by the instrument's `priceScale` to get the decimal price.
            Check `priceSource` before using a zero value.
        markPriceType:
          $ref: '#/components/schemas/v1MarkPriceType'
        marketValue:
          type: string
          format: int64
          title: Signed market value (scaled integer)
          description: '`netPosition × markPrice`.'
        unrealizedPnl:
          type: string
          format: int64
          title: Unrealized P&L (scaled integer)
          description: >-
            `marketValue + cost` using the signed cost basis. Divide by
            `priceScale × fractionalQtyScale` for the dollar amount.
        valuationTime:
          type: string
          format: date-time
          title: Time of valuation
        priceSource:
          type: string
          description: >-
            `TradeStats` for the valuation day, `TradeStats:prior` for an
            earlier day, or `MarketData` for a combo snapshot. With `no_data`
            (no trade) or `unavailable` (lookup failed), the zero mark is a
            placeholder. Treat the market value and unrealized P&L as missing.
        markTime:
          type: string
          format: date-time
          description: >-
            Midnight UTC on the selected day when lookback is enabled and trade
            statistics supply a mark. For `asOfDate`, a same-day mark uses the
            requested trade date, which starts at 5 PM ET the previous day.
        combo:
          $ref: '#/components/schemas/v1ComboDetails'
      description: PositionValuation represents a position with mark-to-market valuation.
    v1AccountValuationSummary:
      type: object
      properties:
        account:
          type: string
          title: Trading account
        currency:
          type: string
          title: Base currency (e.g., "USD")
        totalCost:
          type: string
          format: int64
          title: Sum of all position costs
        totalMarketValue:
          type: string
          format: int64
          title: Sum of all position market values
        totalUnrealizedPnl:
          type: string
          format: int64
          title: Sum of all unrealized P&L
        totalRealizedPnl:
          type: string
          format: int64
          title: Sum of all realized P&L
        positionCount:
          type: integer
          format: int32
          title: Number of positions
        valuationTime:
          type: string
          format: date-time
          title: Time of valuation
      description: >-
        Totals for the positions returned in this response. With pagination,
        each summary covers only its page.
    v1MarkPriceType:
      type: string
      enum:
        - MARK_PRICE_TYPE_LAST
        - MARK_PRICE_TYPE_MID
        - MARK_PRICE_TYPE_UNSPECIFIED
        - MARK_PRICE_TYPE_VWAP
      description: |-
        MarkPriceType specifies how the mark price is determined.

         - MARK_PRICE_TYPE_LAST: Last traded price
         - MARK_PRICE_TYPE_VWAP: Volume-weighted average price (notional / volume)
         - MARK_PRICE_TYPE_MID: Mid price ((high + low) / 2)
    v1ComboDetails:
      type: object
      properties:
        legs:
          type: array
          items:
            $ref: '#/components/schemas/v1ComboLegDetail'
          description: The legs, in the exchange order.
        priceScale:
          type: string
          format: int64
          description: The combo's price scale (mark_price is in it).
        fractionalQtyScale:
          type: string
          format: int64
          description: The combo's fractional quantity scale (net_position is in it).
      description: A combo instrument's composition and scales, as the exchange defines it.
    v1ComboLegDetail:
      type: object
      properties:
        symbol:
          type: string
          description: The leg market's symbol.
        side:
          $ref: '#/components/schemas/v1Side'
        result:
          $ref: '#/components/schemas/v1ComboLegResult'
        eventDisplayName:
          type: string
          description: >-
            The leg market's event_attributes.event_display_name, as
            RefDataAPI's

            Instrument has it, trimmed. Unset when not known or empty, like
            result.
          nullable: true
        marketTitle:
          type: string
          description: |-
            The leg market's metadata["market_title"], trimmed; unset like
            event_display_name.
          nullable: true
        question:
          type: string
          description: |-
            The leg market's event_attributes.question, trimmed; unset like
            event_display_name.
          nullable: true
      description: One leg of a combo instrument.
    v1Side:
      type: string
      enum:
        - SIDE_BUY
        - SIDE_SELL
      description: Side indicates the side of an Order.
    v1ComboLegResult:
      type: string
      enum:
        - COMBO_LEG_RESULT_UNSETTLED
        - COMBO_LEG_RESULT_WON
        - COMBO_LEG_RESULT_LOST
        - COMBO_LEG_RESULT_PARTIAL
      description: >-
        How a combo leg's market has settled, from the combo's side. A leg pays
        the

        combo its market's final settlement price (the exchange's
        non-preliminary

        EVENT_TIER_1 one, not a daily mark), or one minus it for a SIDE_SELL
        leg, and

        a combo settles at the product of its legs' payouts.

         - COMBO_LEG_RESULT_UNSETTLED: The leg's market has no final settlement yet. A market that is still open
        is taken to have none.
         - COMBO_LEG_RESULT_WON: Settled for the combo: the leg pays it in full.
         - COMBO_LEG_RESULT_LOST: Settled against the combo: the leg pays nothing, so the combo is worth 0
        until the exchange settles it.
         - COMBO_LEG_RESULT_PARTIAL: Settled in part: the leg pays the combo a fraction between 0 and 1 (its
        settlement price for SIDE_BUY, one minus it for SIDE_SELL).
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.