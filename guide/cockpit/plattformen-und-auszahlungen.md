[Guide](../README.md) › [Cockpit](README.md) › Plattformen und Auszahlungen im Cockpit

# Plattformen und Auszahlungen im Cockpit

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/cockpit/plattformen-und-auszahlungen-dunkel.png"><img src="../bilder/cockpit/plattformen-und-auszahlungen.png" alt="„Plattform-Performance & Auszahlungen“ mit Zeilen je Kanal (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*„Plattform-Performance & Auszahlungen“ mit Zeilen je Kanal (erfundene Daten einer Beispielfirma)*

Verkaufst du auf mehreren Plattformen, willst du wissen, welche sich lohnt. Dafür gibt es im Cockpit den Abschnitt **Plattform-Performance & Auszahlungen**.

## Der Vergleich je Kanal

Jede Plattform oder jeder Kanal hat eine Zeile. Du siehst:

- Bestellungen
- Brutto-Umsatz
- Marktplatz-Gebühren
- Wareneinsatz & Versand
- Netto-Profit
- Marge
- Nächste Auszahlung

Die nächste Auszahlung liest teleint bei Amazon und TikTok. Bei einer bereits gezahlten Auszahlung steht „ausgezahlt“ mit Datum, sonst „am“ mit dem erwarteten Datum. Ist noch kein Marktplatz verbunden, steht dort „Noch kein Marktplatz verbunden.“

### Was die Spalten bedeuten

- **Bestellungen:** Wie viele Bestellungen im gewählten Zeitraum zu dem Kanal gehören.
- **Brutto-Umsatz:** Das, was deine Kunden bezahlt haben.
- **Marktplatz-Gebühren:** Provisionen und andere Gebühren des Kanals.
- **Wareneinsatz & Versand:** Einkauf und Versandkosten zusammen.
- **Netto-Profit und Marge:** Was nach allen Abzügen bleibt, und der Anteil davon.
- **Nächste Auszahlung:** Das Datum der nächsten Auszahlung des Marktplatzes.

Der Zeitraum, den du oben im Cockpit gewählt hast, gilt auch hier.

### Ein Beispiel

Das Beispiel ist erfunden. Eine Beispielfirma verkauft auf Amazon, TikTok und Etsy. Im Vergleich sieht sie: Amazon hat die meisten Bestellungen, aber wegen der FBA-Kosten nur eine Marge von 12 %. TikTok hat weniger Bestellungen und eine Marge von 24 %. Sie klickt auf die Zeile TikTok und sieht Kennzahlen, Verlauf und Wasserfall nur für diesen Kanal. So findet sie schnell, bei welcher Zeile die Gebühren am stärksten drücken.

## Zeile anklicken filtert das Cockpit

Klickst du auf eine Zeile, filtert das ganze Cockpit auf diese Plattform. Kennzahlen, Verlauf und Wasserfall zeigen dann nur noch ihre Zahlen. Zurück zu allen Plattformen kommst du über den Filter **Plattform**.

## Versandarten & Odoo-Bestand

Dieser Abschnitt zeigt, wie du ausliefern lässt:

- **FBA:** Versand durch Amazon
- **FBM:** Eigenversand
- **Dropship:** Versand durch den Lieferanten
- **MCF:** Multi-Channel-Fulfillment

Zu den Versandarten siehst du die Stückzahl. Beim Amazon-Lager steht zusätzlich, wie lange der Bestand reicht, zum Beispiel „Reichweite ca. 20 Tage bei 30 Stk. in 30 Tagen“. Ist alles weg und nichts unterwegs, steht dort „Ausverkauft, nichts im Zulauf“. Ist alles gut, steht dort „Keine Bestandswarnung (Amazon-Lager).“ Ware, die noch zum Amazon-Lager unterwegs ist, nennt das Cockpit „im Zulauf“.

Dazu siehst du den Odoo Lagerwert (zum Einkaufspreis), die Reichweite und Bestandswarnungen für das Amazon-Lager.

## Aktuelle Bestellungen & Auftrags-Profit

Die Tabelle zeigt deine neuesten Bestellungen: Bestell-Nr., Plattform, Kunde & Artikel, Versand & Odoo, Status, Umsatz und Auftrags-Profit. In der Spalte Aktion steht **Prüfen**.

Ein Klick auf eine Bestellung öffnet ein Fenster. Es zeigt Brutto, Gebühren, Steuer, Versand, Ware, Anlieferung plus Sonstiges und den Netto-Profit. Von dort kommst du mit **In Bestellungen öffnen** zur Bestellung. Der Knopf **Alle Bestellungen öffnen** bringt dich zur ganzen Liste.

## Die Auszahlungen im Detail

Die genaue Abstimmung deiner Auszahlungen findest du unter **Auszahlungen**. Dort zeigt eine Ampel, ob ein Statement aufgeht (grün) oder eine Differenz hat (rot). Du siehst Kanal, Shop, Datum der Abrechnung, Zahlung, Auszahlung und den Odoo-Vorgang. Auch das ist nur lesend. Die Ampel zeigt dir, bei welcher Auszahlung du genauer hinschauen musst. Wie eine Amazon-Abrechnung Monat für Monat bis zur Auszahlung läuft, steht unter [Abrechnungen](../buchhaltung/abrechnungen.md).

## Hinweise zur Rechnung

Unten auf der Seite steht „Berechnung zuletzt geändert am …“ und „Live kalkuliert“. Die Zahlen sind also der aktuelle Stand aus deinen Daten.

## Typische Fehler

- Die Tabelle ist leer und zeigt „Noch kein Marktplatz verbunden.“ Verbinde zuerst einen Marktplatz unter [Marktplätze](../marktplaetze/README.md).
- Bei der nächsten Auszahlung steht nichts. teleint liest sie nur bei Amazon und TikTok. Bei den anderen Kanälen bleibt das Feld leer.
- In „Wareneinsatz & Versand“ steht „–“. Dann fehlen Einkaufs- oder Paketpreise. Öffne den [Wasserfall](../cockpit/wasserfall.md) und die Details.
- Eine Auszahlung steht auf Rot. Dann gibt es eine Differenz. Mehr dazu steht unter [Abrechnungen](../buchhaltung/abrechnungen.md).

## Häufige Fragen

**Kann ich hier eine Auszahlung buchen?**
Nein. Das Cockpit liest nur.

**Wohin komme ich, wenn ich eine Bestellung genauer ansehen will?**
Klicke auf die Zeile. Im Fenster wählst du **In Bestellungen öffnen**.

**Wie komme ich wieder zu allen Plattformen?**
Stelle oben den Filter **Plattform** auf **Alle Plattformen**.

**Was heißt „Live kalkuliert“?**
Die Zahlen sind der aktuelle Stand aus deinen Daten. Unten auf der Seite steht außerdem, wann die Berechnung zuletzt geändert wurde.

## So hilft dir die KI

Schreib: „Welche Plattform bringt mir im letzten Monat den meisten Netto-Profit?“ Die KI liest Plattformen und Kennzahlen und antwortet mit Link ins Cockpit.

## Weiterlesen

- [Kennzahlen im Cockpit](../cockpit/kennzahlen.md)
- [Der Wasserfall](../cockpit/wasserfall.md)
- [Abrechnungen](../buchhaltung/abrechnungen.md)

---

‹ [Der Wasserfall: vom Brutto zum echten Netto-Profit](wasserfall.md)
