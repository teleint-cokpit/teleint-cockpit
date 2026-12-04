[Guide](../README.md) › [Buchhaltung](README.md) › Amazon FBA in Odoo einrichten

# Amazon FBA in Odoo einrichten

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/amazon-fba-odoo-einrichten-dunkel.png"><img src="../bilder/buchhaltung/amazon-fba-odoo-einrichten.png" alt="„Zuordnung Buchhaltung – Odoo“ mit Konten und Steuern je Fall (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*„Zuordnung Buchhaltung – Odoo“ mit Konten und Steuern je Fall (erfundene Daten einer Beispielfirma)*

Wir kennen das Gefühl. Als wir unser eigenes Familiengeschäft auf Amazon FBA umgestellt haben, saßen wir zwei Wochen lang abends am Küchentisch und haben die richtige Einstellung in Odoo gesucht. Unser Odoo-Partner wusste es nicht, und auch die KI aus dem Internet konnte nur raten. Diese zwei Wochen wollen wir dir ersparen. Darum steht hier alles so, wie wir es heute selbst machen, Schritt für Schritt und in Ruhe.

**Kurz gesagt:** Für Amazon FBA brauchst du in Odoo sieben Dinge: das verbundene Amazon-Konto, ein eigenes FBA-Lager, die Zuordnung der Amazon-Angebote zu deinen Artikeln, Steuerpositionen für jedes Land, in dem Ware lagert oder hingeht, passende Erlöskonten, Konten für die Amazon-Gebühren und ein Zahlungsjournal für die Auszahlungen. Drei davon machst du selbst in Odoo. Den Rest prüft die KI in teleint und legt Fehlendes als Vorschlag an. Du bestätigst nur.

Die Beispiele gehen von einem Händler mit Sitz in Österreich aus, dessen Ware in einem Amazon-Lager in Deutschland liegt, so wie bei uns. Für andere Länder gilt derselbe Aufbau. Nimm dir einen Kaffee, die Einrichtung machst du nur einmal.

## Warum FBA in Odoo mehr braucht als ein Amazon-Konto

Bei FBA liegt deine Ware in einem Lager von Amazon, oft in einem anderen Land. Das ändert die Umsatzsteuer:

- Ein Verkauf aus dem deutschen Lager an einen Kunden in Deutschland ist ein deutscher Inlandsumsatz, kein OSS-Fall.
- Ein Verkauf aus dem deutschen Lager an einen Privatkunden in Frankreich ist OSS Frankreich.
- Ein Verkauf aus dem deutschen Lager an eine Firma mit UID in Italien ist eine steuerfreie EU-Lieferung aus Deutschland. Sie gehört in die deutschen Meldungen, nicht in die österreichischen.

Odoo wählt die Steuerposition nach dem Land des Kunden. Aus welchem Lager Amazon geliefert hat, weiß Odoo an dieser Stelle nicht. Genau dort entstehen die meisten Fehler, und genau dort hilft teleint: Es liest den Umsatzsteuerbericht von Amazon, in dem Abgangsland und Lieferland je Bestellung stehen, und vergleicht ihn mit dem Auftrag in Odoo.

## Schritt 1: Amazon-Konto in Odoo verbinden (machst du)

In Odoo unter **Verkauf › Konfiguration › Einstellungen › Konnektoren** schaltest du **Amazon Sync** ein. Danach legst du unter **Verkauf › Konfiguration › Amazon-Konten** dein Konto an, meldest dich bei Amazon an und wählst die Marktplätze.

Am Amazon-Konto stellst du ein:

- **Verkaufsteam**, zum Beispiel „Amazon“. Darüber findest du die Aufträge später wieder.
- **Lagerort** für FBA, zum Beispiel „AMZ/Bestand“ (kommt aus Schritt 2).

Odoo holt FBA-Bestellungen erst, wenn Amazon sie versendet hat. Je Bestellung entstehen Auftrag und Kunde. Eine Lieferung legt Odoo bei FBA nicht an, nur die Lagerbewegung.

So macht es die KI für dich: Dieser Schritt bleibt bei dir, weil er deine Anmeldung bei Amazon braucht. Frag danach: „Ist mein Amazon-Konto in Odoo richtig verbunden?“ Die KI liest in Odoo dein Amazon-Konto (Verkaufsteam, Lagerort, letzter Abruf) und sagt dir, was fehlt.

## Schritt 2: Eigenes Lager für FBA anlegen (machst du)

Lege unter **Lager › Konfiguration › Lagerhäuser** ein zweites Lagerhaus an, zum Beispiel „AMAZON FBA“ mit dem Kürzel „AMZ“. Als Adresse trägst du ein Amazon-Lager im Lagerland ein. Das Land dieser Adresse ist wichtig: Daran erkennt teleint das Abgangsland.

Ware, die du an Amazon schickst, buchst du als Umlagerung von deinem Lager ins FBA-Lager. So stimmt der Bestand in beiden Lagern.

Zwei Dinge, die oft übersehen werden:

- Für ein Lager im Ausland brauchst du eine Umsatzsteuer-Nummer dieses Landes.
- Das Verbringen deiner eigenen Ware ins Auslandslager ist selbst ein meldepflichtiger Vorgang. teleint bucht Warenbewegungen nicht. Diese Meldung machst du oder dein Steuerberater.

So macht es die KI für dich: Das Lagerhaus legst du selbst an. Die KI liest danach in Odoo deine Lager, das Land an der Lageradresse und den Bestand je Lager. Frag: „Stimmt mein FBA-Bestand in Odoo mit Amazon überein?“

## Schritt 3: Amazon-Angebote den Artikeln zuordnen

Odoo ordnet jede Amazon-SKU einem Artikel zu. Kennt Odoo die SKU nicht, landet die Zeile auf einem Platzhalter-Artikel, und Konto und Steuer stimmen nicht mehr. Prüfe die Liste unter **Verkauf › Konfiguration › Amazon-Angebote**.

Am Artikel selbst zählen zwei Felder: die Verkaufssteuer deines Sitzlandes und das Ertragskonto für den Inlandsumsatz. Alles andere tauscht später die Steuerposition.

So macht es die KI für dich: Sie findet Rechnungszeilen ohne Artikel und Artikel mit falschem Ertragskonto. Das Ertragskonto am Artikel stellt sie auf Wunsch um. Du siehst vorher eine Vorschau mit Nummer, ausgeführt wird erst nach deinem Ja.

## Schritt 4: Steuerpositionen je Fall

Das ist der wichtigste Teil. Du brauchst in Odoo unter **Buchhaltung › Konfiguration › Steuerpositionen** je Fall eine Position:

| Fall | Steuerposition | Steuer |
|---|---|---|
| Eigenes Lager → Kunde im Sitzland | Inland | Sätze des Sitzlandes |
| Eigenes Lager oder FBA-Lager → Privatkunde in anderem EU-Land | OSS je Lieferland | Satz des Lieferlandes |
| Eigenes Lager → Firma mit UID in anderem EU-Land | EU-Lieferung | 0 % |
| FBA-Lager → Kunde im Lagerland | Inland des Lagerlandes | Sätze des Lagerlandes |
| FBA-Lager → Firma mit UID in anderem EU-Land | steuerfreie EU-Lieferung des Lagerlandes | 0 % des Lagerlandes |
| Lieferung in ein Drittland | Ausfuhr | 0 % |

So legst du sie an:

1. **OSS:** In den Einstellungen der Buchhaltung schaltest du den EU-Fernverkauf (OSS) ein. Odoo legt dann je EU-Land eine Position mit den Steuersätzen an.
2. **Inland des Lagerlandes:** Eine eigene Position mit dem Lagerland und deiner dortigen Steuernummer im Feld für die ausländische Steuer-ID. Die Steuern dieses Landes müssen in Odoo vorhanden sein.
3. **Steuerfreie EU-Lieferung des Lagerlandes:** Eine weitere Position mit einer 0-%-Steuer, die zu den Kennzahlen des Lagerlandes gehört. Die allgemeine Position für EU-Lieferungen aus dem Sitzland passt hier nicht.

An jeder Position stehen zwei Zuordnungen: welche Steuer die Steuer des Artikels ersetzt und welches Konto das Ertragskonto des Artikels ersetzt. Fehlt die Steuerzuordnung, rechnet Odoo mit dem Satz des Sitzlandes weiter.

So macht es die KI für dich: Sie liest alle Steuerpositionen mit Land, Steuernummer und beiden Zuordnungen und sagt dir je Fall der Tabelle, ob er abgedeckt ist. Fehlt eine Position, eine 0-%-Steuer, eine Steuerzuordnung oder eine Kontenzuordnung, legt sie einen Vorschlag an. Eine neue Steuer entsteht dabei als Kopie einer vorhandenen, damit Kennzahlen und Konten stimmen. Gelöscht wird nie. Die Steuernummer des Lagerlandes kommt von dir.

## Schritt 5: Erlöskonten

Die Meldung je Land kommt aus der Steuer, nicht aus dem Konto. Du brauchst also nicht für jedes Land ein eigenes Konto. Sinnvoll sind getrennte Konten für:

- Inlandsumsatz, je Steuersatz
- OSS-Umsatz, ermäßigter und normaler Satz
- Umsatz im Lagerland, je Steuersatz
- steuerfreie EU-Lieferungen aus dem Sitzland
- steuerfreie EU-Lieferungen aus dem Lagerland
- Ausfuhr
- Versanderlöse

Jedes dieser Konten trägst du an der passenden Steuerposition als Ersatzkonto ein.

So macht es die KI für dich: Sie schaut zuerst, welche Konten es gibt und wie du bisher gebucht hast. Fehlt ein Konto, schlägt sie Nummer und Namen passend zu deinem Kontenplan vor und trägt die Kontenzuordnung an der Steuerposition gleich mit ein. Gibt es mehr als eine richtige Lösung, fragt sie dich einmal und nicht bei jeder Bestellung neu.

## Schritt 6: Amazon-Gebühren und Gebührenbelege

Amazon zieht Provision, FBA-Versand, Lagergebühr, Werbung und das Händler-Abo von der Auszahlung ab. Dafür brauchst du Aufwandskonten und Amazon als Lieferanten. Die Rechnungen der Amazon-Gesellschaft in Luxemburg sind Leistungen aus dem EU-Ausland: Du buchst sie mit der Steuer für Reverse Charge.

So macht es die KI für dich: Sie zeigt alle Gebührenarten ohne Konto und schlägt je Art ein Konto vor. Die Gebührenbelege des Monats liest sie aus dem Steuerbericht und legt sie in Odoo als Lieferantenrechnung oder Gutschrift an.

## Schritt 7: Zahlungsjournal für die Auszahlungen (machst du)

Lege unter **Buchhaltung › Konfiguration › Journale** ein Bank-Journal „Amazon Zahlungen“ mit eigenem Zwischenkonto an. Darüber läuft die Abrechnung: Kundenzahlungen hinein, Gebühren und Erstattungen heraus, der Rest ist die Auszahlung auf dein Bankkonto. Steht das Zwischenkonto nach der Auszahlung auf null, ist die Abrechnung vollständig.

So macht es die KI für dich: Das Journal legst du einmal an. Jede Abrechnung rechnet die KI nach, bis die Summe die Auszahlung ergibt, und bereitet die Buchung vor.

## Jeden Monat: von der Bestellung bis zur Auszahlung

Ist alles eingerichtet, sagst du im Chat: „Mach die Amazon-Abrechnungen für Oktober fertig.“ Die KI geht so vor:

1. Sie lädt den Stand aus Odoo neu und prüft die Einrichtung.
2. Sie vergleicht jede Bestellung mit dem Steuerbericht von Amazon: Land, Satz, UID, Betrag.
3. Stimmt die Steuerposition nicht zum Lager, bereitet sie die Korrektur am Auftrag vor.
4. Sie legt fehlende Rechnungen und Gutschriften an. Eine Gutschrift geht erst, wenn die Rechnung gebucht ist.
5. Sie legt die Gebührenbelege an.
6. Zuletzt kommt die Auszahlung je Abrechnung.

Bei jedem Schritt siehst du zuerst eine Vorschau. Je nach Stufe, die du der KI gibst, legt sie nur Vorschläge ab, erstellt Entwürfe oder bucht nach deinem „buchen“ selbst. In einen gesperrten Zeitraum bucht sie nie.

Wenn das einmal läuft, ist die Monatsabrechnung keine Woche Arbeit mehr. Bei uns dauert sie heute rund eine Viertelstunde, und der Rest des Abends gehört der Familie.

## Die häufigsten Fehler

- **Verkauf aus dem Auslandslager als OSS gebucht.** Kunde und Lager liegen im selben Land: Das ist Inland dieses Landes.
- **EU-Lieferung aus dem FBA-Lager auf der Position des Sitzlandes.** Sie gehört zum Lagerland.
- **Steuerposition ohne Steuerzuordnung.** Die Rechnung trägt dann den Satz des Sitzlandes.
- **Falsches Ertragskonto am Artikel.** Dann greift die Kontenzuordnung der Steuerposition nicht.
- **Zeile ohne Artikel.** Die Amazon-SKU ist keinem Artikel zugeordnet.
- **Verbringen ins Auslandslager nicht gemeldet.**

## Häufige Fragen

**Brauche ich für Amazon FBA ein eigenes Lager in Odoo?**
Ja. Nur mit einem eigenen Lagerhaus samt Adresse im Lagerland lassen sich Bestand und Abgangsland sauber trennen.

**Ist ein FBA-Verkauf aus Deutschland an einen deutschen Kunden ein OSS-Umsatz?**
Nein. Ware und Kunde sind im selben Land. Es ist ein deutscher Inlandsumsatz mit deutscher Umsatzsteuer und gehört in die deutsche Voranmeldung.

**Brauche ich je OSS-Land ein eigenes Erlöskonto?**
Nein. Die OSS-Meldung je Land ergibt sich aus der Steuer. Zwei Konten, ermäßigt und normal, reichen.

**Kann die teleint-KI Odoo für FBA komplett einrichten?**
Sie prüft die ganze Einrichtung und legt Konten, Steuerpositionen, Steuern, Steuerzuordnungen und Kontenzuordnungen an, jeweils als Vorschau und erst nach deinem Ja. Das Amazon-Konto verbinden, das Lagerhaus und das Zahlungsjournal anlegen und die Steuernummer des Lagerlandes eintragen machst du selbst.

**Bucht die KI ohne mich?**
Nein. Sie zeigt immer zuerst eine Vorschau. Was sie danach selbst ausführen darf, legst du je Bereich fest.

**Schickt Odoo die Rechnung an den Amazon-Kunden?**
Nein. Odoo legt die Rechnung an, versendet sie aber nicht an Amazon-Kunden.

Und wenn du irgendwo hängen bleibst: Schreib uns. Wir haben das alles selbst durchgemacht und helfen dir gern weiter.

## Hinweis

teleint ist ein technisches Hilfsmittel und erbringt keine Steuer- oder Rechtsberatung. Die Verantwortung für Buchungen und Steuermeldungen liegt bei dir.

## Weiterlesen

- [Überblick Buchhaltung](../buchhaltung/ueberblick.md)
- [Abrechnungen](../buchhaltung/abrechnungen.md)
- [Steuerdatei](../buchhaltung/steuerdatei.md)
- [Gebühren und Zuordnung](../buchhaltung/gebuehren-und-zuordnung.md)
- [Meldungen](../buchhaltung/meldungen.md)
- [KI-Rechte](../ki/rechte.md)

---

‹ [Überblick Buchhaltung](ueberblick.md) · [Abrechnungen](abrechnungen.md) ›
