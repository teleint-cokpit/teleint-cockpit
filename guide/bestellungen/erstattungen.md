[Guide](../README.md) › [Bestellungen](README.md) › Erstattungen

# Erstattungen

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/bestellungen/erstattungen-dunkel.png"><img src="../bilder/bestellungen/erstattungen.png" alt="Menü „Bestellungen“, Unterpunkt „Erstattungen“ mit der Liste (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Bestellungen“, Unterpunkt „Erstattungen“ mit der Liste (erfundene Daten einer Beispielfirma)*

Unter **Bestellungen** findest du in der Seitenleiste den Unterpunkt **Erstattungen**. Die Seite zeigt die importierten Erstattungen und Retouren deiner Marktplätze. Sie ist nur zum Lesen. Es gibt dort keine Knöpfe.

## Die Spalten

- **Retourennummer**
- **Shop**
- **Bestellung:** Fehlt die Bestellung in teleint, steht dort „noch nicht importiert“.
- **Erstellt am**
- **Art**
- **Status**
- **Erstattet:** der erstattete Betrag

Mit dem Filter **Shop** siehst du nur einen Kanal. Die Liste ist nach „Erstellt am“ sortiert, die neueste Erstattung steht oben. Du kannst nach der Retourennummer suchen.

Art und Status zeigt teleint so, wie der Marktplatz sie liefert. Der Betrag steht in der Währung der Erstattung.

## Was du mit der Liste anfängst

Die Seite beantwortet drei Fragen:

1. Welche Erstattungen sind bei mir eingegangen?
2. Zu welcher Bestellung gehören sie?
3. Wie viel Geld ging zurück?

Steht in der Spalte Bestellung „noch nicht importiert“, kennt teleint die zugehörige Bestellung noch nicht. Wie du Bestellungen holst, steht unter [Liste und Filter](../bestellungen/liste-und-filter.md).

## Wo Erstattungen sonst auftauchen

- Auf der Bestellkarte steht die Erstattung im Kasten „Kosten & Ergebnis“.
- Im Cockpit zeigt die Kennzahl „Bestellungen & Ø Warenkorb“ den Anteil der Retouren in Prozent. Im Wasserfall steht eine Zeile „Rücksendungen“.
- In den Artikel-Ergebnissen kannst du den Schalter „Rücksendung wieder verkaufbar“ setzen. Er gilt, wenn kein Amazon-Rücksendebericht vorliegt.
- Zur Erstattung legt teleint in Odoo eine Gutschrift an, soweit du das erlaubt hast. Fehlt sie, meldet die Karte „Gutschrift fehlt in Odoo“.

## Beispiel aus dem Alltag

Eine Beispielfirma verkauft einen Artikel für 40,00 €. Alle Zahlen sind erfunden. Der Kunde schickt ihn zurück und bekommt 40,00 € erstattet. In der Liste steht jetzt eine Zeile mit der Retourennummer, dem Shop und dem erstatteten Betrag. Auf der Bestellkarte zeigt der Kasten „Kosten & Ergebnis“ die Zeile „Erstattung netto“. Im Cockpit zählt die Bestellung im Anteil der Retouren. Kommt die Ware zurück und lässt sich wieder verkaufen, setzt du in den Artikel-Ergebnissen den Schalter „Rücksendung wieder verkaufbar“. Dann zieht teleint den Einkauf nicht ab. Ohne den Schalter und ohne Amazon-Rücksendebericht rechnet teleint die Ware als vernichtet.

## So rechnet der Wasserfall mit Rücksendungen

In der Zeile „Rücksendungen“ stehen drei Teile: die Erstattung an Kunden, vernichtete Ware (Ware, Anlieferung, Sonstiges) und wieder verkaufbare Ware ohne Abzug. Gibt es zu einer Rücksendung keinen Amazon-Rücksendebericht, weist teleint darauf hin und rechnet sie als vernichtet. Mehr dazu steht im [Wasserfall](../cockpit/wasserfall.md).

## Typische Fehler

- Die Erstattung fehlt in der Liste. Die Seite zeigt nur importierte Erstattungen. Prüfe den Filter **Shop**.
- Der Erstattungsbetrag ist im Profit nicht sichtbar. Prüfe, ob die Steuer der Bestellung schon bekannt ist. Bis dahin steht dort „offen“ mit dem Grund „Steuer noch nicht bekannt“.
- In Odoo fehlt die Gutschrift. Die Karte meldet „Gutschrift fehlt in Odoo“. Prüfe, ob du das Schreiben der Gutschrift an der Odoo-Verbindung erlaubt hast.

## Häufige Fragen

**Kann ich eine Erstattung hier auslösen?** Nein. Die Seite ist nur zum Lesen und hat keine Knöpfe.

**Warum steht bei der Bestellung „noch nicht importiert“?** teleint hat die Bestellung zu dieser Erstattung noch nicht geholt.

**Wo sehe ich die Gutschriften in der Buchhaltung?** In den Abrechnungen. Dort zählt eine Erstattung als Gutschrift an den Kunden. Siehe [Abrechnungen](../buchhaltung/abrechnungen.md).

## So hilft dir die KI

Schreib in den Chat: „Rechne mir Bestellung 1234 nach.“ Die KI nennt Erlös, Erstattung, Gebühren, Einkauf, Versand und Ergebnis der Bestellung.

## Weiterlesen

- [Liste und Filter](../bestellungen/liste-und-filter.md)
- [Der Wasserfall](../cockpit/wasserfall.md)
- [Kennzahlen im Cockpit](../cockpit/kennzahlen.md)

---

‹ [Rechnung und Versand](rechnung-und-versand.md)
