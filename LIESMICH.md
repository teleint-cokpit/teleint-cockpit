<p align="center"><a href="https://www.teleint.com"><img src="bilder/teleint-cockpit-de.png" alt="Teleint Cockpit – alle Kanäle, klare Margen, volle Steuerbarkeit"></a></p>

# Teleint Cockpit – Alle Kanäle. Klare Margen. Volle Steuerbarkeit.

*Mehr Zeit für Familie und Freunde.*

**Odoo-Amazon-Schnittstelle und MCP-Server in einem:** teleint verbindet Amazon Seller Central, TikTok Shop, Etsy und eBay (lesend) mit Odoo 19 und mit deiner KI. Aus der Amazon-Abrechnung macht teleint Buchungen für Odoo oder eine DATEV-Datei für deinen Steuerberater (Amazon-DATEV-Schnittstelle) und zeigt den echten Gewinn je Bestellung.

Verbinde Amazon, TikTok Shop und Etsy und lies deine eBay-Angebote. Teleint Cockpit bündelt Bestellungen, Lagerbestände, Abrechnungen und Finanzdaten, berechnet deinen tatsächlichen Profit und steuert deine Handelsabläufe, mit oder ohne ERP. Deine eigene KI (Claude, ChatGPT oder ein eigener Agent) verbindest du als Konnektor, und sie arbeitet im Rahmen der Rechte, die du ihr gibst.

- **Marktplätze zentral:** Amazon, TikTok Shop und Etsy an einem Ort, auch mehrere Shops je Marktplatz.
- **Abrechnungen:** Auszahlungen aller Marktplätze je Monat lesen und offene Punkte abhaken.
- **Echter Gewinn:** Gebühren, Versand, FBA und Einkauf je Bestellung, Artikel und Land.
- **KI mit Freigabe:** Claude, ChatGPT oder eigene Agenten lesen mit und ändern nur nach deinem „ja“.
- **Mit oder ohne ERP:** Odoo 19 im Entwurf-Modus oder DATEV-/CSV-Datei für den Steuerberater.
- **Mehrere Firmen:** Für Händler, Agenturen und Unternehmen mit mehreren Firmen und Shops.

Warum wir es gebaut haben: [Unsere Geschichte](https://www.teleint.com/ratgeber/start/odoo-richtig-starten) · Start: https://app.teleint.com/registrieren · [Oberfläche ansehen](https://www.teleint.com) · English: [README.md](README.md)

Dieses Repository enthält die Beschreibung der Anbindung. Den Server betreibt teleint, installieren musst du nichts. Der Quellcode ist privat.

**Der ganze Guide mit Bildern: [guide/README.md](guide/README.md)** – Bestellungen, Artikel, Marktplätze, Odoo, Versand, Buchhaltung und KI.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/start/teleint-in-5-minuten-dunkel.png"><img src="guide/bilder/start/teleint-in-5-minuten.png" alt="Das Menü von teleint neben dem Cockpit einer Beispielfirma (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

*Alle Bilder in diesem Repository zeigen teleint mit erfundenen Beispieldaten.*

## Umsatz ist sichtbar. Echter Gewinn braucht saubere Daten.

Teleint Cockpit macht aus den Daten deiner Marktplätze klare Entscheidungen: was jede Bestellung wirklich bringt, wo Gebühren zu hoch sind und was noch offen ist.

- Alle Marktplätze in einer Auswertung
- Den echten Gewinn sehen statt nur den Umsatz
- Amazon versendet deine FBA-Ware auch für Bestellungen aus anderen Kanälen (MCF)
- Bestand je Shop per Schalter, damit nichts doppelt verkauft wird
- Eine KI, die mitarbeitet, und zwar erst nach deinem „ja“

![Übersicht & Finanz-Cockpit mit Ausgaben- und Profit-Wasserfall (Demo-Daten von www.teleint.com)](bilder/cockpit-wasserfall-de.png)

## So funktioniert’s – In 3 Schritten live

Kein langwieriges Beratungsprojekt, keine doppelte Datenpflege. Du verbindest Odoo, definierst dein Sicherheitsnetz und behältst sofort jeden Euro im Blick.

### 1. Odoo & Marktplätze verbinden

Verknüpfe deine Odoo-Datenbank (Community oder Enterprise) sowie Amazon, TikTok Shop oder Etsy über die geführte Verbindung (OAuth / API). eBay wird zum Lesen angebunden. Odoo bleibt dein Stammdaten-Meister.

- Artikel, Varianten und Bestände kommen aus Odoo

### 2. Regeln & Entwurf-Modus wählen

Sicherheitsnetz: Entscheide pro Marktplatz, ob Bestellungen, Lieferantenaufträge und Monatsabrechnungen zunächst als ungebuchter Entwurf in Odoo angelegt werden sollen.

- Volle Kontrolle vor der Buchung

### 3. Abrechnungen prüfen & Gewinn sehen

Tracking-Nummern gehen an den Marktplatz zurück, sobald du das erlaubt hast, FBA- und Versandgebühren fließen in deinen Profit und am Monatsende wartet der fertige Stapel an Entwürfen.

- Echter Nettoprofit je Artikel und Kanal

## Jede Bestellung in einer Zeile – ein Klick zeigt alles

Marktplatz, Kunde, Artikel, Versandweg, Stand und Ergebnis stehen nebeneinander. Unter „Details“ siehst du Kosten, Auftrag in Odoo, Lieferant, Sendungsnummer, Rechnung und den Verlauf. Die fünf Schritte einer Bestellung: 1 Vom Marktplatz geholt · 2 Auftrag in Odoo · 3 Einkauf oder Lager · 4 Sendungsnummer · 5 An den Marktplatz gemeldet.

## Vier Module, die deinen Alltag spürbar entlasten

### 01 · Bestellungen & Dropshipping

**Aufträge in Odoo, inklusive Dropshipping-Bestellvorschlag.** Bestellungen von TikTok Shop und Etsy landen sauber zugeordnet als Odoo-Verkaufsauftrag (`sale.order`), angelegt als Entwurf. Amazon-Bestellungen holt Odoo selbst, teleint gleicht sie ab. Wird ein Artikel direkt vom Lieferanten verschickt, bereitet teleint den passenden Einkaufsentwurf vor.

- Kundenauftrag und Lieferantenbestellung in 1 Schritt verknüpft
- Sendungsnummern gehen an den Marktplatz zurück, sobald du das erlaubt hast

### 02 · Multi-Channel Artikel & KI-Studio

**Deine Amazon-Angebote, auch auf TikTok Shop und Etsy.** Übertrage vorhandene Amazon-Angebote mit Bildern, Texten und Varianten als Entwurf auf andere Kanäle. Du prüfst die Angaben und gibst sie frei, die Artikel bleiben mit Odoo verknüpft. Deine KI erstellt verkaufsstarke Titel, Bulletpoints und Übersetzungen für die Zielländer, zum Beispiel Deutschland, Frankreich, Italien und Spanien.

- Die Zeichenlimits von Amazon, TikTok und Etsy werden berücksichtigt
- Individuelle Verkaufspreise je Marktplatz und Zielland

### 03 · Lager, FBA & echte Versandkosten

**Eigenlager, Amazon FBA und Dropshipping sauber getrennt, inklusive echtem Profit.** Teleint kombiniert deine Odoo-Einkaufspreise mit den exakten FBA-Gebühren, Paketdienst-Tarifen und Marktplatz-Provisionen. So siehst du bei jeder einzelnen Bestellung deinen echten Nettogewinn.

- Lager-Ansicht mit Odoo-Bestand und Amazon-FBA-Bestand nebeneinander, mit Hinweisen wie „EK fehlt“ oder „Nachbestellen“

### 04 · Abrechnungen & Buchhaltung

**Auszahlungsberichte in 3 Schritten abhaken, verständlich auch ohne Buchhaltungs-Studium.** Teleint holt die Auszahlungsberichte von Amazon und den anderen Marktplätzen, übersetzt Gebührencodes in klares Deutsch und ordnet sie den passenden Konten zu (zum Beispiel 4000, 7431, 2790). Mit 1 Klick entsteht der Sammelentwurf in Odoo, oder du exportierst die Daten für DATEV.

- Klartext-Geldfluss: Kundenumsatz − Gebühren = Bankeingang
- Exportformate: DATEV, CSV und Excel

## Native Integration für Odoo 19

Das leichtgewichtige Begleitmodul `teleint_connector` dockt direkt an die Standard-Objekte von Odoo Community und Enterprise an, ohne deinen Odoo-Kern zu verbiegen. Modul anfordern: support@teleint.com

- **`sale.order` & `purchase.order`, Verkaufs- und Einkaufsaufträge:** saubere Anlage inklusive Steuerposition (EU-OSS / Inland), Lieferadresse und optionalem Entwurfsstatus.
- **`stock.picking` & `product.product`, Bestände und Sendungsnummern:** freie Mengen aus Odoo und Rückmeldung von Paket-Trackingcodes.
- **`account.move` (Draft-Safe), Buchungsentwürfe und Auszahlungen:** Sammelbuchungen je Auszahlungszeitraum mit exakter Aufteilung auf Erlös-, Gebühren- und Verrechnungskonten.

## Chatte mit deinen Shop-Daten

Chatte mit deinen Shop-Daten über kompatible KI-Assistenten wie Claude, ChatGPT, Gemini oder private Agenten wie Hermes & OpenClaw. Teleint verbindet deine Unternehmenssysteme über MCP (Model Context Protocol) mit kompatiblen KI-Assistenten. Die Verfügbarkeit hängt vom jeweiligen KI-Anbieter und dessen Abonnement ab. Teleint erledigt die komplette Datenaufbereitung, Kalkulation und Kanal-Logik im Hintergrund, deine KI fragt ab und handelt exakt nach deinen freigegebenen Rechten.

- **Anthropic Claude:** Verbindung über MCP
- **OpenAI ChatGPT:** Business, Enterprise, Edu
- **Google Gemini:** App oder Enterprise
- **Private Agenten:** Hermes & OpenClaw, über MCP

## Funktionen nach Bereich

Der Guide hinter den Links ist auf Deutsch.

### Cockpit

- Kennzahlen über alle Marktplätze: Brutto-Umsatz, Ausgaben und Gebühren, Netto-Profit, Bestellungen und Ø Warenkorb, filterbar nach Plattform und Zeitraum.
- Ein Wasserfall vom Brutto-Umsatz bis zum echten Netto-Profit: Umsatzsteuer, Wareneinsatz, Marktplatz-Gebühren, Versand, Rücksendungen, Werbung, Amazon-Abo und Lagergebühren.
- Ergebnis je Artikel, Plattform und Land, jede Gebühr in einer eigenen Zeile.
- Karten mit offenen Punkten, damit du siehst, was heute zu tun ist.
- Vergleich deiner Plattformen mit ihren Auszahlungen.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/cockpit/kennzahlen-dunkel.png"><img src="guide/bilder/cockpit/kennzahlen.png" alt="Cockpit mit den vier Kennzahlen und dem Verlauf (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/cockpit/wasserfall-dunkel.png"><img src="guide/bilder/cockpit/wasserfall.png" alt="Ausgaben- und Profit-Wasserfall bis zum echten Netto-Profit (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/cockpit/ergebnis-je-artikel-dunkel.png"><img src="guide/bilder/cockpit/ergebnis-je-artikel.png" alt="Ergebnis je Artikel, aufgeklappt: ein Artikel je Marktplatz und Land, zum Beispiel Amazon IT, TikTok DE, Etsy AT (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

*Ergebnis je Artikel, aufgeklappt: ein Artikel je Marktplatz und Land, zum Beispiel Amazon IT, TikTok DE, Etsy AT (erfundene Daten)*

Mehr: [Guide Cockpit](guide/cockpit/README.md)

### Bestellungen

- Alle Marktplätze und deine Odoo-Aufträge in einer Liste, mit Suche nach Name, Bestellnummer, SKU oder Sendungsnummer.
- Filter nach Stand, zum Beispiel Auftrag fehlt in Odoo, Sendungsnummer fehlt oder Versand fehlgeschlagen.
- Bei TikTok Shop und Etsy legt teleint den Auftrag in Odoo als Entwurf an. Amazon-Bestellungen holt Odoo selbst, teleint gleicht sie nur ab.
- Sendung bestätigen, Sendungsnummer eintragen und an den Marktplatz melden, sobald du das erlaubt hast.
- Rechnungsentwürfe je Bestellung oder als Monatsstapel.
- Erstattungen und Retouren in einer Ansicht, mit Gutschrift in Odoo, soweit du das erlaubst.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/bestellungen/bestellung-aufgeklappt-dunkel.png"><img src="guide/bilder/bestellungen/bestellung-aufgeklappt.png" alt="Eine Bestellung aufgeklappt: Bestellung, Auftrag & Lieferant, Versand & Rechnung, Buchhaltung (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

Mehr: [Guide Bestellungen](guide/bestellungen/README.md)

### Artikel und Angebote

- Odoo ist dein Artikel-Stamm mit allen Varianten. Je Artikel siehst du, wo er auf Amazon, TikTok Shop und Etsy angeboten wird, Land für Land.
- Marktplatz-Angebote werden Odoo-Artikeln nach SKU und dann nach EAN zugeordnet. Vorschläge warten auf deine Freigabe.
- Amazon-Angebote ändern (Titel, Beschreibung, Stichpunkte, Preis, Menge). Bevor etwas rausgeht, siehst du „Das ändert sich bei Amazon“.
- Angebote in ein anderes Amazon-Land kopieren, mit übersetzten Entwürfen, Probelauf bei Amazon und einem Aufschlag je Zielland.
- Amazon-Angebote als Entwurf für TikTok Shop und Etsy vorbereiten.
- Bewertungen bei Amazon für versendete Bestellungen anfordern.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/artikel/uebersicht-dunkel.png"><img src="guide/bilder/artikel/uebersicht.png" alt="Artikel-Übersicht mit Artikelkarten und Marktplatz-Reitern (erfundene Daten)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/amazon-artikel-kopieren-ki-dunkel.png"><img src="guide/bilder/ki/amazon-artikel-kopieren-ki.png" alt="Amazon-Artikel mit der KI in ein anderes Land kopieren (erfundene Daten)" width="100%"></picture>

Mehr: [Guide Artikel](guide/artikel/README.md) · [Amazon-Artikel mit der KI kopieren](guide/ki/amazon-artikel-kopieren-ki.md)

### Marktplätze

- Amazon (eine Verbindung für ganz Europa), TikTok Shop und Etsy: Bestellungen, bei TikTok Shop und Etsy gehen die Sendungsnummern zurück.
- eBay: teleint liest Angebote. Bei eBay wird nichts geschrieben.
- Du meldest dich einmal beim Marktplatz an und erlaubst den Zugriff. Schlüssel speichert teleint selbst, du tippst nichts ab.
- Schalter je Marktplatz bestimmen, was teleint senden darf. Jeder Schalter gilt sofort und steht im Protokoll.
- Bestellungen werden automatisch im Hintergrund geholt oder von Hand per Klick.
- Trennen löscht nur die Zugangsdaten. Ein gelöschter Marktplatz kommt ins Archiv, seine Belege bleiben dort 7 Jahre lesbar.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/marktplaetze/verbinden-dunkel.png"><img src="guide/bilder/marktplaetze/verbinden.png" alt="Marktplätze verbinden (erfundene Daten)" width="100%"></picture>

Mehr: [Guide Marktplätze](guide/marktplaetze/README.md)

### Warenwirtschaft und Odoo

- Odoo verbindest du mit Adresse, Datenbank und API-Schlüssel und prüfst die Verbindung.
- Der Zugriff ist „Nur lesen“, bis du Schreiben einschaltest. Jeder Schreibschritt hat einen eigenen Haken, am Anfang sind alle aus.
- teleint liest Artikel, Preise, Bestand, Konten, Steuern, Journale, Partner und Lieferantenpreise aus Odoo.
- Es liest, in welchem Land jedes Lager liegt und welche Steuerposition dort gilt, und ändert das nicht.
- Neue Artikel lassen sich in Odoo anlegen, wenn du das erlaubst. Beim Anlegen eines Artikels wird nichts gebucht.
- Ohne Odoo: Artikelliste als Excel oder CSV hochladen oder die Artikel aus deinen Marktplätzen übernehmen.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/warenwirtschaft/odoo-verbinden-dunkel.png"><img src="guide/bilder/warenwirtschaft/odoo-verbinden.png" alt="Odoo verbinden mit Zugang, Rechten und Lager & Steuer (erfundene Daten)" width="100%"></picture>

Mehr: [Guide Warenwirtschaft](guide/warenwirtschaft/README.md)

### Versand und Lager

- Trag ein, was ein Paket wirklich kostet: FBA-Gebühren aus dem neuesten Amazon-Bericht, deine eigenen Versandpreise nach Paketdienst, Land und Gewicht und die Preise je Dropship-Lieferant.
- Diese Preise rechnen Versandkosten, Profit und Marge im Cockpit und auf jeder Bestellkarte.
- Eine Lager-Ansicht mit Odoo-Bestand, Amazon-FBA-Bestand, Reichweite und Lagerwert zum Einkaufspreis, mit Hinweisen wie „EK fehlt“ oder „Nachbestellen“.
- Amazon-Versandvorlagen und Etsy-Versandprofile an einem Ort.
- Von dieser Seite geht nichts an Amazon, Odoo oder den Lieferanten.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/versand/versand-und-lager-dunkel.png"><img src="guide/bilder/versand/versand-und-lager.png" alt="Versand und Lager mit Paketpreisen und Lager-Reitern (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

Mehr: [Guide Versand und Lager](guide/versand/README.md)

### Buchhaltung

- Amazon-Abrechnungen werden geholt, gegen die Auszahlung geprüft und mit dem aufgelistet, was je Bestellung fehlt.
- Abrechnungen, Rechnungen und Gutschriften gehen als ungebuchter Entwurf nach Odoo. Direkt gebucht wird nur, wenn der Inhaber „Direkt buchen“ freischaltet.
- Eingangsrechnungen: PDF, Foto oder E-Rechnung hochladen, von deiner KI lesen und Konten vorschlagen lassen, am Ende steht ein Entwurf in Odoo.
- Steuerdatei, Gebührenbuchung, Kontenregeln je Land und eine Monatsprüfung mit Ampel, bevor du den Monat sperrst.
- Gesperrte Monate bleiben gesperrt. Ein Übergabeprotokoll gibt es als PDF und CSV.
- Exporte als DATEV, CSV oder Excel für deinen Steuerberater oder wenn du kein Odoo hast.
- teleint macht nie Zahlungen, nie Bankabgleich, nie Mails aus Odoo und löscht nie etwas Gebuchtes.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/buchhaltung/abrechnungen-dunkel.png"><img src="guide/bilder/buchhaltung/abrechnungen.png" alt="Amazon-Abrechnungen mit Auszahlungsprüfung und offenen Punkten (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/buchhaltung/eingang-dunkel.png"><img src="guide/bilder/buchhaltung/eingang.png" alt="Eingangsrechnungen mit Vorschlag der KI und Buchungsvorschau (Test-Firma, Kundendaten ausgegraut)" width="100%"></picture>

Mehr: [Guide Buchhaltung](guide/buchhaltung/README.md)

### KI

- Du verbindest die KI, die du schon nutzt. teleint hat keine eigene KI eingebaut und ruft keine auf.
- Rechte je Bereich in vier Stufen, vom Inhaber festgelegt.
- Jede Änderung läuft über eine Vorschau mit Nummer.
- Der Knopf „✦ KI fragen“ steht auf fast jeder Seite und gibt deiner KI die Seite, die du gerade siehst, als Aufgabe mit.
- Eigene Anweisungen für wiederkehrende Aufträge, etwa die Abrechnungen eines Monats.
- Ein Protokoll über jeden Aufruf, auch über reines Lesen.

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/rechte-dunkel.png"><img src="guide/bilder/ki/rechte.png" alt="Rechte je Bereich im Menü KI (erfundene Daten)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/aenderungen-dunkel.png"><img src="guide/bilder/ki/aenderungen.png" alt="Reiter Änderungen mit offenen Vorschauen und alten und neuen Werten (erfundene Daten)" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="guide/bilder/ki/ki-fragen-dunkel.png"><img src="guide/bilder/ki/ki-fragen.png" alt="Der Knopf „KI fragen“ auf einer Seite (erfundene Daten)" width="100%"></picture>

Mehr: [Guide KI](guide/ki/README.md) · [Werkzeuge](WERKZEUGE.md)

## So arbeitet die KI sicher

![So arbeitet deine KI mit teleint: Rechte je Bereich, getestete Werkzeuge, Vorschau, Protokoll](bilder/so-arbeitet-die-ki.png)

Was die KI darf, entscheidet der Inhaber der Firma, je Bereich, in teleint unter *KI › Einstellungen und Rechte*. Vier Stufen:
**Aus · Lesen · Entwurf · Ändern** (bei Belegen, Aufträgen und Abrechnungen heißt die oberste Stufe *Buchen/Bestätigen*).

- **Aus:** Die KI sieht in diesem Bereich nichts.
- **Lesen:** Sie sieht und rechnet. Änderungen kann sie nur vorschlagen.
- **Entwurf:** Nach deinem „ja“ legt sie Entwürfe an, etwa Belege, Aufträge oder Artikel. Buchen, Bestätigen und Senden macht sie dabei nie.
- **Ändern:** Nach deinem „ja“ führt sie die Änderung selbst aus.

![Rechte je Bereich in teleint (Beispieldaten)](bilder/rechte.png)

![Eine Vorschau: alt → neu, ausgeführt erst nach „ja“ (Beispieldaten)](bilder/vorschau.png)

- Jede Änderung beginnt als Vorschau mit Nummer und zeigt je Zeile den alten und den neuen Wert. In Odoo oder beim Marktplatz ist zu diesem Zeitpunkt noch nichts passiert.
- Die KI führt sie mit `aenderung_ausfuehren` erst nach deinem ausdrücklichen „ja“ aus und nur, wenn die Stufe reicht. Eine Zeile wird nur geschrieben, wenn dort noch der alte Wert steht. Hat inzwischen jemand anderes etwas geändert, bleibt die Zeile unberührt.
- Heikle Schritte (Auftrag nach Odoo, Listenpreise, rückwirkender Einkaufspreis, neue Artikel, Archivieren) brauchen auch auf der obersten Stufe immer einen Klick in teleint. Senden an Amazon ist auch ein Klick, außer die Zeile Amazon steht auf „Ändern“. Dann reicht dein „ja“.
- Vieles lässt sich mit einem Klick zurücknehmen. Was schon an Amazon gesendet wurde, Aufträge in Odoo, Buchungen und Sendungsnummern lassen sich nicht zurücknehmen. Das steht in der Vorschau.
- Odoo: Entwürfe entstehen ungebucht. Gebucht wird nur, wenn der Inhaber *Direkt buchen* eingeschaltet hat und du „buchen“ sagst. teleint bucht nie in einen gesperrten Zeitraum, löscht nie Gebuchtes, macht nie Zahlungen, Bankabgleich oder Mails aus Odoo.
- Jeder Aufruf steht im Protokoll (*KI › Protokoll*); es gibt eine Grenze je Minute und je Tag.
- *Trennen* sperrt sofort alle Werkzeuge.
- Die KI bekommt nie mehr Rechte als der Benutzer, mit dem sie angemeldet ist. Was sie darf, ist das Kleinste aus Stufe der Verbindung, Obergrenze deines Abos und Rolle des Benutzers.
- Kontaktdaten von Kunden sind zu Beginn aus.
- Jedes Werkzeug ist als `readOnlyHint` (liest) oder `destructiveHint` (ändert Daten) gekennzeichnet, siehe [WERKZEUGE.md](WERKZEUGE.md).

## Beispiel-Sätze

- „Was ist heute zu tun?“
- „Welche Bestellungen von gestern sind noch nicht versendet?“
- „Welche Bestellungen haben noch keinen Auftrag in Odoo?“
- „Zeig mir Bestellung 302-… mit allen Kosten und der Marge.“
- „Was habe ich im Oktober je Land nach Gebühren und Einkauf verdient?“
- „Welche Artikel haben auffällig hohe Gebühren?“
- „Prüf die Amazon-Gebühren vom letzten Monat gegen die Abrechnung – was stimmt nicht?“
- „Was fehlt in den Amazon-Abrechnungen für Oktober?“
- „Kopiere meine Amazon-Artikel von Deutschland nach Italien.“
- „Übersetze die Verkaufsbeschreibung meiner Artikel ins Italienische.“
- „Bereite die Versandbestätigung für Bestellung 302-… vor, zeig mir die Vorschau.“
- „Wo verliere ich beim Versand Geld?“
- „Lies den neuen Beleg und schlag Konten vor.“
- „Welche Artikel haben keine EAN?“

## Server und Anmeldung

- Server: `https://app.teleint.com/mcp` (Remote-MCP, Streamable HTTP)
- Anmeldung: OAuth 2.1 mit PKCE (S256) und dynamischer Client-Registrierung
- Daten: nur die Firma, für die du dich anmeldest, nur die Bereiche, die du einschaltest
- Sprache: Deutsch und Englisch
- Anleitung: https://www.teleint.com/ratgeber/ki/verbinden · KI-Buch: https://www.teleint.com/ki-buch

## Voraussetzungen

- Ein teleint-Konto (https://app.teleint.com/registrieren)
- Ein KI-Abo, das Remote-MCP-Konnektoren kann (bei Claude: ein bezahltes Abo)

## Einrichten in Claude

1. Claude › Einstellungen › Konnektoren › **Benutzerdefinierten Konnektor hinzufügen**
2. Name `teleint`, Adresse `https://app.teleint.com/mcp`
3. **Verbinden** – bei teleint anmelden, Firma wählen, Rechte bestätigen
4. In einem neuen Chat fragen: „Was kann teleint für mich tun?“

![Verbinden unter teleint › KI › Einstellungen und Rechte (Beispieldaten)](bilder/verbinden.png)

Claude Code:

```
claude mcp add --transport http teleint https://app.teleint.com/mcp
```

Andere MCP-Programme: siehe [example-config.json](example-config.json).

## Häufige Fragen

**Bucht teleint direkt in meiner Odoo-Buchhaltung?**
Nein. Teleint legt Verkaufsaufträge, Lieferantenbestellungen und Monatsabrechnungen zunächst ausschließlich als ungebuchten Entwurf in Odoo an. Gebucht wird nur, wenn der Inhaber „Direkt buchen“ freigeschaltet hat und du „buchen“ sagst. Gebuchtes löscht teleint nie, und in einen gesperrten Zeitraum bucht es nie.

**Wie geht teleint mit österreichischer USt, deutscher MwSt und EU-OSS um?**
Teleint erkennt bei jeder Marktplatz-Bestellung automatisch das Versand- und Zielland und wendet die hinterlegte Odoo-Steuerposition (Inland AT, EU-OSS oder Ausfuhrlieferung) an. Auch Auszahlungen in Fremdwährungen wie SEK oder PLN werden sauber abgebildet.

**Unterstützt teleint sowohl Amazon FBA als auch Eigenlager und Dropshipping?**
Ja. Du kannst für jeden Artikel festlegen, ob er aus deinem eigenen Odoo-Lager, über Amazon FBA oder direkt über einen Lieferanten (Dropshipping) ausgeliefert wird. Bei Dropshipping erzeugt teleint automatisch den passenden Einkaufsentwurf in Odoo.

**Kann ich meine bestehenden Odoo-Artikel und Varianten weiterverwenden?**
Ja. Odoo bleibt dein alleiniges Stammdaten-System. Teleint liest deine bestehenden Artikel, Varianten (zum Beispiel verschiedene Packungsgrößen), EAN-Codes und Einkaufspreise aus Odoo und verbindet sie mit Amazon, TikTok Shop und Etsy. Bei eBay werden Angebote gelesen.

**Welche Odoo-Versionen werden unterstützt?**
Odoo 19. Nutzt du eine andere Version, melde dich bei uns: support@teleint.com.

**Ist der Code privat?**
Ja. Dieses Repository enthält die Beschreibung der Anbindung. Den Server betreibt teleint, bei dir ist nichts zu installieren.

**Was kann die KI ändern?**
Nur das, was der Inhaber erlaubt, Bereich für Bereich, und nur über eine Vorschau mit Nummer, die du mit „ja“ bestätigst. Heikle Schritte brauchen einen Klick einer Person. Bei eBay ändert sie nichts, weil teleint dort nur liest.

**Welche KI geht?**
Claude, ChatGPT und ein eigener Agent, solange das KI-Abo Remote-MCP-Konnektoren unterstützt. Heute läuft Claude am besten. teleint selbst ruft keine KI auf.

**Wer sieht meine Daten?**
Hinter teleint steht die Hasanbaba KG in Österreich. Wie Daten verarbeitet werden, steht in der [Datenschutzerklärung](https://app.teleint.com/datenschutz). Jeder Aufruf sieht nur die Daten der einen Firma, für die du dich angemeldet hast.

**Geht teleint ohne Odoo?**
Ja. Lade deine Artikelliste als Excel oder CSV hoch oder übernimm die Artikel aus deinen Marktplätzen. Für die Buchhaltung erzeugt teleint DATEV-, CSV- und Excel-Dateien.

**Was kostet die KI?**
teleint hat keine KI eingebaut. Du nutzt das KI-Abo, das du schon hast. In deinem teleint-Paket werden die KI-Anfragen im Monat gezählt, und die KI ist für normale Arbeit gedacht, nicht für Dauerabfragen durch Programme oder Massenabzug.

## Start

Start: https://app.teleint.com/registrieren

## Datenschutz und Hilfe

- Datenschutz: https://app.teleint.com/datenschutz
- AGB: https://app.teleint.com/agb · Impressum: https://app.teleint.com/impressum
- Hilfe: support@teleint.com (Hasanbaba KG, Hittisau, Österreich). Made in Austria, aus unserer eigenen Händler-Praxis gebaut.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
