[Guide](../README.md) › [Versand & Lager](README.md) › Versand und Lager

# Versand und Lager

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/versand/versand-und-lager-dunkel.png"><img src="../bilder/versand/versand-und-lager.png" alt="Menü „Versand & Lager“ mit Statusband, Kennzahlen und Preistabelle (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Versand & Lager“ mit Statusband, Kennzahlen und Preistabelle (erfundene Daten einer Beispielfirma)*

Der Untertitel der Seite lautet: „Was ein Paket wirklich kostet und was auf Lager liegt. Das fließt in Profit, Marge und jede Bestellkarte.“ Alle Preise dienen nur der Berechnung. Es wird nichts an Amazon, Odoo oder den Lieferanten gesendet. Das Lager liest teleint nur. Den Bereich kann der Inhaber je Benutzer sperren. Dann verschwindet er aus dem Menü.

## Der Kopf

Das Statusband zeigt „● Odoo verbunden“ mit dem Modus AUS, ENTWURF oder SCHARF. Darunter stehen vier Kennzahlen: Pakete der letzten 30 Tage (aufgeteilt in FBA, Eigen und Dropship), Ø Versandkosten je Paket, Fehlende Tarife und der Odoo-Lagerwert. Das Warnband „n Preise fehlen“ führt mit **Jetzt eintragen ›** zu den Lücken. Bestellungen dorthin zeigen „Versand fehlt“, und der Profit zählt sie nicht mit. Sind alle Preise da, steht bei den fehlenden Tarifen „Alle Tarife aktiv“.

## Reiter „Versand“

Die Farben zeigen das Lager: Amber ist Amazon FBA, Grün ist dein Odoo-Lager, Violett ist ein Dropship-Lieferant. Du kannst nach Artikel, SKU oder Land suchen und nur fehlende Preise anzeigen. Mit **Alle ausklappen** und **Alle einklappen** behältst du den Überblick.

- **FBA (Amazon-Lager):** Je Artikel und Land siehst du „Laut Bericht“, also die FBA-Gebühr der neuesten Abrechnung, und deinen „Eigenen Preis“. Die Spalte „Gilt“ sagt, was zählt. Die echte Abrechnung geht immer vor. Eine neue Abrechnung aktualisiert „Laut Bericht“ von selbst. Dein „Eigener Preis“ bleibt, bis du ihn löschst.
- **Eigenversand (unser Lager):** Preis netto je Paket nach Paketdienst, Land und „Bis Gewicht“. Das Gewicht der Bestellung ist das Odoo-Gewicht mal die Menge. Die Paketdienste kommen aus Odoo. Mit **+ Preis hinzufügen** ergänzt du Zeilen. Land leer gilt für die übrigen Länder.
- **Dropshipping je Lieferant:** Preis je Paket nach Land und Gewicht. Die Spalte „Laut Rechnung“ stammt aus den Lieferantenrechnungen, daneben steht dein „Eigener Preis“. Mit **+ Lieferant**, **+ Land hinzufügen** und **Speichern** pflegst du ihn. Fehlende Länder sind farblich hervorgehoben.
- **Amazon-Versandvorlagen:** **Von Amazon holen** liest die Vorlagen je Land. Du trägst „Deine Kosten je Bestellung“ ein.

### Eine neue Preiszeile anlegen

Eine neue Zeile braucht Paketdienst oder Lieferant, Land, „Bis kg“ und „Preis netto“. Dann klickst du auf **Anlegen**. Das Land schreibst du mit zwei Buchstaben, zum Beispiel DE, oder lässt es leer für die übrigen Länder. Diese Meldungen können kommen:

- „Name fehlt.“, „Gewicht fehlt.“ oder „Preis fehlt.“: Fülle das Feld aus.
- „Land: zwei Buchstaben, z. B. DE, oder leer.“: Korrigiere das Länderkürzel.
- „Diese Gewichtsstufe gibt es schon.“: Für diese Kombination gibt es schon eine Zeile. Ändere sie dort.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/versand/versand-und-lager-2-dunkel.png"><img src="../bilder/versand/versand-und-lager-2.png" alt="FBA (Amazon-Lager) und eigener Versand aus dem Odoo-Lager, je mit Ländern und Preisen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*FBA (Amazon-Lager) und eigener Versand aus dem Odoo-Lager, je mit Ländern und Preisen (erfundene Daten einer Beispielfirma)*

### Ein Beispiel für den Eigenversand

Beispiel mit erfundenen Zahlen: Du versendest Teebeutel aus deinem Lager mit einem Paketdienst aus Odoo. Ein Paket bis 2 kg nach Deutschland kostet dich 4,90 € netto. Du legst eine Zeile an: Paketdienst, Land DE, Bis kg 2, Preis netto 4,90. Verschickst du auch schwerere Pakete, legst du eine weitere Zeile mit höherem „Bis Gewicht“ an, etwa bis 5 kg für 7,20 €. Für alle anderen Länder legst du eine Zeile ohne Land an. Danach rechnet das Cockpit die Versandkosten dieser Bestellungen.

## Reiter „Lager“

Der Reiter ist nur zum Lesen. Der Bestand ändert sich in Odoo oder bei Amazon. Er zeigt Lagerwert (Odoo EK), Odoo-Lager, Amazon FBA und Kurze Reichweite. Die Tabelle hat Odoo-Lager, FBA, Verkauf 30 T., Reichweite, EK, Lagerwert und einen Hinweis wie „EK fehlt“ oder „Nachbestellen“. Die Reichweite ist der Bestand geteilt durch den Verkauf je Tag der letzten 30 Tage. Artikel ohne EK zählen beim Lagerwert nicht mit. Mit dem Filter „nur EK fehlt / kurze Reichweite“ siehst du schnell, wo etwas zu tun ist.

Dazu kommen Kacheln für dein Odoo-Lager, das Amazon-FBA-Netzwerk und jeden Dropship-Lieferanten. Beim eigenen Lager siehst du Physisch, Reserviert und Frei verfügbar. Bei FBA stehen Verkaufbar (EU), Zulauf und die Lagergebühr je Monat. Amazon nennt die Lagergebühr in der Abrechnung nur gesamt, nicht je Artikel. Dropship-Artikel haben kein eigenes Lager. **↻ Odoo-Bestand jetzt abgleichen** liest Bestand und Lieferarten aus Odoo.

Beispiel mit erfundenen Zahlen: Von einem Artikel liegen 60 Stück im Lager, und du verkaufst im Schnitt 3 pro Tag. Die Reichweite liegt dann bei 20 Tagen. Steht bei einem Artikel „Nachbestellen“, wird der Bestand knapp.

## Reiter „Marktplatz-Versandprofile“

Hier stehen die **Etsy Versandprofile** und die **Amazon Versandvorlagen**. Bei Amazon siehst du nur an, welche Vorlage gilt. Die Preise einer Vorlage lassen sich über die Schnittstelle nicht ändern. Das geht in Seller Central über **In Seller Central ändern** (Einstellungen › Versandeinstellungen). FBA-Angebote nutzen keine Vorlage. Wie du Etsy-Profile sendest, steht unter [Etsy](../marktplaetze/etsy.md). Das Senden zu Etsy bleibt gesperrt, bis du es in den Etsy-Einstellungen freigibst.

Ändern darfst du die Preise, wenn du Schreibrecht im Bereich Versand hast.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/versand/versand-und-lager-3-dunkel.png"><img src="../bilder/versand/versand-und-lager-3.png" alt="Dropshipping je Lieferant und die Amazon-Versandvorlagen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Dropshipping je Lieferant und die Amazon-Versandvorlagen (erfundene Daten einer Beispielfirma)*

## Von wo versendet wird

Auf der Seite **Artikel** steht je Artikel und Land die Spalte „Versand aus“. Du wählst dort FBA, Dropshipping oder Eigenes Lager oder lässt die Vorgabe gelten. Ohne Wahl gilt die Vorgabe. Jede Änderung steht im Protokoll. Wählst du „Eigenes Lager“ oder Dropshipping, geht die Bestellung nicht über Amazon (MCF). Mehr zu den Artikeln steht im Artikel [Artikel-Übersicht](../artikel/uebersicht.md).

## Häufige Fragen

Warum zeigt eine Bestellung „Versand fehlt“?
Für Paketdienst oder Lieferant, Land und Gewicht fehlt ein Preis. Der Profit zählt die Bestellung dann nicht mit. Über **Jetzt eintragen ›** kommst du zur Lücke.

Was gilt, wenn „Laut Bericht“ und „Eigener Preis“ verschieden sind?
Die Spalte „Gilt“ zeigt es dir. Die echte Abrechnung einer Bestellung geht aber immer vor.

Kann ich den Bestand hier ändern?
Nein. Der Reiter „Lager“ ist nur zum Lesen. Der Bestand ändert sich in Odoo oder bei Amazon.

Werden meine Versandpreise irgendwohin gesendet?
Nein. Sie dienen nur der Berechnung von Versandkosten, Profit und Marge.

## So hilft dir die KI

Schreib in den Chat: „Wo verliere ich beim Versand Geld?“ Die KI rechnet Eigenversand und Dropshipping je Land und Gewichtsstufe durch: was der Kunde zahlt, was es kostet und was übrig bleibt. Neue Versandsätze legt sie als Vorschau an.

## Weiterlesen

- [Der Wasserfall](../cockpit/wasserfall.md)
- [Amazon](../marktplaetze/amazon.md)
- [Etsy](../marktplaetze/etsy.md)
- [Artikel-Übersicht](../artikel/uebersicht.md)

---


