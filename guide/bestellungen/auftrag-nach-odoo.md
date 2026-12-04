[Guide](../README.md) › [Bestellungen](README.md) › Auftrag nach Odoo

# Auftrag nach Odoo

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/bestellungen/auftrag-nach-odoo-dunkel.png"><img src="../bilder/bestellungen/auftrag-nach-odoo.png" alt="Bestellkarte mit dem Kasten „Auftrag & Lieferant“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Bestellkarte mit dem Kasten „Auftrag & Lieferant“ (erfundene Daten einer Beispielfirma)*

Aus einer Bestellung kann teleint in Odoo einen Auftrag machen. Das geht bei TikTok und Etsy. Amazon-Bestellungen holt Odoo selbst. teleint legt dort keine Aufträge an und gleicht sie nur ab.

## Die Einstellung je Marktplatz

Öffne **Marktplätze**, dort bei deinem Marktplatz **Einstellungen ›**. Im Abschnitt „Bestellungen in Odoo anlegen (Auftrags-Workflow)“ stehen drei Karten:

1. **Nicht anlegen (Nur Abgleich):** Es entsteht kein Beleg. teleint gleicht nur Sendungsnummern ab.
2. **Als Entwurf / Angebot anlegen:** Das ist die Empfehlung. Der Auftrag steht als Entwurf mit Kunde, Lieferadresse und Artikeln in Odoo. Es wird nichts gebucht.
3. **Sofort bestätigen (Verkaufsauftrag):** Der Auftrag wird bestätigt, der Bestand reserviert und der Lieferschein erzeugt.

Bei Amazon steht dort der Hinweis „Teleint legt keine Aufträge an“. Mit dem Haken **Odoo holt die Bestellungen selbst** bestätigst du das.

## Die Knöpfe auf der Bestellkarte

Klappe eine Bestellung auf. Im Kasten **Auftrag & Lieferant** findest du:

- **Auftrag anlegen:** legt ein Angebot als Entwurf an. Gibt es schon einen Auftrag mit der Bestellnummer, verknüpft teleint ihn nur.
- **In Odoo anlegen:** legt den Auftrag an und bestätigt ihn gleich, wenn „Bestätigen“ dranhängt. Bei Dropshipping erzeugt Odoo die Bestellung beim Lieferanten.
- **Auftrag bestätigen:** macht aus dem Angebot einen Auftrag.
- **Auftrag holen:** sucht einen vorhandenen Auftrag in Odoo und holt den Stand.
- **Lieferantenbestellung bestätigen** und **Lieferung bestätigen:** bestätigen Einkauf und Lieferung in Odoo. Die Lieferung bucht den Bestand ab.

Schreiben darf teleint nur, was du an der Odoo-Verbindung erlaubt hast. Lies dazu [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md).

## Steuer und Erlöskonto

Im selben Kasten änderst du Steuerposition, Steuer und Erlöskonto des Auftrags. Dazu gibt es **Vorschlag übernehmen**, **Konto laut Regel setzen** und **Als Regel merken**. Das geht nur bei einem bestätigten Auftrag ohne Rechnung, und nur wenn „Steuerposition am Auftrag richtigstellen“ erlaubt ist.

## Stand und Fehler

Der Verlauf der Karte zeigt die Stufen: Von Marktplatz geholt, Auftrag in Odoo, Einkauf oder Lager, Sendungsnummer, An Marktplatz gemeldet. In der Liste findest du offene Fälle mit dem Stand „Auftrag fehlt“.

## So hilft dir die KI

Schreib in den Chat: „Leg für die TikTok-Bestellung 1234 einen Auftrag in Odoo an.“ Die KI legt nur eine Vorschau mit Nummer ab. Den Auftrag erzeugst du selbst per Klick.

## Weiterlesen

- [Rechnung und Versand](../bestellungen/rechnung-und-versand.md)
- [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md)
- [Änderungen: Vorschau und Ja](../ki/aenderungen.md)

---

‹ [Liste und Filter](liste-und-filter.md) · [Rechnung und Versand](rechnung-und-versand.md) ›
