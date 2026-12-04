[Guide](../README.md) › [Einstellungen](README.md) › Abo

# Abo

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/einstellungen/abo-dunkel.png"><img src="../bilder/einstellungen/abo.png" alt="Menü „Abo“ mit Basispaketen und Zusatzpaketen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Abo“ mit Basispaketen und Zusatzpaketen (erfundene Daten einer Beispielfirma)*

Das **Abo** steht ganz unten im Menü. Alle Funktionen sind in jedem Paket enthalten, ab 9,90 € netto im Monat. Zahlen und Kündigen darf nur der Inhaber.

## Was in jedem Paket steckt

In jedem Paket sind enthalten:

- Amazon, TikTok Shop und Etsy verbinden, dazu Angebote für eBay
- Bestellungen, Versand und Sendungsnummern an einem Ort
- Aufträge und Buchhaltung nach Odoo oder als Datei
- Artikel, Preise und Bestand pflegen
- Cockpit mit dem Ergebnis je Land und Artikel
- Eigene KI verbinden, zum Beispiel Claude oder ChatGPT

Die Pakete unterscheiden sich nur in den Mengen: Bestellungen, Artikel, KI-Anfragen und Rechnungen.

## Dein Paket

Oben siehst du den Stand: Demo, Test bis <Datum>, gebucht oder Gekündigt zum <Datum>. Dazu zeigt der Verbrauch „x von y“ Bestellungen, Rechnungen, Artikeln und KI-Anfragen im Monat. Die Demo läuft ohne Karte und ohne Zeitgrenze, bis 300 Bestellungen und 300 Artikel. Ohne Buchung wird nichts abgebucht.

## Pakete wählen

- **Basispakete:** monatlich, mit Preis netto und brutto, Bestellungen, Artikeln, KI-Anfragen und Rechnungen. **Wählen** gilt sofort, **Ab nächstem Monat** später. **Mehr anzeigen** klappt Details auf. **Paketauswahl zurücksetzen** nimmt die Wahl zurück.
- **Zusatzpakete:** Artikel +n sind ein Monatsabo, das du auf 0 stellst, um es zu beenden. Bestellungen +n, KI-Anfragen +n und Rechnungen +n gelten einmalig für den laufenden Kalendermonat. Die Anzahl stellst du mit Plus und Minus ein.
- **Automatisch nachkaufen:** teleint kauft ein Bestellpaket nach, wenn weniger als n Bestellungen übrig sind. Der Schalter ist ein oder aus.

Die Live-Auswahl zeigt Basispaket, Zusatzpakete, Summe netto und inkl. USt.

### Was die Zusatzpakete tun

- Artikel +n erhöht das Artikelkontingent. Es wirkt auf Artikelübersicht, Bestand und Zuordnung.
- Bestellungen +n und Rechnungen +n ergänzen das gewählte Basispaket ohne Tarifwechsel. Die Rechnungen zählen Eingang und Ausgang.
- KI-Anfragen +n sind für intensive Fragen, Auswertungen und Bearbeitung durch die KI.

Über **Bestellungen dazukaufen** und **Rechnungen dazukaufen** gibst du eine Anzahl ein. Der Kauf gilt einmalig und nur im laufenden Monat. Er wird dann einmal abgebucht.

## Buchen

1. Klicke auf **Auswahl buchen** oder **Jetzt buchen**.
2. Prüfe die Zusammenfassung und trage die Rechnungsdaten ein: Name, Straße, PLZ, Ort, Land und UID-Nummer.
3. Bestätige mit **Zahlungspflichtig buchen**. Die Karte gibst du nur bei Stripe ein. teleint speichert nur Kartenmarke und die letzten 4 Ziffern.

Beim Wechsel nach oben gilt das neue Paket sofort. Du zahlst die Differenz. Beim Wechsel nach unten gilt es ab dem nächsten Monat.

### Wenn die Buchung nicht klappt

- „Bitte Land in „Firma“ und Zahlungsart hinterlegen.“: Trag erst das Land unter Firma ein und hinterlege eine Zahlungsart.
- „Das Land der Firma und das Land der Karte sind verschieden.“: Prüfe beides. Widersprüchliche Angaben sperren den Verkauf.
- „Für dieses Land ist eine Steuernummer nötig.“: Trag die UID-Nummer unter Firma ein.
- „Die UID konnte gerade nicht geprüft werden. Bitte später erneut.“: Versuche es später noch einmal.
- „Die Zahlung hat nicht geklappt. Bitte Zahlungsart prüfen.“: Prüfe die hinterlegte Zahlungsart.

## Zahlung und Rechnungen

Mit **Zahlungsart hinterlegen** oder **Zahlungsart ändern** wählst du Karte, Apple oder Google Pay oder SEPA über Stripe. Bei einer offenen Rechnung steht **Jetzt zahlen** bereit. Die Tabelle der Rechnungen zeigt Nummer, Zeitraum, Betrag und Stand mit PDF-Download. Stornos stehen als „Storno zu <Nr>“ darin. Die Rechnungsdaten ändert du unter [Firma](../einstellungen/firma.md).

## Die Steuer auf dem Abo

Österreich zahlt 20 %. EU mit UID ist Reverse Charge. EU ohne UID zahlt den OSS-Satz des Käuferlandes. Ein Drittland zahlt ohne USt. Widersprüchliche Angaben sperren den Verkauf. teleint schätzt nie.

## Abbuchung und Kontingente

Abgebucht wird täglich der fällige Monat. Schlägt die Zahlung fehl, versucht teleint es höchstens alle 20 Stunden. Nach 14 Tagen gilt das Abo als gescheitert, dann wird nichts mehr geladen oder übertragen. Nach der Zahlung holt teleint zwei Tage nach. Über der Bestellmenge sperrt teleint nur Neues, nämlich Auftrag in Odoo und Versand. Ein Artikel mit allen Zuordnungen zählt als 1. Ab 90 % kommt eine Meldung.

### Typische Meldungen bei einer Sperre

- „Menge des Abos erreicht“: Weitere Bestellungen werden in diesem Monat nicht nach Odoo und nicht an Amazon übertragen. Sie bleiben offen. Kaufe Bestellungen dazu oder wähle ein größeres Paket.
- „Testzeit zu Ende“: Es wird nichts mehr geladen, übertragen oder exportiert. Nach der Buchung holt teleint alles seit dem Stopp nach.
- „Zahlung gescheitert“: Es wird nichts mehr geladen, übertragen oder exportiert. Nach der Zahlung holt teleint alles seit dem Stopp nach.
- „KI-Anfragen des Abos aufgebraucht“: Die Anfragen des Monats sind verbraucht. Du kannst sie dazukaufen.

## Ein Beispiel aus dem Alltag

Beispiel mit erfundenen Zahlen: Du startest mit der Demo und hast nach drei Wochen 270 Bestellungen. Das sind 90 % der Demo-Grenze von 300, also kommt eine Meldung. Du wählst ein Basispaket und klickst auf **Auswahl buchen**. Du trägst deine Rechnungsdaten und die UID-Nummer ein, hinterlegst die Karte bei Stripe und bestätigst mit **Zahlungspflichtig buchen**. In einem starken Monat brauchst du 100 Bestellungen mehr. Dafür kaufst du über **Bestellungen dazukaufen** ein Zusatzpaket. Es gilt nur für diesen Kalendermonat.

## KI-Fair-Use

Für die KI gibt es keine feste Grenze. Sie ist für normale Arbeit gedacht. Dauerabfragen durch Programme, Massenabzug und die Weitergabe des Zugangs sind nicht fair. Dann meldet sich teleint bei dir und kann die KI begrenzen. Bestellungen und Übertragung laufen weiter, Zusatzkosten gibt es nicht.

## Kündigen und Löschen

- **Abo kündigen:** läuft bis zum Ende des bezahlten Monats. Danach lädt, überträgt und exportiert teleint nichts mehr. Mit **Kündigung zurücknehmen** machst du es rückgängig.
- **Verbindungen trennen:** löscht die Zugangsdaten aller Marktplätze und von Odoo. Einstellungen und Daten bleiben. Bereits übertragene Bestellungen, Artikel und Belege bleiben erhalten. Danach kannst du neu verbinden.
- **Konto löschen:** löscht Firma, Benutzer und Zugangsdaten. Belege bleiben wegen der Aufbewahrungspflicht. Du bestätigst, indem du den Firmennamen eintippst. Das kann nicht rückgängig gemacht werden.

## Häufige Fragen

Wird etwas abgebucht, wenn ich nur die Demo nutze?
Nein. Ohne Buchung wird nichts abgebucht.

Wann gilt ein neues Paket?
Beim Wechsel nach oben sofort, und du zahlst die Differenz. Beim Wechsel nach unten ab dem nächsten Monat.

Speichert teleint meine Kartendaten?
Nein. Die Kartendaten gibst du nur bei Stripe ein. teleint speichert Kartenmarke und die letzten 4 Ziffern.

Gehen meine Daten verloren, wenn ich die Verbindungen trenne?
Nein. Es werden nur die Zugangsdaten gelöscht. Einstellungen, Bestellungen, Artikel und Belege bleiben.

Wo ändere ich meine Rechnungsanschrift?
Unter [Firma](../einstellungen/firma.md). Dort steht die Anschrift, die auch für dein Abo gilt.

## So hilft dir die KI

Schreib in den Chat: „Wie viele Bestellungen sind in diesem Monat noch frei?“ Die KI zeigt dir den Verbrauch. Der KI-Zugang bleibt gesperrt, solange das Abo nicht bezahlt ist.

## Weiterlesen

- [Firma](../einstellungen/firma.md)
- [Benachrichtigungen](../einstellungen/benachrichtigungen.md)
- [KI-Rechte](../ki/rechte.md)

---

‹ [Spaltenvorlagen](spaltenvorlagen.md) · [Support](support.md) ›
