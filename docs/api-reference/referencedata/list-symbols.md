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

# List symbols

> Returns a list of symbols on the exchange



## OpenAPI

````yaml /institutional/oapi-schemas/refdata-schema.json post /v1/refdata/symbols
openapi: 3.0.3
info:
  title: Refdata API
  version: v1.0.0
servers:
  - url: https://api.prod.polymarketexchange.com
    description: Production server
security:
  - bearerAuth: []
tags:
  - name: RefDataAPI
paths:
  /v1/refdata/symbols:
    post:
      tags:
        - ReferenceData
      summary: List symbols
      description: Returns a list of symbols on the exchange
      operationId: RefDataAPI_ListSymbols
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/v1ListSymbolsRequest'
        description: Request for listing symbols.
        required: true
      responses:
        '200':
          description: A successful response.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/v1ListSymbolsResponse'
components:
  schemas:
    v1ListSymbolsRequest:
      type: object
      description: Request for listing symbols.
    v1ListSymbolsResponse:
      type: object
      properties:
        symbols:
          type: array
          items:
            type: string
      description: Response with list of symbols.
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.