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

## So liest du eine Zeile

Jede Bestellung hat eine Zeile mit diesen Spalten: Nr., Marktplatz, Kunde, Artikel, Versand, Stand, Schritte, Betrag und Zu tun.

- Nr.: Bestellnummer mit dem Bestelldatum darunter. Das Datum steht in der Zeitzone deiner Firma. Bei TikTok stehen die Ziffern in Dreiergruppen. Suche und Kopieren nehmen die echte Nummer.
- Marktplatz: Bei Amazon steht die Domain dabei, zum Beispiel Amazon.it. Daneben steht das Lieferland. Ist es noch nicht bekannt, steht dort „Land offen“.
- Kunde: Name und Ort des Empfängers. Hat der Marktplatz keinen Namen herausgegeben, siehst du Postleitzahl und Ort. Solange die Zahlung offen ist, steht dort „Amazon-Kunde“ (oder der Name des Marktplatzes) und „Name kommt nach der Zahlung“.
- Artikel: der erste Artikel mit Stückzahl und SKU. Gibt es mehr, steht dort zum Beispiel „+ 1 weiterer“.
- Versand: ein Kürzel. FBA heißt Amazon versendet. FBM heißt, du versendest selbst aus deinem Lager. Dropship heißt, der Lieferant versendet. MCF heißt, das Amazon-Lager versendet für einen anderen Marktplatz.
- Stand: ein Klartext in einer farbigen Pille. Rot heißt storniert oder Versand fehlgeschlagen. Grün heißt versendet. Orange heißt, du bist dran. Grau heißt, die Bestellung wartet auf die Zahlung. Alles andere ist blau.
- Schritte: fünf Punkte, nämlich „Von Marktplatz geholt“, „Auftrag in Odoo“, „Einkauf oder Lager“, „Sendungsnummer“ und „An Marktplatz gemeldet“. Ein Punkt ist erledigt, offen oder „du bist dran“.
- Betrag: der Bruttobetrag. Darunter steht klein das Ergebnis der Bestellung, grün bei Gewinn und rot bei Verlust. Ist noch etwas unbekannt, steht dort grau „offen“. Bei Bestellungen ohne Betrag und bei stornierten Bestellungen fehlt das Ergebnis.

Klappe eine Zeile auf, siehst du vier Kästen: Bestellung, Auftrag & Lieferant, Versand & Rechnung und Verlauf. Bei verbundener Warenwirtschaft heißt der letzte Kasten Buchhaltung. Was du in den Kästen tust, steht in [Auftrag nach Odoo](../bestellungen/auftrag-nach-odoo.md) und [Rechnung und Versand](../bestellungen/rechnung-und-versand.md).

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/bestellungen/bestellung-aufgeklappt-dunkel.png"><img src="../bilder/bestellungen/bestellung-aufgeklappt.png" alt="Eine Bestellung aufgeklappt: die vier Kästen Bestellung, Auftrag & Lieferant, Versand & Rechnung und Buchhaltung (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Eine Bestellung aufgeklappt: die vier Kästen Bestellung, Auftrag & Lieferant, Versand & Rechnung und Buchhaltung (erfundene Daten einer Beispielfirma)*

## Die Stände im Klartext

- Auftrag fehlt: Zu der Bestellung gibt es in Odoo noch keinen Auftrag.
- Lieferant nicht bestellt: Der Einkauf beim Lieferanten steht noch als Entwurf da.
- Sendungsnr. fehlt: Du oder dein Lieferant müsst die Sendungsnummer eintragen.
- Warenwirtschaft versendet: Deine Warenwirtschaft hat den Versand übernommen.
- versendet: Die Bestellung ist raus.
- Zahlung offen: Der Kunde hat noch nicht bezahlt.
- Versand fehlgeschlagen: Der Versand ans Amazon-Lager hat nicht geklappt.

## Die Kacheln und der Streifen

Oben siehst du vier Kacheln: Bestellungen (mit „+x heute“), Automatisch erledigt, Deine Aufgaben und Probleme. Darunter steht der Streifen „Was ist zu tun?“. Er zeigt zum Beispiel:

- Auftrag fehlt in Odoo, mit dem Knopf **Aufträge holen ›**
- Sendungsnummer fehlt, mit dem Knopf **Nummern eintragen ›**
- Einkauf noch Entwurf, mit dem Knopf **Lieferantenbestellung bestätigen ›**

Ist alles erledigt, steht im Streifen „✓ Alles erledigt“. Unter „Automatisch erledigt“ siehst du, wie viel Prozent ohne Handgriff liefen.

## Suche und Filter

Die Suche findet Name, Bestellnummer, SKU und Sendungsnummer. Mit **Versand** und **Stand** grenzt du ein. Die Stände sind: Auftrag fehlt, Lieferant nicht bestellt, Sendungsnr. fehlt, versendet, Zahlung offen und Versand fehlgeschlagen. Im Tabellenfilter wählst du Marktplatz, Shop, „In Odoo“ (gefunden, nicht gefunden, noch nicht abgeglichen) und Versand. **Filter zurücksetzen** leert alles.

Unter der Liste steht „x von y Bestellungen“ und „Zuletzt geholt: …“ oder „Automatik ist aus“.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/bestellungen/liste-und-filter-2-dunkel.png"><img src="../bilder/bestellungen/liste-und-filter-2.png" alt="Die Bestellliste mit Marktplatz, Land, Artikel, Versand, Status und Betrag (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Die Bestellliste mit Marktplatz, Land, Artikel, Versand, Status und Betrag (erfundene Daten einer Beispielfirma)*

Passt nichts zu deiner Auswahl, steht dort „Keine Bestellungen für diese Auswahl.“ Mit **Alle Filter zurücksetzen** startest du neu.

## Beispiel aus dem Alltag

Eine Beispielfirma verkauft auf Amazon und TikTok. Am Morgen zeigt der Streifen „3 Sendungsnummern fehlen“ und „1 Auftrag fehlt in Odoo (Bestellung 123-4567890)“. Alle Zahlen sind erfunden. Die Händlerin klickt **Nummern eintragen ›**. Danach wählt sie unter **Stand** den Eintrag „Auftrag fehlt“ und sieht die eine Bestellung. Sie klappt die Zeile auf und holt den Auftrag auf der Karte. Am Ende steht im Streifen „✓ Alles erledigt“.

## Neue Bestellungen holen

Diese Knöpfe sehen nur Inhaber, und nur wenn ein passender Kanal da ist:

- **Bestellungen von Amazon holen:** Du wählst Kanal, Länder und den Zeitraum. teleint liest ohne Käuferdaten, höchstens 2.000 Bestellungen je Klick.
- **In Odoo abgleichen:** sucht je Amazon-Bestellung Auftrag und Rechnung in Odoo. Das ist nur lesen.
- **Aufträge von Odoo holen:** holt die Odoo-Aufträge eines Zeitraums, ebenfalls nur lesend.

## Bestellungen exportieren

Markiere Bestellungen und wähle **Exportieren**. Du bestimmst das Ziel, für wen die Datei ist (Buchhaltung oder Warenwirtschaft) und die Vorlage. Wie du Vorlagen baust, steht unter [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md).

## Typische Fehler

- Du suchst eine neue Amazon-Bestellung, aber sie fehlt. Hole sie mit **Bestellungen von Amazon holen** und wähle einen passenden Zeitraum. Gibt es mehr als 2.000, meldet teleint „Es gibt noch mehr – bitte erneut holen.“ Hole dann noch einmal.
- Du siehst die Knöpfe zum Holen nicht. Sie sind nur für Inhaber da und nur, wenn ein passender Kanal verbunden ist.
- In der Spalte „In Odoo“ steht „noch nicht abgeglichen“. Drücke **In Odoo abgleichen**. Offene und stornierte Bestellungen bleiben beim Abgleich außen vor.
- Die Liste ist leer, obwohl du Bestellungen erwartest. Prüfe Reiter, Suche und die Filter Versand und Stand und setze sie zurück.

## Häufige Fragen

**Kann ich in der Liste etwas ändern?** Die Liste ist zum Lesen. Aktionen machst du auf der Bestellkarte.

**Was heißt „+x heute“?** Das sind die Bestellungen, die heute dazugekommen sind.

**Warum zeigt die Bestellung „offen“ statt eines Ergebnisses?** Es fehlt noch eine Angabe, zum Beispiel die Steuer, die Gebühren oder der Einkaufspreis. Die Karte nennt den Grund. teleint zeigt dann nie 0 €.

**Sehe ich Telefon und E-Mail des Kunden?** Nein. Die Lieferadresse zeigt nie Telefon oder E-Mail.

**Wo sehe ich Erstattungen?** Auf der Seite [Erstattungen](../bestellungen/erstattungen.md).

## So hilft dir die KI

Schreib in den Chat: „Welche Bestellungen haben noch keinen Auftrag in Odoo?“ Die KI liest die Bestellungen ohne Kundennamen und Adressen und nennt dir die betroffenen Nummern.

## Weiterlesen

- [Auftrag nach Odoo](../bestellungen/auftrag-nach-odoo.md)
- [Rechnung und Versand](../bestellungen/rechnung-und-versand.md)
- [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md)

---

[Auftrag nach Odoo](auftrag-nach-odoo.md) ›
