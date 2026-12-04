[Guide](../README.md) › [Cockpit](README.md) › Kennzahlen im Cockpit

# Kennzahlen im Cockpit

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/cockpit/kennzahlen-dunkel.png"><img src="../bilder/cockpit/kennzahlen.png" alt="Cockpit „Übersicht & Finanz-Cockpit“ mit den vier Kennzahlen und dem Verlauf (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Cockpit „Übersicht & Finanz-Cockpit“ mit den vier Kennzahlen und dem Verlauf (erfundene Daten einer Beispielfirma)*

Das Cockpit trägt die Überschrift „Übersicht & Finanz-Cockpit“. Es zeigt Kennzahlen über alle Marktplätze, Einkaufskosten, Gebühren und Deckungsbeitrag. Die Zahlen kommen aus deinen Daten in teleint. Die Seite liest nur.

## Der Status oben

Oben siehst du, wie es um Odoo steht: „Odoo Sync aktiv“ mit Uhrzeit, „Odoo Sync Fehler“, „Odoo Sync · noch kein Lauf“ oder „Odoo nicht verbunden“.

## Die Filter

1. **Plattform:** Alle Plattformen, Amazon, TikTok, Etsy oder Odoo Direkt.
2. **Zeitraum:** Heute, 7 Tage, 30 Tage, Monat oder Jahr.

Deine Auswahl steht in der Adresse. Du kannst die Seite also mit gewähltem Filter als Lesezeichen speichern.

Ohne Auswahl zeigt das Cockpit alle Plattformen und die letzten 30 Tage. Unter **Monat** suchst du dir einen einzelnen Monat aus. Zur Wahl stehen die letzten 24 Monate, der neueste zuerst. Der Filter **Jahr** zeigt das ganze laufende Jahr.

Mit **Odoo Direkt** siehst du nur Aufträge, die direkt in Odoo entstanden sind, also aus einem Webshop oder von Hand. Der Kanal heißt im Cockpit „Odoo Direkt (Webshop & händisch)“.

### So gehst du vor

1. Wähle oben die Plattform. Willst du alles sehen, lass **Alle Plattformen** stehen.
2. Wähle den Zeitraum. Für den Monatsabschluss nimmst du **Monat**, für den schnellen Blick am Morgen **Heute** oder **7 Tage**.
3. Lies die vier Kennzahlen von links nach rechts. Dann siehst du den Verlauf.
4. Ganz unten prüfst du, ob unter „Was ist zu tun?“ Karten stehen.

## Die vier Kennzahlen

- **Gesamtumsatz (Brutto):** dazu auch der Nettowert.
- **Ausgaben & Gebühren Gesamt:** aufgeteilt in Einkaufspreis, Gebühren und FBA. Du siehst auch den Anteil vom Umsatz.
- **Netto-Profit (Deckungsbeitrag):** dazu die Netto-Marge.
- **Bestellungen & Ø Warenkorb:** dazu der Anteil der Retouren in Prozent und die „Auto-Quote Odoo“.

Beträge in Fremdwährung rechnet teleint mit dem EZB-Kurs vom Bestelltag um. Die Steuer richtet sich nach dem Odoo-Auftrag.

### Was die Zahlen genau bedeuten

- Bei **Gesamtumsatz (Brutto)** zeigt dir teleint auch den Nettowert.
- **Ausgaben & Gebühren Gesamt** ist die Summe aus Einkaufspreis, Gebühren und FBA-Versand. Daneben steht, wie viel Prozent vom Umsatz das sind.
- Die **Netto-Marge** ist der Netto-Profit im Verhältnis zum Brutto-Umsatz der Bestellungen, für die ein Profit bekannt ist.
- Die Retouren sind der Anteil der Bestellungen, die eine Erstattung haben.
- Die **Auto-Quote Odoo** zeigt, wie viele Bestellungen schon in Odoo angekommen sind. Sie erscheint nur, wenn Odoo verbunden ist.
- Das farbige Etikett mit Prozent neben Umsatz und Profit zeigt die Veränderung gegenüber dem Zeitraum davor. Grün heißt Plus, rot heißt Minus.

Unter den Zahlen stehen manchmal kleine Hinweise. Zum Beispiel, wie viele Bestellungen aus einer Fremdwährung umgerechnet wurden oder wie viele ihre Steuer aus dem Odoo-Auftrag haben, weil Amazon keine lieferte. Bestellungen in Fremdwährung, die nicht gerechnet werden, nennt das Cockpit mit „+ … in Fremdwährung (nicht summiert)“.

### Ein Beispiel

Das Beispiel ist erfunden. Eine Beispielfirma wählt **Alle Plattformen** und **30 Tage**. Sie sieht 12.000 € Brutto-Umsatz, 6.300 € Ausgaben und Gebühren (52,5 % vom Umsatz) und 40 Bestellungen. Das Etikett neben dem Umsatz zeigt +8 %. Es heißt: Der Umsatz liegt 8 % über den 30 Tagen davor. Zeigt der Netto-Profit dagegen ein rotes Minus, schaut sie als Nächstes in den [Wasserfall](../cockpit/wasserfall.md).

## Der Verlauf

Das Diagramm „Umsatz-, Ausgaben- & Profit-Verlauf“ kannst du umschalten: Periodenwerte oder Kumuliert, und „Umsatz vs. Profit“. Ausgaben und Profit stehen nur für Bestellungen, deren Kosten bekannt sind. Bei Amazon kommen sie aus der Abrechnung.

Zeigt der Verlauf weniger Ausgaben als erwartet, fehlt oft nur die Abrechnung. Die Amazon-Abrechnung kommt meist erst nach der Bestellung.

## Was ist zu tun? (Handlungsbedarf)

Hier zeigt das Cockpit Karten mit offenen Punkten, zum Beispiel:

- Buchhaltung noch nicht eingerichtet, mit dem Knopf **Buchhaltung einrichten**.
- Bestell-Aufgaben.
- Fehlende Paketpreise unter „Versand & Lager“, mit dem Link **Jetzt eintragen ›**.
- „Daten aus Odoo“, wenn sie seit über 7 Tagen nicht geladen wurden, mit dem Knopf **Neu laden**.
- Fehler und Entwürfe.

Gibt es nichts zu tun, steht dort „✓ Nichts zu tun“.

Jede Karte hat ein Etikett für den Bereich, zum Beispiel Buchhaltung, Einrichtung, Bestellungen oder Teleint. Über der Liste steht, wie viele Punkte offen sind.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/cockpit/kennzahlen-2-dunkel.png"><img src="../bilder/cockpit/kennzahlen-2.png" alt="Cockpit unten: „Was ist zu tun?“, Fulfillment- und Odoo-Bestand, Top-Artikel nach Netto-Profit und die letzten Bestellungen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Cockpit unten: „Was ist zu tun?“, Fulfillment- und Odoo-Bestand, Top-Artikel nach Netto-Profit und die letzten Bestellungen (erfundene Daten einer Beispielfirma)*

## Top-Artikel nach Netto-Profit

Die Liste zeigt die vier besten Artikel. Ist für einen Artikel kein Profit bekannt, sortiert teleint nach Umsatz. Das siehst du am Satz unter der Überschrift: „Sortiert nach echtem Deckungsbeitrag“ oder „Sortiert nach Umsatz – Profit noch nicht bekannt“. Zu jedem Artikel gehören Stückzahl, Umsatz und Marge.

## Typische Fehler

- Der Netto-Profit wirkt zu hoch. Dann fehlen bei einigen Bestellungen Kosten. Öffne den [Wasserfall](../cockpit/wasserfall.md) und klicke bei der Zeile auf **Details ›**.
- Eine Zahl zeigt „–“. Dann ist der Wert noch nicht bekannt.
- Unter „Ergebnis je Artikel“ steht, Amazon-Bestellungen ohne Betrag seien nicht gerechnet. Amazon prüft diese Bestellungen noch.

## Häufige Fragen

**Kann ich im Cockpit etwas kaputt machen?**
Nein. Die Seite liest nur. Ändern kannst du dort nur ein paar Kostenangaben je Artikel.

**Warum steht oben „Odoo nicht verbunden“?**
Du hast Odoo noch nicht verbunden. Die Auto-Quote Odoo erscheint dann nicht. Wie du Odoo verbindest, steht unter [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md).

**Kann ich die Ansicht weitergeben?**
Ja. Plattform und Zeitraum stehen in der Adresse. Schicke den Link, dann sieht dein Kollege dieselbe Auswahl, wenn er die Seite sehen darf.

**Was bedeutet „aus 40 von 52“ neben einer Zahl?**
Der Wert ist dann nur für einen Teil der Bestellungen bekannt, zum Beispiel für 40 von 52.

## So hilft dir die KI

Schreib in den Chat: „Was ist heute zu tun?“ Die KI liest Kennzahlen, offene Aufgaben, Bestandswarnungen, Top-Artikel und neueste Bestellungen und antwortet mit Link zur passenden Seite. Mit dem Knopf **✦ KI fragen** im Cockpit gibst du ihr die Aufgabe direkt von der Seite aus.

## Weiterlesen

- [Der Wasserfall](../cockpit/wasserfall.md)
- [Plattformen und Auszahlungen](../cockpit/plattformen-und-auszahlungen.md)
- [Einrichtungs-Assistent](../start/einrichtungs-assistent.md)

---

[Der Wasserfall: vom Brutto zum echten Netto-Profit](wasserfall.md) ›
