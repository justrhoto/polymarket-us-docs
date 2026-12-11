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

# ISVs

> Independent Software Vendors building a trading experience on Polymarket US.

Independent Software Vendors (ISVs) provide the software experience for retail traders on Polymarket US. ISVs are **not** brokers and carry no broker registration. You integrate using the **same workflow** as Introducing Brokers — see [Your Role](https://docs.polymarket.us/partners/your-role.md) for what that involves and the [Integration Journey](https://docs.polymarket.us/partners/integration-journey.md) for the end-to-end build path.

> [!NOTE]
>
> **Audience: business and onboarding leads.** This page covers ISV eligibility and agreements. Developers can go straight to the [Integration Journey](https://docs.polymarket.us/partners/integration-journey.md).

## Overview

> [card] [ISV Connectivity Agreement](https://drive.google.com/uc?export=download\&id=1cKsp4HrXEfU6_tduZxojXlbrB008YsB9)
>
> Download the ISV Connectivity Agreement for Polymarket Exchange

## Requirements

ISVs must provide their users with the appropriate clickthrough agreements during onboarding:

**For Individuals:** [Individual Participant Agreement](https://drive.google.com/uc?export=download\&id=1VpM7iqGY9sX5shA9fSd7gvZObsw3nSzt)

**For Corporate Entities:** [Entity Participant Agreement](https://drive.google.com/uc?export=download\&id=1KTJaIlu_qONjnSlTwsdXnaQ3f7Vjl9xh)

Users must review and accept the terms before beginning KYC verification.

## How ISVs integrate

ISVs use the same end-to-end workflow as all partners. Rather than repeat it here, follow the [Integration Journey](https://docs.polymarket.us/partners/integration-journey.md) — it covers onboarding, authentication, KYC, funding, trading, and monitoring in order.

> [card] [Your Role](https://docs.polymarket.us/partners/your-role.md)
>
> What you do, what Polymarket US does, and what you never handle.

> [card] [Integration Journey](https://docs.polymarket.us/partners/integration-journey.md)
>
> The recommended order to build your integration.

> [!NOTE]
>
> **Participants are provisioned automatically.** When a Retail Participant's KYC is approved, their trading identity and account are created automatically — there is no separate account-creation step. See [Onboard Participants](https://docs.polymarket.us/partners/onboarding/users.md).

> [!NOTE]
>
> **Funding.** Participant trading accounts are funded by your funding entity via [Partner Funding](https://docs.polymarket.us/partners/funding/overview.md) *(Beta)*.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.