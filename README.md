<p align="center"><a href="https://www.teleint.com/en"><img src="bilder/teleint-cockpit-en.png" alt="Teleint Cockpit – all channels, clear margins, full control"></a></p>

# teleint Cockpit – connector for Claude and other AI assistants

Connect your own AI assistant (Claude, ChatGPT or your own agent) to **teleint**, the hub for online sellers on Amazon, TikTok Shop, Etsy and eBay with Odoo as ERP.
Your AI reads orders, stock, settlements, fees and profit per order and country, and reads Odoo.
It prepares changes (shipping, Amazon listings, Odoo drafts, incoming invoices) as a numbered preview. Nothing is changed without your explicit “yes”.

- Server: `https://app.teleint.com/mcp` (remote MCP, Streamable HTTP)
- Sign-in: OAuth 2.1 with PKCE (S256) and dynamic client registration
- Data: only the company you sign in for, only the areas you switch on
- Language: German and English
- Guide: https://www.teleint.com/ratgeber/ki/verbinden (German) · AI book: https://www.teleint.com/ki-buch

Deutsch: siehe [LIESMICH.md](LIESMICH.md).

**Full guide (German, with screenshots): [guide/README.md](guide/README.md)** – orders, products, marketplaces, Odoo, shipping, accounting and AI.

This repository contains the documentation of the connector. The server itself is run by teleint; there is nothing to install.

![Overview & finance cockpit with the expense and profit waterfall (demo data from www.teleint.com)](bilder/cockpit-wasserfall-en.png)

## Requirements

- A teleint account (https://app.teleint.com/registrieren)
- An AI plan that supports remote MCP connectors (for Claude: a paid plan)

## Set up in Claude

1. Claude › Settings › Connectors › **Add custom connector**
2. Name `teleint`, URL `https://app.teleint.com/mcp`
3. **Connect** – sign in to teleint, pick the company and confirm the rights
4. In a new chat ask: “What can teleint do for me?”

![Connect in teleint › AI › Settings and permissions (example data)](bilder/verbinden.png)

Claude Code:

```
claude mcp add --transport http teleint https://app.teleint.com/mcp
```

Other MCP clients: see [example-config.json](example-config.json).

![How your AI works with teleint: rights per area, tested tools, preview, log](bilder/so-arbeitet-die-ki.png)

## Rights and safety

The owner of the company decides what the AI may do, per area, in teleint under *AI › Settings and permissions*. Four levels:
**Off · Read · Draft · Change** (for documents, orders and settlements the top level is called *Post/Confirm*). The AI never gets more rights than the user it signed in as. *Disconnect* stops all tools at once.

![Rights per area in teleint (example data)](bilder/rechte.png)

![A preview: old → new, carried out only after “yes” (example data)](bilder/vorschau.png)

- Every tool is marked `readOnlyHint` (reads) or `destructiveHint` (changes data), see [TOOLS.md](TOOLS.md).
- Changes to marketplaces and Odoo go through a numbered preview with old and new values. The AI carries it out with `aenderung_ausfuehren` only after your explicit “yes” and only if the level allows it; sensitive steps (e.g. sending to Amazon, new products, list prices) always need a click by a person in teleint.
- Odoo: drafts are created unposted. Posting happens only if the owner switched on *Post directly* and you say “post”. teleint never posts into a locked period, never deletes posted entries, never makes payments, bank reconciliations or e-mails from Odoo.
- Customer contact data is off by default.
- Every call is logged in teleint (*AI › Log*); there is a limit per minute and per day.

## Example prompts

- “Which orders from yesterday are not shipped yet?”
- “What did I earn per country in October after fees and purchase price?”
- “Check the Amazon fees of last month against the settlement – what is wrong?”
- “Prepare the shipping confirmation for order 302-…, show me the preview.”

## Privacy and support

- Privacy policy: https://app.teleint.com/datenschutz
- Terms: https://app.teleint.com/agb · Imprint: https://app.teleint.com/impressum
- Support: support@teleint.com (Hasanbaba KG, Hittisau, Austria)

## License

MIT, see [LICENSE](LICENSE).
