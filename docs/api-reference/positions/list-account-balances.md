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

# List account balances

> Lists all currency balances in an account



## OpenAPI

````yaml /institutional/oapi-schemas/positions-schema.json post /v1/positions/balances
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
  /v1/positions/balances:
    post:
      tags:
        - Positions
      summary: List account balances
      description: Lists all currency balances in an account
      operationId: PositionAPI_ListAccountBalances
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/v1ListAccountBalancesRequest'
        description: Request to list all balances in an account.
        required: true
      responses:
        '200':
          description: A successful response.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/v1ListAccountBalancesResponse'
components:
  schemas:
    v1ListAccountBalancesRequest:
      type: object
      properties:
        name:
          type: string
          description: Fully qualified resource name of the account.
      description: Request to list all balances in an account.
    v1ListAccountBalancesResponse:
      type: object
      properties:
        balances:
          type: object
          additionalProperties:
            $ref: '#/components/schemas/v1GetAccountBalanceResponse'
      description: Response with all account balances by currency.
    v1GetAccountBalanceResponse:
      type: object
      properties:
        balance:
          type: string
        capitalRequirement:
          type: string
        excessCapital:
          type: string
        buyingPower:
          type: string
        securities:
          type: object
          additionalProperties:
            $ref: '#/components/schemas/polymarketV1SecurityEntry'
        totalSecurityNotionalValue:
          type: string
        totalSecurityAvailableValue:
          type: string
        openOrders:
          type: string
          description: >-
            Amount reserved for working orders in this balance calculation. On
            accounts with per-symbol risk checks, this can be `"0"` even with
            working orders because the request has no symbol parameter. Use `GET
            /v1/trading/orders/open` to list working orders.
        alternateCapitalRequirementCurrency:
          type: string
        alternateCapitalRequirement:
          type: string
        unsettledFunds:
          type: string
        marginRequirement:
          type: string
        updateTime:
          type: string
          format: date-time
      description: Response with account balance details.
    polymarketV1SecurityEntry:
      type: object
      properties:
        balance:
          type: string
        marketValue:
          type: string
        haircut:
          type: string
          format: int64
        notionalValue:
          type: string
        availableValue:
          type: string
      description: SecurityEntry describes the valuation of a security.
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.