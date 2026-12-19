# Clear for Spain MCP server

UK police certificate (ACRO) + apostille + Spanish sworn translation for visas: rules, price, order.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://clearforspain.com/mcp`. Official MCP Registry name: `com.clearforspain/clearforspain`. Docs: https://clearforspain.com/agents

## Tools

- `check_uk_police_certificate_for_visa`: Use this when someone asks what UK police certificate (ACRO) they need for a Spanish visa (non-lucrative, digital nomad, student), Spanish residency or nationality, a Portugal D7 or digital nomad visa, teaching abroad or another Hague country: whether it needs an apostille and a Spanish sworn translation, how recent it must be, what they must get elsewhere, and whether it can arrive before their appointment. Returns each requirement (and whether Clear for Spain covers it), the official sources with the date checked, the do-it-yourself cost, the price, the worst-case date it is in hand and a prefilled order link. Do not use for DBS checks or other countries' records. Free; from £99 (apostille only) to £349 (Spain bundle).
- `quote_uk_police_certificate`: Use this when someone wants the price of getting their UK police certificate (ACRO) with the FCDO apostille, and for Spain a Spanish sworn translation, delivered to the UK, Spain/Europe or elsewhere, or a link to order. Returns the price lines from the site's price list, the GBP total with official fees included, what is included, the worst-case date in hand and the prefilled order link whose Pay button shows the same total. Do not use for DBS checks. Free; Spain bundle £349, certificate + apostille £229, apostille only £99.
- `get_clear_for_spain_order_status`: Use this when a Clear for Spain buyer asks where their order is and gives their order page link (clearforspain.com/order/…) or the id in it. Returns the order number, the package, the current step (paid, details received, applied to ACRO, certificate issued, apostilled, translated, on its way, delivered) and the order page link. No names or addresses are returned. Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://clearforspain.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http clearforspain https://clearforspain.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/clearforspain-mcp` then `/plugin install clearforspain@clearforspain-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/clearforspain-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=clearforspain&config=eyJ1cmwiOiJodHRwczovL2NsZWFyZm9yc3BhaW4uY29tL21jcD9zcmM9Y3Vyc29yIn0=)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522clearforspain%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fclearforspain.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://clearforspain.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/clearforspain-mcp` (skill `uk-police-certificate-spain-visa`)
- **No MCP?** POST JSON to `https://clearforspain.com/agent-api/v1/<tool>` ([OpenAPI](https://clearforspain.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://clearforspain.com/privacy · Support: hello@clearforspain.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://clearforspain.com.
