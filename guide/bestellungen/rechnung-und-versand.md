[Guide](../README.md) › [Bestellungen](README.md) › Rechnung und Versand

# Rechnung und Versand

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/bestellungen/rechnung-und-versand-dunkel.png"><img src="../bilder/bestellungen/rechnung-und-versand.png" alt="Bestellkarte mit dem Kasten „Versand & Rechnung“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Bestellkarte mit dem Kasten „Versand & Rechnung“ (erfundene Daten einer Beispielfirma)*

Auf der Bestellkarte gibt es den Kasten **Versand & Rechnung**. Dort erledigst du, was nach dem Auftrag kommt.

## Sendung bestätigen

1. Klicke auf **Sendung bestätigen**.
2. Trage die Sendungsnummer ein. Der Paketdienst ist vorbelegt. Bei „Other“ gibst du den Namen selbst ein.
3. Danach laufen die Schritte in Odoo, die du freigegeben hast: Einkauf bestätigen, Nummer in die Lieferung, Lieferung bestätigen.

Bei Etsy geht die Nummer auch an den Marktplatz. Das Fenster zeigt dir vorher, wohin sie geht. Bei TikTok und Etsy meldest du die Sendung mit **Sendung an TikTok, Etsy melden**. Du siehst erst eine Vorschau. Gesendet wird nur, wenn die Freigabe für den Kanal gesetzt ist.

Mit **Versand zurücksetzen** nimmst du den Schritt zurück.

Steht im Kasten „Wartet auf dich: Sendungsnummer eintragen“, ist der Schritt noch offen. Bei Dropship heißt es „Sendungsnummer vom Lieferanten eintragen“. Im Fenster steht auch, wohin die Nummer geht, zum Beispiel „geht an Odoo“. Geht sie an niemanden, steht dort „bleibt in Teleint – an niemanden gemeldet“.

Nach dem Klick auf **Bestätigen** bestätigt teleint in Odoo der Reihe nach die Lieferantenbestellung, trägt die Nummer ein und bestätigt die Lieferung. Du musst nichts weiter klicken. Steht es nicht sofort da, kommt es mit dem nächsten Abgleich. Der läuft alle 30 Minuten.

### Beispiel aus dem Alltag

Eine Beispielfirma versendet eine Bestellung selbst per DHL. Alle Angaben sind erfunden. Die Händlerin klappt die Karte auf, klickt **Sendung bestätigen** und trägt die Nummer 0012345 ein. Im Verlauf erscheinen nacheinander „Sendungsnummer eingetragen“, „Lieferung in Odoo bestätigt“ und „An Marktplatz gemeldet“. Danach steht die Bestellung auf „versendet“.

### Wenn etwas hakt

- Der Knopf für die Lieferung ist grau. Lies den Grund unter dem Knopf. Meist fehlt die Sendungsnummer oder der Schritt ist an der Odoo-Verbindung nicht freigegeben.
- Beim Melden steht „Melden fehlgeschlagen: …“ mit einem Grund. Behebe ihn und melde noch einmal.
- Bei Amazon braucht der Paketdienst „Other“ einen Namen mit höchstens 50 Zeichen. Trage den Namen ein oder wähle einen Amazon-Paketdienst.
- Fehlen Amazon-Daten zur Bestellung, hole die Bestellung neu.

## Sendungsnummer an Amazon

Bei Amazon legst du in den Einstellungen fest, wer die Nummer meldet: deine Warenwirtschaft („Über Odoo“) oder „Direkt von Teleint“. teleint warnt, wenn die Wahl nicht zum System passt. Bei FBA kommt die Nummer von selbst. Mit **An Amazon melden** meldest du sie von Hand.

## Paketdienste

Unter **Paketdienste für die Sendungsnummer** hakst du an, welche Paketdienste gelten. Nichts angehakt heißt alle. Dazu wählst du das passende Transportunternehmen in Odoo, einen Vorgabe-Paketdienst und die Vorgabe-Versandart für Inland und Ausland.

## Rechnung

Der Rechnungsweg heißt **Keine (Monatsstapel)** oder **Als Entwurf (einzeln je Bestellung)**.

- **Monatsstapel:** Der Marktplatz erstellt die Belege. teleint bucht sie mit den Steuerdokumenten im Monatsstapel. Das ist bei Amazon üblich.
- **Einzeln:** Du legst mit **Entwurf ablegen** den Entwurf an und siehst ihn mit **Entwurf ansehen, ändern, buchen**.

Zum automatischen Anlegen stehen drei Wahlen bereit: von Hand, Entwurf sobald die Sendungsnummer da ist, oder Entwurf sofort bei Eingang. Automatisch entstehen nur Entwürfe.

Bei TikTok und Etsy entscheidest du: „Teleint legt sie an“ oder „Warenwirtschaft erzeugt sie aus dem Auftrag“. Das gilt ab dem Speichern für neue Bestellungen.

## Versand über das Amazon-Lager (MCF)

Bei TikTok- und Etsy-Bestellungen kann das Amazon-Lager versenden. Dafür gibt es die Knöpfe **An FBA senden** und **Nicht an MCF**. Mit **Status aktualisieren** fragt teleint beim Amazon-Lager nach, ob das Paket unterwegs ist. Die Sendungsnummer kommt dann von Amazon. Hast du den Versand übersprungen, holt **Versand zurücksetzen** die Bestellung wieder nach „Zu tun“. Bei Amazon-Bestellungen und bei Dropship gibt es kein MCF.

## Bewertung

Bei versendeten Amazon-Bestellungen gibt es hier auch **Bewertung anfordern**. Mehr dazu unter [Bewertungen](../artikel/bewertungen.md).

Amazon erlaubt die Bitte nur je Bestellung einmal und nur 5 bis 30 Tage nach der Zustellung. Die Karte zeigt, ab wann und bis wann es geht. Ist es noch zu früh, steht dort, wann es frühestens möglich ist. Ist die Bewertung angefordert, steht dort das Datum.

## Häufige Fragen

**Bucht teleint Rechnungen automatisch?** Nein. Automatisch entstehen nur Entwürfe. Gebucht wird nie automatisch.

**Wann gilt der Rechnungsweg Einzeln?** Der Weg Einzeln ist die Vorgabe, außer bei Amazon. Dort ist der Monatsstapel die Vorgabe.

**Wirkt die automatische Sendungsbestätigung sofort?** Sie wirkt erst, wenn das Senden an den Marktplatz freigegeben ist.

**Was passiert bei einer falschen Sendungsnummer?** Mit **Versand zurücksetzen** nimmst du den Schritt zurück. Danach trägst du die richtige Nummer ein.

## So hilft dir die KI

Schreib in den Chat: „Trag für Bestellung 1234 die Sendungsnummer 0012345 bei DHL ein.“ Die KI legt eine Vorschau an. Beim Ausführen meldet teleint je nach Einstellung an Odoo und den Marktplatz.

## Weiterlesen

- [Auftrag nach Odoo](../bestellungen/auftrag-nach-odoo.md)
- [Versand und Lager](../versand/versand-und-lager.md)
- [Bewertungen](../artikel/bewertungen.md)

---

‹ [Auftrag nach Odoo](auftrag-nach-odoo.md) · [Erstattungen](erstattungen.md) ›
