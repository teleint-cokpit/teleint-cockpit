[Guide](../README.md) › [Warenwirtschaft](README.md) › Artikel laden

# Artikel laden

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/warenwirtschaft/artikel-laden-dunkel.png"><img src="../bilder/warenwirtschaft/artikel-laden.png" alt="Reiter „Verbindung“ mit der Liste „Artikel aus Odoo“ und dem Fenster rechts (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Reiter „Verbindung“ mit der Liste „Artikel aus Odoo“ und dem Fenster rechts (erfundene Daten einer Beispielfirma)*

Wenn Odoo verbunden ist, lädt teleint die Stammdaten von selbst. Täglich liest es Artikel, Konten, Steuern, Journale, Partner und Lieferantenpreise. Den Bestand holt es zweimal pro Stunde. Auf Klick geht es sofort: im Cockpit mit **Neu laden**, wenn die Daten seit über 7 Tagen nicht geladen wurden.

## Die Liste „Artikel aus Odoo“

Die Liste steht unter **Warenwirtschaft › Verbindung**. Die Suche findet Name, Referenz und EAN. Die Spalten sind Bild, Interne Referenz, Name, EAN, Preis, Bestand und Erlöskonto. Hauptartikel zeigen ihre Varianten und die Summe.

Ein Klick auf eine Zeile öffnet rechts ein Fenster. Es ist nur zum Ansehen und zeigt:

- Grunddaten, Preise, Gewicht und Volumen, Bestand, Steuer und Konten
- **Auf den Portalen:** die verknüpften Portal-Artikel mit SKU und Menge je Verkauf
- Gemeinsame Angaben für alle Varianten und die Variantenliste

Ändern kannst du die Daten nur in Odoo.

## Lieferantenpreise und Stücklisten

Den Wareneinsatz einer Bestellung rechnet teleint in dieser Reihenfolge: Lieferantenpreis in Odoo am Bestelltag (bei Bedarf mit Stückliste), sonst Stückliste, sonst Odoo-Kosten, sonst dein eigener Einkaufspreis. Fehlt jeder Wert, zeigt das Cockpit „EK fehlt“.

## Neuer Artikel

Mit **＋ Neuer Artikel** legst du einen Artikel direkt in Odoo an. Das geht nur mit dem Odoo-Haken für Artikel, Preise und Kategorien. Das Formular hat die Abschnitte Grunddaten, Preise und Steuern, Versand, Texte und Varianten. Du gibst zum Beispiel Name, Artikelnummer, EAN, Kategorie, Verkaufs- und Einkaufspreis und Gewicht ein. Pro Artikel sind bis zu 3 Merkmale und 100 Varianten möglich. Fehlen EAN, Gewicht oder Verkaufspreis, weist teleint darauf hin. Anlegen geht trotzdem. Mit **In Odoo anlegen** entsteht der Artikel sofort. **Kopieren** öffnet „Neuer Artikel (Kopie)“ mit leerer Artikelnummer und EAN.

## So hilft dir die KI

Schreib in den Chat: „Lade die Daten aus Odoo neu.“ Die KI lädt die Stammdaten, je Bereich höchstens alle 5 Minuten. Frag sie auch: „Welche Einkaufspreise gelten heute?“

## Weiterlesen

- [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md)
- [Artikel-Übersicht](../artikel/uebersicht.md)
- [Automatische Läufe](../marktplaetze/automatische-laeufe.md)

---

‹ [Odoo verbinden](odoo-verbinden.md) · [Ohne Odoo](ohne-odoo.md) ›
