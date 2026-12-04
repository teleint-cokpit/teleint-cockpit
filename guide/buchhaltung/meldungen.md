[Guide](../README.md) › [Buchhaltung](README.md) › Meldungen

# Meldungen

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/meldungen-dunkel.png"><img src="../bilder/buchhaltung/meldungen.png" alt="Fenster „Zeilen des Steuerberichts“ mit Fallart und Meldeschema (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Fenster „Zeilen des Steuerberichts“ mit Fallart und Meldeschema (erfundene Daten einer Beispielfirma)*

teleint liefert Bausteine für deine Meldungen. Eine Meldung selbst gibt teleint nicht ab. Diese Seite beschreibt, welche Zahlen du bekommst.

## Aus dem Steuerbericht

teleint liest den Umsatzsteuerbericht von Amazon ein. Je Bestellung zeigt es Land, Fallart und Meldeschema. Im Fenster **Zeilen des Steuerberichts** stehen je Zeile Artikel, von → nach, Satz und Meldeschema. Dazu vergleicht teleint den Steuerbericht mit dem Odoo-Auftrag: Netto, Steuer, Brutto, Satz, Land und Unterschied.

Die Fallarten sind:

- Inland
- Lager im Land (FBA)
- OSS ermäßigt oder Normalsatz
- innergemeinschaftliche Lieferung (UID, 0 %). Geht sie aus einem Auslandslager ab, gehört sie in die Meldungen des Lagerlandes, nicht des Sitzlandes.
- Drittland
- Marktplatz führt ab

Der Hinweis „Steuer melden“ nennt je Bestellung: Inland (mit Land) oder OSS. Der Punkt „Steuer stimmt nicht“ erscheint, wenn die Steuerposition nicht zum Lager passt.

## OSS

teleint bucht OSS in Odoo als Steuerposition je Lieferland. Ein Verkauf aus einem Auslandslager an einen Kunden im selben Land ist Inland dieses Landes. teleint behandelt ihn nicht als OSS.

## Zusammenfassende Meldung

Die Zusammenfassende Meldung nimmt die UID des Geschäftskunden vom Partner in Odoo. Darum trägt teleint die UID aus dem Steuerbericht dort nach. Mit **UID in Odoo nachtragen** passiert das. teleint überschreibt nie eine vorhandene UID.

## Steuerregeln

Je Land und Art pflegst du Steuerregeln mit Steuersatz, Odoo-Steuer, Kontoschlüsseln und DATEV-BU. Die Art kann Inland, OSS, Reverse Charge, Ausfuhr, ig. Lieferung oder Lager im Lieferland sein. Die Spalte „Prüfung“ prüft die Regel gegen Odoo.

## So hilft dir die KI

Schreib in den Chat: „Welche Bestellungen im Oktober sind als OSS markiert?“ Die KI nutzt **abrechnungspunkte_ansehen** und **abrechnung_ansehen** und rechnet die Zahlen für dich zusammen. Ändern würde sie nur über eine Vorschau. Ausgeführt wird nur mit der passenden Stufe, nach deinem „ja“, oder per Klick.

teleint ist ein technisches Hilfsmittel und erbringt keine Steuer- oder Rechtsberatung. Die Verantwortung für Buchungen und Steuermeldungen liegt bei dir.

## Weiterlesen

- [Steuerdatei](../buchhaltung/steuerdatei.md)
- [Abrechnungen](../buchhaltung/abrechnungen.md)
- [Exporte](../buchhaltung/exporte.md)

---

‹ [Übergabe-Prüfung](uebergabe-pruefung.md) · [Exporte](exporte.md) ›
