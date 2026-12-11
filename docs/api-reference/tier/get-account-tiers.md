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

# Get account tiers

> Read the maker fee tier and the taker fee tier of an account. Requires a bearer token with `read:accounts` scope. Include `x-participant-id` with the participant ID, in the form `firms/YOUR_FIRM/users/YOUR_USER`. That participant must be authorized for the requested account. The header can be omitted if the access token's `participant_id` claim already selects that participant. Returns 400 when account is missing or is not a valid account name, and 403 when the caller is not permitted to trade the account, also for an account that does not exist. If you receive `403` or `PermissionDenied`, check that a participant is selected and is authorized for the requested account. Having `read:accounts` scope alone does not establish account access.



## OpenAPI

````yaml /institutional/oapi-schemas/tier-schema.json get /v1/tier/account-tiers
openapi: 3.0.3
info:
  title: Tier API
  version: v1.0.0
servers:
  - url: https://api.prod.polymarketexchange.com
    description: Production server
security:
  - bearerAuth: []
tags:
  - name: TierAPI
paths:
  /v1/tier/account-tiers:
    get:
      tags:
        - Tier
      summary: Get account tiers
      description: >-
        Read the maker fee tier and the taker fee tier of an account. Requires a
        bearer token with `read:accounts` scope. Include `x-participant-id` with
        the participant ID, in the form `firms/YOUR_FIRM/users/YOUR_USER`. That
        participant must be authorized for the requested account. The header can
        be omitted if the access token's `participant_id` claim already selects
        that participant. Returns 400 when account is missing or is not a valid
        account name, and 403 when the caller is not permitted to trade the
        account, also for an account that does not exist. If you receive `403`
        or `PermissionDenied`, check that a participant is selected and is
        authorized for the requested account. Having `read:accounts` scope alone
        does not establish account access.
      operationId: TierAPI_GetAccountTiers
      parameters:
        - name: account
          description: >-
            Fully qualified account name, for example
            `firms/YOUR_FIRM/accounts/YOUR_ACCOUNT`.
          in: query
          required: true
          schema:
            type: string
          example: firms/YOUR_FIRM/accounts/YOUR_ACCOUNT
      responses:
        '200':
          description: A successful response.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/v1GetAccountTiersResponse'
components:
  schemas:
    v1GetAccountTiersResponse:
      type: object
      properties:
        makerTier:
          type: integer
          format: int64
          description: >-
            Maker fee tier of the account, from 1 to 4. Tier 1 is the default
            tier.
        takerTier:
          type: integer
          format: int64
          description: >-
            Taker fee tier of the account, from 1 to 4. Tier 1 is the default
            tier.
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

````

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.