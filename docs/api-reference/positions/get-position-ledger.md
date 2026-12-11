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

# Get position ledger

> Returns historical position changes for an account.



## OpenAPI

````yaml /institutional/oapi-schemas/positions-schema.json get /v1/positions/ledger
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
  /v1/positions/ledger:
    get:
      tags:
        - Positions
      summary: Get position ledger
      description: Returns historical position changes for an account.
      operationId: PositionAPI_GetPositionLedger
      parameters:
        - name: account
          in: query
          required: true
          schema:
            type: string
          description: >-
            Required. Fully qualified resource name of the account. Example:
            `firms/ISV-Alice/accounts/alice-trading`.
        - name: symbol
          in: query
          required: false
          schema:
            type: string
          description: Optional. Filter by instrument symbol.
        - name: startTime
          in: query
          required: false
          schema:
            type: string
            format: date-time
        - name: endTime
          in: query
          required: false
          schema:
            type: string
            format: date-time
        - name: pageSize
          in: query
          required: false
          schema:
            type: integer
            format: int32
            maximum: 1000
        - name: pageToken
          in: query
          required: false
          schema:
            type: string
        - name: newestFirst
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
                $ref: '#/components/schemas/v1GetPositionLedgerResponse'
components:
  schemas:
    v1GetPositionLedgerResponse:
      type: object
      properties:
        entries:
          type: array
          items:
            $ref: '#/components/schemas/v1PositionLedgerEntry'
          description: Position ledger entries for the requested account / time window.
        nextPageToken:
          type: string
          description: >-
            Pagination token to fetch the next page. Empty when there are no
            more results.
        eof:
          type: boolean
          description: '`true` when this response contains the final page of results.'
    v1PositionLedgerEntry:
      type: object
      properties:
        id:
          type: string
          description: Unique entry identifier.
        account:
          type: string
          description: Account this entry belongs to.
        symbol:
          type: string
          description: Instrument symbol.
        quantityChange:
          type: string
          format: int64
          description: Change in net position quantity (after - before).
        costChange:
          type: string
          format: int64
          description: Change in cost basis (after - before).
        realizedChange:
          type: string
          format: int64
          description: Change in realized P&L (after - before).
        netPosition:
          type: string
          format: int64
          description: Net position quantity after this change.
        cost:
          type: string
          format: int64
          description: Cost basis after this change.
        realized:
          type: string
          format: int64
          description: Cumulative realized P&L after this change.
        updateTime:
          type: string
          format: date-time
          description: Timestamp of the position change.
        updateBusinessDate:
          type: string
          description: Business date for this change in `YYYY-MM-DD` format.
        description:
          type: string
      description: >-
        A single position ledger entry. Each entry represents a transition
        between two position snapshots, with the change fields derived from the
        exchange's before/after snapshots: `quantityChange = after.netPosition -
        before.netPosition`, `costChange = after.cost - before.cost`,
        `realizedChange = after.realized - before.realized`. The cumulative
        fields (`netPosition`, `cost`, `realized`) reflect the state immediately
        after this change.
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.