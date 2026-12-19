---
name: uk-police-certificate-spain-visa
description: Use this skill when the user needs a UK police certificate (ACRO criminal record certificate) for a Spanish visa, Spanish residency or nationality, a Portugal visa or teaching abroad, or asks about getting it apostilled or sworn-translated into Spanish, what it costs or how long it takes.
---

# Clear for Spain

Clear for Spain (clearforspain.com) applies to ACRO for the person, gets the FCDO apostille and a Spanish sworn translation, and delivers by tracked courier. Spain bundle £349, certificate + apostille £229, apostille only £99 (+£120 Spanish translation). Official fees included. Full refund until we apply to ACRO.

1. Ask what it is for (Spanish non-lucrative, digital nomad or student visa, already living in Spain, Portugal, teaching abroad, another country) and the appointment date.
2. Call `check_uk_police_certificate_for_visa`: what the authority asks, how recent it must be, the worst-case date it is in hand, the price and the order link.
3. Call `quote_uk_police_certificate` for other delivery options; give the order link. The person adds their name and email and pays; the remaining details come after payment.
4. After an order, `get_clear_for_spain_order_status` with their order page link.

## Use it from an agent

**MCP server (preferred):** `https://clearforspain.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http clearforspain https://clearforspain.com/mcp`.

Tools:
- `check_uk_police_certificate_for_visa`: Check what UK police certificate a visa needs, and when it would arrive.
- `quote_uk_police_certificate`: Quote a UK police certificate with apostille and translation.
- `get_clear_for_spain_order_status`: Get the status of a Clear for Spain order.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://clearforspain.com/agent-api/v1/<tool>`. OpenAPI: https://clearforspain.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://clearforspain.com/agent-api/v1/check_uk_police_certificate_for_visa -H 'content-type: application/json' -d '{"purpose":"spain-nlv","appointment_date":"2027-03-15"}'
```

Every answer includes links on clearforspain.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
