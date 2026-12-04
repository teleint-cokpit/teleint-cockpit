# teleint tools

All tools of the teleint MCP server (https://app.teleint.com/mcp). *Read* tools only read. *Change* tools change data in teleint; changes in Odoo or on marketplaces always go through a numbered preview and run only after your explicit “yes” (`aenderung_ausfuehren`).

| Tool | Title | Type | What it does |
|---|---|---|---|
| `abrechnung_ansehen` | View settlement | Read | Settled amounts of the marketplaces: totals by fee type, country, month or marketplace, by settlement or order date; with bestellung all lines of one order (including what was booked for a return); gruppe provision = commission in percent steps per marketplace, goods and shipping separately, with exceptions. |
| `abrechnung_vorbereiten` | Settlement: invoices, fee documents, payout (preview) | Read | Prepares one step of the settlement, exactly like the buttons under Accounting › Settlements: rechnungen = missing customer invoices of a settlement (all or the given bestellungen), gutschriften = missing credit notes for refunds of a settlement (Odoo reverses the posted invoice; all or the given bestellungen), gebuehrenbelege = fee documents of the month, auszahlung = payout of a settlement to Odoo, steuerposition = correct the fiscal position on the order or the posted invoice, uid = add the VAT ID from the tax report on the customer (both need their own tick on the Odoo connection). |
| `abrechnungspunkt_antwort_zurueckziehen` | Withdraw answer for a settlement item | Change | Deletes your answer for an order; it disappears at the item in Teleint. |
| `abrechnungspunkt_beantworten` | Answer settlement item | Change | Saves your answer for an order of a settlement; that ticks the item off for you and the answer is shown at the item in Teleint. |
| `abrechnungspunkte_ansehen` | View settlement items | Read | What is still missing in the Amazon settlements of a month, as on the page Accounting › Settlements: without abrechnung the settlements with the number of open items; with abrechnung the items per order and per item type question, way to solve it and where to look; with bestellung tax report, Odoo order, suggested booking and for 0 % the reason (ohne_steuer_grund). |
| `aenderung_ansehen` | View change | Read | Status of a prepared change by number: status and every row with its result. |
| `aenderung_ausfuehren` | Carry out change | Change | Carries out a prepared change by number – only after an explicit “yes” and only if the level of the area is sufficient: “Draft” for changes that only create a draft, otherwise the top level (“Post/Confirm” or “Change”). |
| `aenderung_verwerfen` | Discard preview | Change | Discards a prepared change that has not been carried out, by number; it then counts as expired. |
| `aenderung_zurueck` | Undo change | Change | Sets a carried-out change back to the old values by number; rows someone else changed since then stay. |
| `amazon_attribute_suchen` | Search Amazon fields | Read | Searches the stored Amazon fields of all own listings (no call to Amazon, state of the last product fetch) for an attribute, e.g. |
| `amazon_attribute_vorbereiten` | Change Amazon fields (preview) | Read | Prepares changing or deleting any field (attribute) of existing Amazon listings, e.g. |
| `amazon_felder_laden` | Reload Amazon fields | Read | Fetches all fields of single Amazon listings fresh from Amazon and stores them (read only at Amazon): zeilen with sku and land, at most 20. |
| `amazon_vorbereiten` | Change Amazon listings (preview) | Read | Prepares a change to title, description, bullet points and/or price of Amazon listings, one row per SKU and country. |
| `angebot_neu_vorbereiten` | Odoo: free quotation as draft (preview) | Read | Prepares a free quotation in Odoo – you give customer and lines, without an order. |
| `artikel_vorbereiten` | Products in Odoo (preview) | Read | Prepares product changes in Odoo: product code, EAN, weight, volume, can be sold, can be purchased, active (archive), taxes, category, routes, type, unit and new vendor; also creates new products and categories (required: name, taxes_id, supplier_taxes_id, categ_id, is_storable; uom_id otherwise the Odoo default; look up taxes and categories with odoo_lesen first). |
| `auftrag_steuer_vorbereiten` | Change order: fiscal position, tax, income account (preview) | Read | Like "Change order" in the order card. |
| `auftrag_vorbereiten` | Order to Odoo (preview) | Read | Prepares for TikTok and Etsy orders: create the sales order in Odoo and – depending on the connection settings – confirm it; if it already exists, only confirm. |
| `beleg_ablegen` | Upload a document | Change | Returns a link through which the user uploads a document file (PDF, JPG, PNG, e-invoice): once, 15 minutes. |
| `beleg_ansehen` | View documents | Read | Without input the open documents (gelesen = false: values still missing). |
| `beleg_entwurf_vorbereiten` | Incoming invoice as draft (preview) | Read | Prepares filling the draft incoming invoice in Odoo with the proposal: supplier, number, date, lines with account and tax. |
| `beleg_vorschlag_zurueckziehen` | Withdraw document proposal | Change | Withdraws an own, still open document proposal (e.g. |
| `beleg_vorschlagen` | Propose a document | Change | Stores a booking proposal for an incoming invoice in Teleint, which the user checks there; nothing is written to Odoo. |
| `bestand_ansehen` | View stock | Read | Stock per SKU and marketplace: available, reserved, inbound; 20 per page. |
| `bestellkosten_ansehen` | Costs of an order | Read | Recalculates an order: net revenue, refund, fees, purchase, shipping, result – each line with its origin. |
| `bestellung_ansehen` | View order | Read | One order in detail: status, what is missing, products, shipping route, shipment, Odoo order and invoice; marketplace separate from delivery country. |
| `bestellungen_ansehen` | View orders | Read | Orders with number, date, channel, status, shipping, amount and country; 20 per page, total per currency. |
| `ebay_ansehen` | View eBay items | Read | Stored eBay inventory items with offers (as of the last fetch). |
| `einkaufspreise_ansehen` | View purchase prices | Read | Vendor prices valid today per product from the loaded Odoo data: vendor, price per unit in the given currency, minimum quantity, valid from/to. |
| `einrichtung_ansehen` | View setup | Read | Setup status: each step done or open, what is missing, the next step, link and instructions on how to proceed with the user. |
| `einrichtung_vorschlagen` | Suggest setup | Read | Stores suggestions for company, journals, accounts, taxes, fee groups and marketplace partners. |
| `einstellungen_ansehen` | View settings | Read | Company and connections with their defaults – without passwords, keys and tokens. |
| `ergebnis_ansehen` | View result | Read | Result per product, platform and country (table “Result per product” in the cockpit): units, revenue, fees, goods, result, margin; 20 per page. |
| `etsy_ansehen` | View Etsy listings | Read | Etsy listings with title per language and variations (product_id, price in cents, quantity), as of the last fetch. |
| `etsy_uebertragen_vorbereiten` | Amazon item to Etsy (preview) | Read | Prepares creating an Amazon listing as a new Etsy draft or adding it as a variation to an existing Etsy listing. |
| `etsy_vorbereiten` | Change Etsy listings (preview) | Read | Prepares title and description per language and prices per variation of Etsy listings. |
| `fehler_ansehen` | View errors | Read | What is stuck: connections with errors, orders with problems, open tasks, sold SKUs without product (skus_ohne_artikel) and all active offers without product per marketplace, even without sales (angebote_ohne_artikel). |
| `gebuehren_auskunft_ansehen` | View fee information | Read | What Amazon states as fees per unit: per SKU and country at the current sales price, by type, with percent of the gross price. |
| `gebuehren_pruefen` | Check fees | Read | Products whose fees are above the threshold and at least 5 percentage points above the average of their platform. |
| `ki_aufgabe_setzen` | Set AI task | Change | Set the status of your task: in_arbeit when you start, wartet_klick when only a click by the user is missing (name page, button and link in antwort), erledigt when everything is done; antwort = briefly what you did. |
| `ki_aufgaben_ansehen` | View AI tasks | Read | Your task folder in Teleint: questions the user sent you with “Ask AI” (last 10, newest first). |
| `kopie_senden_vorbereiten` | Send draft to Amazon (preview) | Read | Prepares sending Amazon drafts (ids from kopien_ansehen) to Amazon. |
| `kopien_ansehen` | View drafts (copies) | Read | Shows the drafts from “Copy to …” with status (entwurf, gesendet, fehler), texts, price and missing required fields. |
| `kopieren_vorbereiten` | Copy item (preview) | Read | Prepares copying an Amazon item as a draft to another country or platform (e.g. |
| `kundennachrichten_ansehen` | View customer messages | Read | Messages from customers about orders: date, channel, order number, subject, message text, status (offen = open, beantwortet = answered) and a saved draft reply; 20 per page. |
| `land_fehlt_ansehen` | What is missing in a country? | Read | Shows for each Amazon SKU of the source country (default DE) whether the item already exists in the target country (aktiv), as a draft or not at all (fehlt), with a price suggestion from the price rule and what is still missing there (title, price, required fields, Amazon requirements of the product type). |
| `marge_pruefen` | Check margin | Read | Calculates a new supplier price list (or new sales prices) against your sales: changed prices, old and new margin per platform and country, sales price for the target margin. |
| `marktplatz_felder_laden` | Fetch marketplace fields again | Read | Fetches TikTok products (product_id), eBay items (SKU) or with alle = true all items of a TikTok, eBay or Shopify channel with all fields again – read-only at the marketplace, stored with us. |
| `nach_sperre_vorbereiten` | Post a document before the Odoo lock on the first open day (proposal) | Read | If the date of an invoice or credit note (order number) is in a period locked in Odoo: do not post into it and do not leave it. |
| `odoo_bisher_gebucht` | Posted so far | Read | How Odoo has been posted so far (read only): per account and tax the number, total and last date of posted lines, most frequent first; without a period the last 12 months. |
| `odoo_buchen_vorbereiten` | Odoo: post drafts (preview) | Read | Prepares posting drafts in Odoo – invoice, credit note, vendor bill, vendor credit note. |
| `odoo_entwurf_loeschen_vorbereiten` | Odoo: delete own drafts (preview) | Read | Prepares deleting drafts in Odoo – only entries Teleint created itself (invoices, credit notes, fee bills, payouts of the settlement) that were never posted. |
| `odoo_felder` | View Odoo fields | Read | Fields of an Odoo model with name, type, relation and label; blocked fields are missing. |
| `odoo_lesen` | Read Odoo | Read | Reads records of an Odoo model (read only): filter as Odoo domain, fields, order, page, at most 100 per page. |
| `odoo_neu_laden` | Reload Odoo data | Change | Reloads master data from Odoo into Teleint (company, accounts, taxes, journals, partners, products, supplier prices), like the nightly run. |
| `odoo_stammdaten_vorbereiten` | Odoo: accounts, fiscal positions, account mappings and taxes (preview) | Read | Prepares creating new accounts, fiscal positions, account mappings and taxes in Odoo. |
| `odoo_steuerpositionen` | View fiscal positions | Read | All fiscal positions from Odoo with their tax mapping (which tax is replaced by which) and account mapping (which income account is replaced by which), with account numbers and tax names. |
| `odoo_summen` | Odoo totals | Read | Totals per group from Odoo (read only), e.g. |
| `pflichtfelder_ansehen` | View Amazon required fields | Read | Shows all fields of an Amazon draft as on Products › Drafts: required by Amazon (per product type and target country), allowed values, value per field with origin (neu, entwurf, ki, quelle, fehlt) and what is still missing. |
| `preise_vorbereiten` | Prices in Odoo (preview) | Read | Prepares purchase prices (new vendor line from a date, the old one ends the day before) and list prices in Odoo. |
| `probe_ansehen` | View trial posting | Read | How an Amazon settlement would be posted: lines with account, text, origin, debit and credit in euros (customer receipts combined per account, without names). |
| `rechnung_neu_vorbereiten` | Odoo: free invoice as draft (preview) | Read | Prepares a free invoice in Odoo – you give customer and lines, without an order. |
| `rechnung_vorbereiten` | Invoice from a delivered order (preview) | Read | Without auftraege: list of delivered, uninvoiced Odoo orders of the released sales teams (grund = why it is not possible, null = possible; cent = gross order total). |
| `regel_vorbereiten` | Create or change a rule (preview) | Read | Create a workflow rule (without regel), change it, switch it on or off (with regel from regeln_ansehen). |
| `regeln_ansehen` | View rules | Read | All rules of the merchant as on the page Accounting › Rules. |
| `sendung_vorbereiten` | Enter tracking number (preview) | Read | Tracking number for an order. |
| `shopify_ansehen` | View Shopify products | Read | Fetched Shopify products with variants (price in cents, stock), as of the last fetch. |
| `support_ansehen` | View support requests | Read | Status of a support request (nummer, e.g. |
| `support_melden` | File a support request | Change | Report a bug, something missing, an improvement or an add-on module to the Teleint team – with an exact description (what was done, what was expected, what happened, where). |
| `texte_vorbereiten` | Product texts in Odoo (preview) | Read | Prepares product texts in Odoo per language: name, sales and purchase description, meta title, meta description, keywords. |
| `tiktok_ansehen` | View TikTok products | Read | Stored TikTok products (as of the last fetch). |
| `tiktok_vorbereiten` | Create TikTok drafts (preview) | Read | Prepares creating Amazon items as drafts in a TikTok shop (a main item includes its variations). |
| `ueberblick_ansehen` | View overview | Read | Key figures, platforms, open tasks, shipping methods, stock warnings, top products and latest orders as on the start page. |
| `verbindung_ansehen` | View connection | Read | Which company and user you are connected to, your rights per area (with reason if off), all tools and where the user changes rights and settings (links). |
| `verbindung_pruefen` | Check Odoo connection | Read | Checks whether Odoo can be reached: company, version and whether the read permissions are enough for setup. |
| `versand_pruefen` | Check shipping | Read | Own shipping and dropshipping per country and weight step: what the customer pays for shipping, what parcel and Amazon commission cost, what is left. |
| `versand_vorbereiten` | Change shipping rates (preview) | Read | Prepares a change to shipping rates (page Shipping & stock, only for calculation): own price of a rate or a new rate. |
| `versandvorlagen_ansehen` | View Amazon shipping templates | Read | All Amazon shipping templates per country (name and ID from Amazon), how many self-shipped offers use them and the cost per order entered by the seller in euros or local currency; optionally only one land. |
| `zuordnung_ansehen` | View mapping | Read | SKUs of Amazon and Etsy with mapped product, quantity and suggestions; open ones only by default. |
| `zuordnung_vorbereiten` | Map products (preview) | Read | Prepares which SKU belongs to which product and how many units per pack (page Products › Mapping, in Teleint only). |

79 tools.
