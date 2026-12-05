<p align="center"><a href="https://www.teleint.com/en"><img src="bilder/teleint-cockpit-en.png" alt="Teleint Cockpit – all channels, clear margins, full control"></a></p>

# Teleint Cockpit – All channels. Clear margins. Full control.

*More time for family and friends.*

**Odoo Amazon connector and MCP server in one:** teleint links Amazon Seller Central, TikTok Shop, Etsy and eBay (read) with Odoo 19 and with your AI. It turns the Amazon settlement report into bookings for Odoo or a DATEV export for your tax advisor, and shows the real profit per order.

Connect Amazon, TikTok Shop and Etsy, and read your eBay offers. Teleint Cockpit brings together orders, stock levels, settlements and financial data, calculates your actual profit and runs your trading workflows, with or without an ERP. Your own AI (Claude, ChatGPT or your own agent) connects to it as a connector and works within the rights you give it.

- **Marketplaces in one place:** Amazon, TikTok Shop and Etsy in one place, including several shops per marketplace.
- **Settlements:** Read payouts from every marketplace by month and tick off open items.
- **Real profit:** Fees, shipping, FBA and purchasing per order, product and country.
- **AI with approval:** Claude, ChatGPT or your own agents read along and only make changes after your “yes”.
- **With or without an ERP:** Odoo 19 in draft mode or a DATEV/CSV file for your tax advisor.
- **Multiple companies:** For sellers, agencies and businesses with several companies and shops.

Why we built it: [Our story as sellers](OUR-STORY.md) · Start: https://app.teleint.com/registrieren · [View the interface](https://www.teleint.com/en) · Deutsch: [LIESMICH.md](LIESMICH.md)

This repository contains the documentation of the connector. The server itself is run by teleint; there is nothing to install. The source code is private.

**Full guide (German, with screenshots): [guide/README.md](guide/README.md)** – orders, products, marketplaces, Odoo, shipping, accounting and AI.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/start/teleint-in-5-minuten-dunkel.png"><img src="guide/bilder/start/teleint-in-5-minuten.png" alt="The teleint menu next to the cockpit of an example company (test company, customer data greyed out)" width="100%"></picture>

*All screenshots in this repository show teleint with invented example data.*

## Revenue is visible. Real profit needs clean data.

Teleint Cockpit turns your marketplace data into clear decisions: what each order really earns, where fees are too high and what is still open.

- All marketplaces in one report
- See your real profit instead of revenue only
- Amazon ships your FBA stock for orders from other channels too (MCF)
- Stock per shop with a switch, so nothing is sold twice
- An AI that works along with you, and only after your “yes”

![Overview & finance cockpit with the expense and profit waterfall (demo data from www.teleint.com)](bilder/cockpit-wasserfall-en.png)

## How it works – live in 3 steps

No lengthy consulting project, no duplicate data entry. You connect Odoo, define your safety net and keep an eye on every euro right away.

### 1. Connect Odoo & marketplaces

Link your Odoo database (Community or Enterprise) and Amazon, TikTok Shop or Etsy through the guided connection (OAuth / API). eBay is connected for reading. Odoo stays your master data source.

- Products, variants and stock come from Odoo

### 2. Choose rules & draft mode

Safety net: decide per marketplace whether orders, supplier orders and monthly settlements are first created as an unposted draft in Odoo.

- Full control before posting

### 3. Check settlements & see profit

Tracking numbers go back to the marketplace once you have allowed it, FBA and shipping fees flow into your profit, and at month end the finished batch of drafts is waiting.

- Real net profit per product and channel

## Every order on one line – one click shows everything

Marketplace, customer, item, shipping method, status and result side by side. Under “Details” you see costs, the order in Odoo, supplier, tracking number, invoice and history. The five steps of an order: 1 Fetched from marketplace · 2 Sales order in Odoo · 3 Purchase or warehouse · 4 Tracking number · 5 Reported to marketplace.

## Four modules that noticeably ease your daily work

### 01 · Orders & dropshipping

**Orders in Odoo, including a dropshipping purchase proposal.** Orders from TikTok Shop and Etsy land cleanly matched as an Odoo sales order (`sale.order`), created as a draft. Amazon orders are fetched by Odoo itself; teleint compares them. If a product ships directly from the supplier, teleint prepares the matching purchase draft.

- Customer order and supplier order linked in 1 step
- Tracking numbers go back to the marketplace once you have allowed it

### 02 · Multi-channel products & AI studio

**Your Amazon offers – also on TikTok Shop and Etsy.** Transfer existing Amazon offers with images, texts and variants to other channels as drafts. You check the details and approve them; the products stay linked to Odoo. Your AI writes sales titles, bullet points and translations for the target countries, for example Germany, France, Italy and Spain.

- Character limits of Amazon, TikTok and Etsy are taken into account
- Individual selling prices per marketplace and target country

### 03 · Stock, FBA & real shipping costs

**Own warehouse, Amazon FBA and dropshipping separated, including real profit.** Teleint combines your Odoo purchase prices with the exact FBA fees, carrier rates and marketplace commissions. So you see your real net profit on every single order.

- Stock view with Odoo stock and Amazon FBA stock side by side, with hints such as “cost missing” or “reorder”

### 04 · Settlements & accounting

**Tick off payout reports in 3 steps – clear even without an accounting degree.** Teleint fetches the payout reports from Amazon and the other marketplaces, translates fee codes into plain language and assigns them to the right accounts (for example 4000, 7431, 2790). With 1 click the batch draft is created in Odoo, or you export the data for DATEV.

- Plain-language cash flow: customer revenue − fees = bank receipt
- Export formats: DATEV, CSV and Excel

## Native integration for Odoo 19

The lightweight companion module `teleint_connector` connects directly to the standard objects of Odoo Community and Enterprise, without bending your Odoo core. Request the module: support@teleint.com

- **`sale.order` & `purchase.order`, sales and purchase orders:** clean creation including fiscal position (EU OSS / domestic), delivery address and optional draft status.
- **`stock.picking` & `product.product`, stock and tracking numbers:** available quantities from Odoo and the return of parcel tracking codes.
- **`account.move` (draft-safe), posting drafts and payouts:** batch postings per payout period with an exact split across revenue, fee and clearing accounts.

## Chat with your shop data

Chat with your shop data via compatible AI assistants such as Claude, ChatGPT, Gemini or private agents such as Hermes & OpenClaw. Teleint connects your business systems with compatible AI assistants via MCP (Model Context Protocol). Availability depends on the AI provider and its subscription. Teleint handles all data preparation, calculation and channel logic in the background; your AI queries and acts exactly within the rights you have granted.

- **Anthropic Claude:** connection via MCP
- **OpenAI ChatGPT:** Business, Enterprise, Edu
- **Google Gemini:** app or Enterprise
- **Private agents:** Hermes & OpenClaw, via MCP

## Features by area

The guide behind the links is written in German.

### Cockpit

- Key figures across all marketplaces: gross revenue, expenses and fees, net profit, orders and average basket, filtered by platform and period.
- A waterfall from gross revenue down to the real net profit: VAT, cost of goods, marketplace fees, shipping, returns, ads, Amazon subscription and storage fees.
- Result per article, platform and country, with every fee on its own line.
- Cards for open points, so you see what needs doing today.
- Comparison of your platforms with their payouts.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/cockpit/kennzahlen-dunkel.png"><img src="guide/bilder/cockpit/kennzahlen.png" alt="Cockpit with the four key figures and the trend (test company, customer data greyed out)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/cockpit/wasserfall-dunkel.png"><img src="guide/bilder/cockpit/wasserfall.png" alt="Expense and profit waterfall down to the real net profit (test company, customer data greyed out)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/cockpit/ergebnis-je-artikel-dunkel.png"><img src="guide/bilder/cockpit/ergebnis-je-artikel.png" alt="Result per product, expanded: one product per marketplace and country, for example Amazon IT, TikTok DE, Etsy AT (test company, customer data greyed out)" width="100%"></picture>

*Result per product, expanded: one product per marketplace and country, for example Amazon IT, TikTok DE, Etsy AT (invented data)*

More: [Cockpit guide](guide/cockpit/README.md)

### Orders

- All marketplaces and your Odoo orders in one list, with search by name, order number, SKU or tracking number.
- Filters by state, for example order missing in Odoo, tracking number missing or shipping failed.
- For TikTok Shop and Etsy, teleint creates the sales order in Odoo as a draft. Amazon orders are fetched by Odoo itself; teleint only compares them.
- Confirm the shipment, enter the tracking number and report it to the marketplace once you have allowed that.
- Invoice drafts per order or as a monthly batch.
- Refunds and returns in one view, with a credit note in Odoo as far as you allow it.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/bestellungen/bestellung-aufgeklappt-dunkel.png"><img src="guide/bilder/bestellungen/bestellung-aufgeklappt.png" alt="An order opened: order, order & supplier, shipping & invoice, accounting (test company, customer data greyed out)" width="100%"></picture>

More: [Orders guide](guide/bestellungen/README.md)

### Products and listings

- Odoo is your product master with all variants. Per product you see where it is offered on Amazon, TikTok Shop and Etsy, country by country.
- Marketplace listings are matched to Odoo products by SKU, then by EAN. Suggestions wait for your approval.
- Edit Amazon listings (title, description, bullet points, price, quantity). Before anything is sent, you see “what changes at Amazon”.
- Copy listings to another Amazon country with translated drafts, a test run at Amazon and a markup per target country.
- Prepare Amazon listings as drafts for TikTok Shop and Etsy.
- Ask Amazon buyers for reviews on shipped orders.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/artikel/uebersicht-dunkel.png"><img src="guide/bilder/artikel/uebersicht.png" alt="Products overview with product cards and marketplace tabs (invented data)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/amazon-artikel-kopieren-ki-dunkel.png"><img src="guide/bilder/ki/amazon-artikel-kopieren-ki.png" alt="Copying Amazon listings to another country with the AI (invented data)" width="100%"></picture>

More: [Products guide](guide/artikel/README.md) · [Copy Amazon listings with the AI](guide/ki/amazon-artikel-kopieren-ki.md)

### Marketplaces

- Amazon (one connection for all of Europe), TikTok Shop and Etsy: orders, with tracking numbers going back to TikTok Shop and Etsy.
- eBay: teleint reads listings and offers. It does not write anything to eBay.
- You sign in once at the marketplace and allow access. teleint stores the keys itself, you type nothing.
- Switches per marketplace decide what teleint may send. Every switch takes effect at once and is written to the log.
- Orders are fetched automatically in the background, or by hand with one click.
- Disconnecting removes only the access data. A deleted marketplace goes to an archive where its records stay readable for 7 years.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/marktplaetze/verbinden-dunkel.png"><img src="guide/bilder/marktplaetze/verbinden.png" alt="Connecting marketplaces (invented data)" width="100%"></picture>

More: [Marketplaces guide](guide/marktplaetze/README.md)

### Inventory and Odoo

- Connect Odoo with its address, database and an API key, then check the connection.
- Access is read only until you switch on writing. Each write step has its own tick box, and all are off at the start.
- teleint reads products, prices, stock, accounts, taxes, journals, partners and supplier prices from Odoo.
- It reads the country and tax position of each warehouse from Odoo and does not change them.
- New products can be created in Odoo if you allow it. Creating a product never posts anything.
- Without Odoo: upload your product list as Excel or CSV, or take the products from your marketplaces.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/warenwirtschaft/odoo-verbinden-dunkel.png"><img src="guide/bilder/warenwirtschaft/odoo-verbinden.png" alt="Connecting Odoo with access, permissions and warehouse tax (invented data)" width="100%"></picture>

More: [Inventory and Odoo guide](guide/warenwirtschaft/README.md)

### Shipping and stock

- Enter what a parcel really costs: FBA fees from the latest Amazon report, your own shipping prices by carrier, country and weight, and prices per dropship supplier.
- These prices feed shipping costs, profit and margin in the cockpit and on every order card.
- A stock view with Odoo stock, Amazon FBA stock, days of cover and stock value at cost, with hints such as “cost missing” or “reorder”.
- Amazon shipping templates and Etsy shipping profiles in one place.
- Nothing from this page is sent to Amazon, Odoo or your supplier.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/versand/versand-und-lager-dunkel.png"><img src="guide/bilder/versand/versand-und-lager.png" alt="Shipping and stock with parcel prices and stock tabs (test company, customer data greyed out)" width="100%"></picture>

More: [Shipping and stock guide](guide/versand/README.md)

### Accounting

- Amazon settlements are fetched, checked against the payout and listed with what is missing per order.
- Settlements, invoices and credit notes go to Odoo as unposted drafts. Posting directly happens only if the owner switches on “Post directly”.
- Incoming invoices: upload a PDF, photo or e-invoice, let your AI read it and suggest accounts, and get a draft in Odoo.
- Tax file, fee booking, account rules per country and a month check with a traffic light before you lock the month.
- Locked months stay locked. A handover report is available as PDF and CSV.
- Exports as DATEV, CSV or Excel for your tax advisor or when you have no Odoo.
- teleint never makes payments, never reconciles bank statements, never sends e-mails from Odoo, and never deletes anything that was posted.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/buchhaltung/abrechnungen-dunkel.png"><img src="guide/bilder/buchhaltung/abrechnungen.png" alt="Amazon settlements with payout check and open points (test company, customer data greyed out)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/buchhaltung/eingang-dunkel.png"><img src="guide/bilder/buchhaltung/eingang.png" alt="Incoming invoices with the AI’s suggestion and the booking preview (test company, customer data greyed out)" width="100%"></picture>

More: [Accounting guide](guide/buchhaltung/README.md)

### AI

- Connect the AI you already use. teleint has no AI built in and calls none itself.
- Rights per area, in four levels, set by the owner.
- Every change goes through a numbered preview.
- The button “✦ Ask AI” sits on almost every page and hands your AI the page you are looking at as a task.
- Your own instructions for recurring jobs, such as the settlements of a month.
- A log of every call, including pure reads.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/rechte-dunkel.png"><img src="guide/bilder/ki/rechte.png" alt="Rights per area in the AI menu (invented data)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/aenderungen-dunkel.png"><img src="guide/bilder/ki/aenderungen.png" alt="Changes tab with open previews and old and new values (invented data)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/ki-fragen-dunkel.png"><img src="guide/bilder/ki/ki-fragen.png" alt="The “Ask AI” button on a page (invented data)" width="100%"></picture>

More: [AI guide](guide/ki/README.md) · [Tools](TOOLS.md)

## How the AI works safely

![How your AI works with teleint: rights per area, tested tools, preview, log](bilder/so-arbeitet-die-ki.png)

The owner of the company decides what the AI may do, per area, in teleint under *AI › Settings and permissions*. Four levels:
**Off · Read · Draft · Change** (for documents, orders and settlements the top level is called *Post/Confirm*).

- **Off:** the AI sees nothing in that area.
- **Read:** it looks and calculates. Changes it can only suggest.
- **Draft:** after your “yes” it creates drafts such as documents, orders or products. It does not post, confirm or send.
- **Change:** after your “yes” it carries the change out itself.

![Rights per area in teleint (example data)](bilder/rechte.png)

![A preview: old → new, carried out only after “yes” (example data)](bilder/vorschau.png)

- Every change starts as a numbered preview with the old and the new value per line. Nothing has happened in Odoo or at the marketplace at that point.
- The AI carries it out with `aenderung_ausfuehren` only after your explicit “yes” and only if the level allows it. A line is written only if it still has the old value; if someone changed it in the meantime, it is skipped.
- Sensitive steps (creating an order in Odoo, list prices, a retroactive purchase price, new products, archiving) always need a click by a person in teleint, even on the top level. Sending to Amazon needs a click too, unless the Amazon row is set to “Change”; then your “yes” is enough.
- Many changes can be undone with one click. What is already sent to Amazon, orders in Odoo, posted entries and tracking numbers cannot. The preview says so.
- Odoo: drafts are created unposted. Posting happens only if the owner switched on *Post directly* and you say “post”. teleint never posts into a locked period, never deletes posted entries, never makes payments, bank reconciliations or e-mails from Odoo.
- Every call is logged in teleint (*AI › Log*); there is a limit per minute and per day.
- *Disconnect* stops all tools at once.
- The AI never gets more rights than the user it signed in as. What it may do is the smallest of the connection level, the cap of your plan and the role of the user.
- Customer contact data is off by default.
- Every tool is marked `readOnlyHint` (reads) or `destructiveHint` (changes data), see [TOOLS.md](TOOLS.md).

## Example prompts

- “What needs doing today?”
- “Which orders from yesterday are not shipped yet?”
- “Which orders have no sales order in Odoo yet?”
- “Show me order 302-… with all costs and the margin.”
- “What did I earn per country in October after fees and purchase price?”
- “Which articles have unusually high fees?”
- “Check the Amazon fees of last month against the settlement – what is wrong?”
- “What is missing in the Amazon settlements for October?”
- “Copy my Amazon articles from Germany to Italy.”
- “Translate the sales description of my articles into Italian.”
- “Prepare the shipping confirmation for order 302-…, show me the preview.”
- “Where do I lose money on shipping?”
- “Read the new receipt and suggest accounts.”
- “Which articles have no EAN?”

## Server and sign-in

- Server: `https://app.teleint.com/mcp` (remote MCP, Streamable HTTP)
- Sign-in: OAuth 2.1 with PKCE (S256) and dynamic client registration
- Data: only the company you sign in for, only the areas you switch on
- Language: German and English
- Guide: https://www.teleint.com/ratgeber/ki/verbinden (German) · AI book: https://www.teleint.com/ki-buch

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

## FAQ

**Does teleint post directly in my Odoo accounting?**
No. Teleint first creates sales orders, supplier orders and monthly settlements in Odoo only as unposted drafts. Posting happens only if the owner switched on “Post directly” and you say “post”. It never deletes posted entries and never posts into a locked period.

**How does teleint handle Austrian VAT, German VAT and EU OSS?**
For every marketplace order teleint automatically detects the shipping and destination country and applies the stored Odoo fiscal position (domestic AT, EU OSS or export delivery). Payouts in foreign currencies such as SEK or PLN are also mapped cleanly.

**Does teleint support Amazon FBA as well as own warehouse and dropshipping?**
Yes. For each product you can set whether it ships from your own Odoo warehouse, via Amazon FBA or directly from a supplier (dropshipping). For dropshipping, teleint automatically creates the matching purchase draft in Odoo.

**Can I keep using my existing Odoo products and variants?**
Yes. Odoo remains your only master data system. Teleint reads your existing products, variants (for example different pack sizes), EAN codes and purchase prices from Odoo and connects them with Amazon, TikTok Shop and Etsy. eBay offers are read.

**Which Odoo versions are supported?**
Odoo 19. If you use another version, get in touch with us: support@teleint.com.

**Is the code private?**
Yes. This repository holds the documentation of the connector. teleint runs the server, so there is nothing to install on your side.

**What can the AI change?**
Only what the owner allows, area by area, and only through a numbered preview that you confirm with “yes”. Sensitive steps need a click by a person. On eBay it changes nothing, because teleint only reads there.

**Which AI works?**
Claude, ChatGPT and your own agent, as long as the AI plan supports remote MCP connectors. Claude works best today. teleint itself calls no AI.

**Who sees my data?**
The company behind teleint is Hasanbaba KG in Austria. How data is processed is described in the [privacy policy](https://app.teleint.com/datenschutz). Every call only sees the data of the one company you signed in for.

**Can I use teleint without Odoo?**
Yes. Upload your product list as Excel or CSV, or take the products from your marketplaces. For accounting, teleint creates DATEV, CSV and Excel files.

**What does the AI cost?**
teleint has no AI built in. You use the AI plan you already have. Your teleint plan shows a monthly count of AI requests, and the AI is meant for normal work, not for permanent automated queries or bulk extraction.

## Start

Start: https://app.teleint.com/registrieren

## Privacy and support

- Privacy policy: https://app.teleint.com/datenschutz
- Terms: https://app.teleint.com/agb · Imprint: https://app.teleint.com/impressum
- Support: support@teleint.com (Hasanbaba KG, Hittisau, Austria). Made in Austria, built from our own selling practice.

## License

MIT, see [LICENSE](LICENSE).
