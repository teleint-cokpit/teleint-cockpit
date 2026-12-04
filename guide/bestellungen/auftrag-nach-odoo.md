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

## Beispiel aus dem Alltag

Eine Beispielfirma verkauft auf TikTok und hat den Auftrags-Workflow auf „Als Entwurf / Angebot anlegen“ gestellt. Alle Angaben sind erfunden. Eine Bestellung über 59,90 € kommt herein. Die Händlerin klappt die Karte auf und klickt im Kasten **Auftrag & Lieferant** auf **Auftrag anlegen**. In Odoo steht jetzt ein Angebot mit Kunde, Lieferadresse und Artikeln. Es ist nichts gebucht. Nach der Prüfung klickt sie auf **Auftrag bestätigen**. Aus dem Angebot wird ein Auftrag. Im Verlauf der Karte steht jetzt „Auftrag in Odoo bestätigt“ mit der Auftragsnummer.

## Welche Einstellung passt zu dir

- Du willst erst einmal nur zusehen: Wähle **Nicht anlegen (Nur Abgleich)**. Es entsteht nichts in Odoo.
- Du willst jeden Auftrag selbst prüfen: Wähle **Als Entwurf / Angebot anlegen**. Das ist die Empfehlung.
- Du willst, dass Bestand und Lieferschein sofort entstehen: Wähle **Sofort bestätigen (Verkaufsauftrag)**.

## Der Kasten „Auftrag & Lieferant“ im Detail

Der Kasten zeigt die Nummer des Auftrags in Odoo. Bei Dropshipping oder gemischter Erfüllung zeigt er auch den Lieferanten und den Einkauf mit dem Stand Entwurf, bestellt oder geliefert. Lieferant und Einkauf sind Links nach Odoo, wenn teleint ihre Nummern beim Abgleich gelesen hat.

Die Knöpfe für Lieferantenbestellung und Lieferung können grau sein. Der Grund steht dann direkt darunter:

- „Erst die Sendungsnummer eintragen.“ Die Lieferung geht erst, wenn die Nummer da ist.
- „Noch keine Lieferantenbestellung in Odoo – sie kommt mit dem nächsten Abgleich.“ Warte kurz. Der Abgleich läuft alle 30 Minuten.
- „Mehrere Lieferantenbestellungen – bitte in Odoo bestätigen.“ Das erledigst du dann direkt in Odoo.
- „Kein eindeutiger Auftrag in Odoo.“ Es gibt keinen oder mehrere Aufträge zu der Bestellung.
- „Dieser Schritt ist in den Einstellungen nicht freigegeben.“ Schalte ihn an der Odoo-Verbindung frei. Ist das Schreiben ganz aus, steht dort „Schreiben an Odoo ist aus.“ mit dem Link **In den Einstellungen einschalten ›**.

Bei Dropship geht die Mail an den Lieferanten nach Minuten bis wenigen Stunden raus. Stimmt der Einkauf nicht, storniere ihn sofort in Odoo. Die Karte zeigt dazu einen Hinweis mit dem Link **Einkauf in Odoo öffnen ›**.

## Stand und Fehler

Der Verlauf der Karte zeigt die Stufen: Von Marktplatz geholt, Auftrag in Odoo, Einkauf oder Lager, Sendungsnummer, An Marktplatz gemeldet. In der Liste findest du offene Fälle mit dem Stand „Auftrag fehlt“.

Schlägt ein Schritt fehl, steht der letzte Grund unter dem Knopf. Du siehst, ob es von Hand oder automatisch passierte, und wann. Fehlt das Transportunternehmen, führt ein Link zu den Einstellungen des Kanals. Dort wählst du es, dann drückst du „Lieferung bestätigen“. Liegt der Fehler in Odoo, behebst du ihn dort und drückst danach noch einmal.

Der Hinweis „Nächster Versuch von selbst: morgen“ erscheint nur beim Einkauf mit Automatik. Die Lieferung läuft nur per Knopf.

Bei Amazon kann auf der Karte auch **Nummer in Odoo eintragen** stehen. Das gilt nur, wenn die Nummer von Amazon kommt und das Schreiben erlaubt ist. Steht in Odoo schon eine andere Nummer, überschreibt teleint sie nicht. Gibt es mehrere Lieferungen oder noch keine, bekommst du dazu einen Hinweis. Bei Dropship legt Odoo die Lieferung erst an, wenn die Lieferantenbestellung bestätigt ist.

## Typische Fehler

- Du hast „Nicht anlegen“ gewählt und wunderst dich, dass kein Auftrag entsteht. Ändere die Karte im Abschnitt „Bestellungen in Odoo anlegen (Auftrags-Workflow)“.
- Du suchst bei einer Amazon-Bestellung den Knopf **Auftrag anlegen**. Bei Amazon legt teleint keine Aufträge an. Mit **Auftrag holen** holst du den Auftrag, den Odoo selbst gemacht hat.
- Auftrag holen meldet „Kein Auftrag in der Warenwirtschaft gefunden.“ Prüfe, ob in Odoo ein Auftrag mit der Bestellnummer existiert, und hole ihn danach erneut.
- Ein Knopf bleibt grau. Lies den Grund darunter.

## Häufige Fragen

**Legt teleint doppelte Aufträge an?** Gibt es schon einen Auftrag mit der Bestellnummer, verknüpft teleint ihn nur.

**Wird bei „Als Entwurf“ etwas gebucht?** Nein. Der Auftrag steht als Entwurf in Odoo.

**Was ändert sich, wenn der Auftrag schon eine Rechnung hat?** Dann ändert teleint Steuerposition und Steuer nicht mehr, nur noch das Erlöskonto für die Buchung. Das Gleiche gilt, wenn der Auftrag in Odoo nicht bestätigt ist oder „Steuerposition am Auftrag richtigstellen“ an der Verbindung nicht erlaubt ist.

**Ändert das Erlöskonto etwas am Artikel in Odoo?** Nein. teleint merkt sich das Konto am Auftrag und setzt es auf die Rechnung. Am Artikel ändert sich nichts.

**Wo sehe ich den Stand des Auftrags in Odoo?** Im Kasten steht „Stand in Odoo“ mit den Werten gesperrt, Angebot, Angebot gesendet, bestätigt, abgerechnet oder storniert.

## So hilft dir die KI

Schreib in den Chat: „Leg für die TikTok-Bestellung 1234 einen Auftrag in Odoo an.“ Die KI legt nur eine Vorschau mit Nummer ab. Den Auftrag erzeugst du selbst per Klick.

## Weiterlesen

- [Rechnung und Versand](../bestellungen/rechnung-und-versand.md)
- [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md)
- [Änderungen: Vorschau und Ja](../ki/aenderungen.md)

---

‹ [Liste und Filter](liste-und-filter.md) · [Rechnung und Versand](rechnung-und-versand.md) ›
