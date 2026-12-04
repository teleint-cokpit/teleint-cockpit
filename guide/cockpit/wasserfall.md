[Guide](../README.md) › [Cockpit](README.md) › Der Wasserfall: vom Brutto zum echten Netto-Profit

# Der Wasserfall: vom Brutto zum echten Netto-Profit

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/cockpit/wasserfall-dunkel.png"><img src="../bilder/cockpit/wasserfall.png" alt="Verlauf und „Ausgaben- & Profit-Wasserfall“ im Cockpit (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Verlauf und „Ausgaben- & Profit-Wasserfall“ im Cockpit (erfundene Daten einer Beispielfirma)*

Bruttoumsatz ist nicht das, was du behältst. Der **Ausgaben- & Profit-Wasserfall** im Cockpit zieht Schritt für Schritt alles ab und endet beim „Echten Netto-Profit“.

## Die Zeilen im Wasserfall

Von oben nach unten:

1. Brutto-Umsatz
2. minus Umsatzsteuer
3. Wareneinsatz
4. Marktplatz-Gebühren
5. Versand, FBA, Paketdienst
6. Rücksendungen
7. Werbekosten (Ads)
8. Amazon-Abo
9. Lagergebühren (FBA)
10. Amazon-Lagerkorrekturen
11. unvollständige Bestellungen

Das Ergebnis ist der **Echte Netto-Profit**. Neben dem Betrag steht die Marge in Prozent.

### Was jede Zeile bedeutet

- **Brutto-Umsatz (100 %):** Alles, was deine Kunden bezahlt haben. Das ist die Basis für alle Prozentwerte.
- **Umsatzsteuer:** Der Steueranteil. Er gehört dir nicht und wird abgezogen.
- **Wareneinsatz:** Rechnung, Anlieferung und Sonstiges. Den Einkaufspreis holt teleint aus Odoo oder aus deinen eigenen Angaben.
- **Marktplatz-Gebühren:** Provisionen und andere Gebühren der Plattform.
- **Versand, FBA & Paketdienst:** Kosten für den Versand. Paketpreise trägst du selbst unter „Versand & Lager“ ein. Aus der Amazon-Abrechnung kommt FBA.
- **Rücksendungen:** Erstattungen an Kunden und Ware, die nach der Rücksendung weg ist. Ist die Ware wieder verkaufbar, kostet sie nichts.
- **Werbekosten, Amazon-Abo und Lagergebühren:** Diese Zeilen kommen aus den Amazon-Abrechnungen. Amazon bucht sie meist einmal im Monat. Deshalb schwanken sie von Monat zu Monat.
- **Amazon-Lagerkorrekturen:** Rückforderungen oder Erstattungen von Amazon für das Lager.
- **Unvollständige Bestellungen:** Bestellungen, bei denen noch etwas fehlt. Sie stehen nicht im Profit. Die Zeile nennt dir ihre Anzahl.

### Ein Beispiel

Das Beispiel ist erfunden. Eine Beispielfirma hat in einem Monat 1.200 € Brutto-Umsatz. Davon gehen 200 € Umsatzsteuer ab, 380 € Wareneinsatz, 170 € Marktplatz-Gebühren, 90 € Versand und 30 € Rücksendungen. Es bleiben 330 € Echter Netto-Profit. Das sind 27,5 % vom Brutto-Umsatz.
 Werbung, Abo und Lagergebühren zeigt teleint nur, wenn du oben **Alle Länder** gewählt hast. Über die Auswahl **Land** kannst du auch ein einzelnes Land ansehen.

## Details je Zeile

Neben jeder Zeile steht **Details ›**. Das öffnet eine Liste mit Nr., Datum, Plattform, Betrag und der Spalte „Was fehlt“. Über der Liste steht, wie viele Einträge ohne Wert sind. Bei Umsatz-Zeilen steht, wie viele Bestellungen mit welchem Umsatz nicht im Profit sind. Zu jedem Eintrag gibt es einen Link, der das Problem löst, zum Beispiel:

- **Zuordnung ›** für Artikel ohne Zuordnung
- **EK eintragen ›** für fehlende Einkaufspreise
- **Versand & Lager ›** für fehlende Paketpreise
- **Bestellung ›** für die Bestellung selbst

Die Spalte „Was fehlt“ nennt dir den Grund. Das sind zum Beispiel diese Texte:

- „Artikel nicht zugeordnet“
- „EK fehlt“
- „Paketpreis fehlt“
- „Umsatzsteuer fehlt“
- „Wartet auf Amazon-Abrechnung (Gebühren)“
- „Erstattung noch nicht verrechnet“
- „Lager- und Dropship-Ware gemischt: Versandkosten nicht festgelegt“

Bei den Abrechnungszeilen wie Werbung gibt es kein Land. Wählst du ein einzelnes Land, bittet dich teleint, **Alle Länder** zu wählen.

## Ergebnis je Artikel

Weiter unten findest du „Ergebnis je Artikel“. Für jeden Artikel und jede Plattform oder jedes Land stehen die Kosten einzeln da: Stück, Erlös netto, Provision, FBA-Versand, Lager, Sonstige Gebühren, Rücksendungen, Ware (EK), Anlieferung, Sonstige Kosten, Ergebnis, je Stück und Marge. Ein „–“ heißt, dass hier noch etwas fehlt.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/cockpit/ergebnis-je-artikel-dunkel.png"><img src="../bilder/cockpit/ergebnis-je-artikel.png" alt="Ergebnis je Artikel, aufgeklappt: ein Artikel je Marktplatz und Land, zum Beispiel Amazon IT, TikTok DE, Etsy AT (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Ergebnis je Artikel, aufgeklappt: ein Artikel je Marktplatz und Land, zum Beispiel Amazon IT, TikTok DE, Etsy AT (erfundene Daten einer Beispielfirma)*

Ein Klick auf den Artikel klappt die Marktplätze und Länder auf. Ein Klick auf eine Zeile zeigt jede einzelne Gebühr und die Bestellungen.

## Direkt dort eintragen

- **Anlieferung** je Stück
- **Sonstige Kosten** je Stück
- **Eigener Einkaufspreis** je Stück, wenn du keine Warenwirtschaft nutzt. Ist Odoo verbunden, geht Odoo vor.
- Schalter **Rücksendung wieder verkaufbar**, der gilt, wenn kein Amazon-Rücksendebericht da ist

Fehlt etwas, siehst du die Marker „EK fehlt“ oder „Paketpreis fehlt“. Die Ware rechnet teleint aus dem Lieferantenpreis in Odoo am Bestelltag, plus Stückliste. Gibt es den nicht, nimmt teleint die Stückliste, dann die Odoo-Kosten, dann deinen eigenen Einkaufspreis.

## Typische Fehler

- Der Profit ist unklar, weil EK fehlt. Trage den Einkaufspreis ein, entweder in Odoo oder bei „Ergebnis je Artikel“. Ist Odoo verbunden, geht Odoo vor.
- Eine Bestellung steht bei „Unvollständige Bestellungen“. Öffne **Details ›** und folge dem Link in der Zeile.
- Ein Artikel hat kein Ergebnis. Er ist noch nicht zugeordnet. Das erledigst du unter [Zuordnung](../artikel/zuordnung.md).
- Der Paketpreis fehlt. Trage ihn unter [Versand und Lager](../versand/versand-und-lager.md) ein.

## Häufige Fragen

**Warum ändert sich das Ergebnis, wenn ich einen Einkaufspreis eintrage?**
Der Wasserfall rechnet live. Du siehst den neuen Stand sofort. Unten auf der Seite steht „Live kalkuliert“.

**Woher kommt der Einkaufspreis?**
Zuerst der Lieferantenpreis in Odoo am Bestelltag, plus Stückliste bei Lohnfertigung. Gibt es den nicht, nimmt teleint die Stückliste, dann die Odoo-Kosten, dann deinen eigenen Einkaufspreis. Unter dem Wert steht, woher er kommt, zum Beispiel „laut Lieferantenpreis in Odoo“ oder „selbst eingetragen“.

**Was passiert bei Rücksendungen ohne Amazon-Bericht?**
Dann rechnet teleint die Rücksendung als vernichtet. Das Cockpit nennt dir die Anzahl. Ist die Ware bei einem Artikel wieder verkaufbar, setze dort den Schalter **Rücksendung wieder verkaufbar**.

**Warum sind Werbung und Lagergebühren nur bei „Alle Länder“ da?**
Sie stehen in den Amazon-Abrechnungen ohne Land.

## So hilft dir die KI

Frag sie: „Welche Artikel haben auffällig hohe Gebühren?“ oder „Zeig mir Bestellung 302-… mit allen Kosten und der Marge.“ Die KI rechnet die Bestellung nach und nennt Erlös, Gebühren, Einkauf, Versand und Ergebnis.

## Weiterlesen

- [Kennzahlen im Cockpit](../cockpit/kennzahlen.md)
- [Plattformen und Auszahlungen](../cockpit/plattformen-und-auszahlungen.md)
- [Versand und Lager](../versand/versand-und-lager.md)

---

‹ [Kennzahlen im Cockpit](kennzahlen.md) · [Plattformen und Auszahlungen im Cockpit](plattformen-und-auszahlungen.md) ›
