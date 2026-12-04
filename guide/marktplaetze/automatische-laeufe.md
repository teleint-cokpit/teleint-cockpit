[Guide](../README.md) › [Marktplätze](README.md) › Automatische Läufe

# Automatische Läufe

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/marktplaetze/automatische-laeufe-dunkel.png"><img src="../bilder/marktplaetze/automatische-laeufe.png" alt="Kanal-Einstellungen mit dem Abschnitt „Shop & Synchronisation“ und dem Feld „Nächster Abruf“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Kanal-Einstellungen mit dem Abschnitt „Shop & Synchronisation“ und dem Feld „Nächster Abruf“ (erfundene Daten einer Beispielfirma)*

teleint holt vieles von selbst. Die Läufe überlappen sich nicht. Wenn nichts anderes dabeisteht, lesen sie nur.

## Abruf einstellen

In den Kanal-Einstellungen gibt es im Abschnitt „Shop & Synchronisation“ die Wahl „Lauf: Wann soll Teleint Bestellungen abrufen?“:

- **Manuell:** nur auf Klick, gut zum Testen.
- **Automatisch im Hintergrund:** empfohlen. Der Abruf läuft alle 30 Minuten. Darunter steht „Nächster Abruf:“.

Mit **Jetzt einmal abrufen** holst du die Bestellungen sofort. Es ist derselbe Abruf wie im 30-Minuten-Takt. In der Bestellliste siehst du unten „Zuletzt geholt: …“ oder „Automatik ist aus“.

## Marktplätze

| Lauf | Wann | Was |
|---|---|---|
| Bestellungen | alle 30 Min. | Bestellungen und Erstattungen aller automatischen Kanäle |
| Amazon-Bestellungen | :03 und :33 | Amazon-Bestellungen |
| Rückwirkend | :12 und :42 | ältere Bestellungen neuer Kanäle, nur für Auswertungen |
| Bestände | :01 und :31 | FBA-Bestand der Amazon-Kanäle |
| Amazon-Versandvorlagen | täglich | Versandvorlagen je Land |
| Amazon-Lagergebühren | :12 und :42 | Lagergebühren- und Rücksendebericht, einmal täglich |
| Amazon-Abrechnungen | :36 | neue Abrechnungen, bucht nichts |
| Amazon-Gebühren | täglich | Gebühren neuer oder geänderter Preise |
| Auszahlungen | täglich | Statements, Transaktionen, Zahlungen |
| Amazon-Nummer prüfen | :10 und :40 | Sendungsnummern bei Amazon angekommen? |
| Amazon-Bewertungen | täglich | Bewertungen anfordern, nur mit Automatik |
| Versand-Status | :22 und :52 | Status der Versandaufträge im Amazon-Lager |
| Tracking melden | :15 und :45 | Sendungsnummern an TikTok und Etsy, mit Schalter |
| Bestand melden | :05 und :35 | Amazon-Bestand an TikTok und Etsy, mit Schalter |
| Etsy-Token | täglich | erneuert den Etsy-Zugang |

Die beiden Läufe „Tracking melden“ und „Bestand melden“ schreiben, aber nur, wenn du den Schalter für den Kanal gesetzt hast.

## Odoo und Abgleich

| Lauf | Wann | Was |
|---|---|---|
| Odoo-Bestand | :02 und :32 | Bestand und Paketdienste aus Odoo |
| Odoo-Stammdaten | täglich | Artikel, Konten, Steuern, Journale, Partner, Lieferantenpreise |
| Odoo-Aufträge | :28 | Odoo-Aufträge der letzten 14 Tage zuordnen |
| Odoo-Bestellabgleich | :20 und :50 | Amazon-Bestellungen mit Aufträgen und Rechnungen in Odoo abgleichen |
| Einkauf bestätigen | :25 und :55 | Lieferantenbestellungen bestätigen, nur mit Schalter |
| Odoo gebucht | täglich | bisher gebuchte Konten für Vorschläge |
| Belege senden | alle 10 Min. | offene Vorgänge als Entwurf an das Ziel |
| EZB-Kurse | täglich | Wechselkurse |

## Aufräumen

Jede Nacht räumt teleint Rohdaten, alte Protokolle und Exportdateien nach Frist auf. Außerdem leert es Empfängeradressen nach der Frist, die du in der [Firma](../einstellungen/firma.md) festgelegt hast.

## So hilft dir die KI

Schreib in den Chat: „Gibt es Verbindungen mit Fehler?“ Die KI listet Verbindungen mit Fehler, Problem-Bestellungen und offene Aufgaben. Das Protokoll zeigt dir jeden Lauf mit Zeit, Stufe und Meldung.

## Weiterlesen

- [Marktplätze verbinden](../marktplaetze/verbinden.md)
- [Liste und Filter](../bestellungen/liste-und-filter.md)
- [Artikel laden](../warenwirtschaft/artikel-laden.md)

---

‹ [eBay](ebay.md)
