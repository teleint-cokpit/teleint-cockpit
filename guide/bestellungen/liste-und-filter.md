[Guide](../README.md) › [Bestellungen](README.md) › Liste und Filter

# Liste und Filter

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/bestellungen/liste-und-filter-dunkel.png"><img src="../bilder/bestellungen/liste-und-filter.png" alt="Menü „Bestellungen“ mit Reitern, Kacheln und Filterleiste (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Bestellungen“ mit Reitern, Kacheln und Filterleiste (erfundene Daten einer Beispielfirma)*

Die Seite **Bestellungen** trägt den Untertitel „Alle Marktplätze und deine Aufträge in Odoo“. Alle Rollen sehen nur die Bestellungen der eigenen Firma. Die Liste ist zum Lesen. Aktionen machst du auf der Bestellkarte.

## Die Reiter

- **Alle:** Marktplätze und reine Odoo-Aufträge zusammen.
- **Marktplätze**
- **Amazon**
- **TikTok**
- **Etsy:** nur, wenn es einen Etsy-Kanal gibt.
- **Odoo:** Aufträge, die nur in Odoo stehen, etwa aus dem Webshop oder von Hand.

## Die Kacheln und der Streifen

Oben siehst du vier Kacheln: Bestellungen (mit „+x heute“), Automatisch erledigt, Deine Aufgaben und Probleme. Darunter steht der Streifen „Was ist zu tun?“. Er zeigt zum Beispiel:

- Auftrag fehlt in Odoo, mit dem Knopf **Aufträge holen ›**
- Sendungsnummer fehlt, mit dem Knopf **Nummern eintragen ›**
- Einkauf noch Entwurf, mit dem Knopf **Lieferantenbestellung bestätigen ›**

## Suche und Filter

Die Suche findet Name, Bestellnummer, SKU und Sendungsnummer. Mit **Versand** und **Stand** grenzt du ein. Die Stände sind: Auftrag fehlt, Lieferant nicht bestellt, Sendungsnr. fehlt, versendet, Zahlung offen und Versand fehlgeschlagen. Im Tabellenfilter wählst du Marktplatz, Shop, „In Odoo“ (gefunden, nicht gefunden, noch nicht abgeglichen) und Versand. **Filter zurücksetzen** leert alles.

Unter der Liste steht „x von y Bestellungen“ und „Zuletzt geholt: …“ oder „Automatik ist aus“.

## Neue Bestellungen holen

Diese Knöpfe sehen nur Inhaber, und nur wenn ein passender Kanal da ist:

- **Bestellungen von Amazon holen:** Du wählst Kanal, Länder und den Zeitraum. teleint liest ohne Käuferdaten, höchstens 2.000 Bestellungen je Klick.
- **In Odoo abgleichen:** sucht je Amazon-Bestellung Auftrag und Rechnung in Odoo. Das ist nur lesen.
- **Aufträge von Odoo holen:** holt die Odoo-Aufträge eines Zeitraums, ebenfalls nur lesend.

## Bestellungen exportieren

Markiere Bestellungen und wähle **Exportieren**. Du bestimmst das Ziel, für wen die Datei ist (Buchhaltung oder Warenwirtschaft) und die Vorlage. Wie du Vorlagen baust, steht unter [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md).

## So hilft dir die KI

Schreib in den Chat: „Welche Bestellungen haben noch keinen Auftrag in Odoo?“ Die KI liest die Bestellungen ohne Kundennamen und Adressen und nennt dir die betroffenen Nummern.

## Weiterlesen

- [Auftrag nach Odoo](../bestellungen/auftrag-nach-odoo.md)
- [Rechnung und Versand](../bestellungen/rechnung-und-versand.md)
- [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md)

---

[Auftrag nach Odoo](auftrag-nach-odoo.md) ›
