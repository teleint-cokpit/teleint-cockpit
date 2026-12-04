[Guide](../README.md) › [Warenwirtschaft](README.md) › Artikel laden

# Artikel laden

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/warenwirtschaft/artikel-laden-dunkel.png"><img src="../bilder/warenwirtschaft/artikel-laden.png" alt="Reiter „Verbindung“ mit der Liste „Artikel aus Odoo“ und dem Fenster rechts (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Reiter „Verbindung“ mit der Liste „Artikel aus Odoo“ und dem Fenster rechts (erfundene Daten einer Beispielfirma)*

Wenn Odoo verbunden ist, lädt teleint die Stammdaten von selbst. Täglich liest es Artikel, Konten, Steuern, Journale, Partner und Lieferantenpreise. Den Bestand holt es zweimal pro Stunde. Auf Klick geht es sofort: im Cockpit mit **Neu laden**, wenn die Daten seit über 7 Tagen nicht geladen wurden.

## Der Kasten „Daten aus Odoo“

Dort steht: Es wird nur gelesen, in Odoo ändert sich nichts. Du kannst jederzeit neu laden, der alte Stand bleibt, bis der neue da ist. Geladen werden diese Bereiche: Artikel, Konten, Steuern und Steuerregeln, Journale, Firma, Partner (Firmen), Lieferanten-Preise, Lagerbestand und Versanddienste.

Mit **Alle Daten laden** holst du alles auf einmal. Je Bereich gibt es außerdem **Laden**, **Neu laden** oder **Nochmal**. Die Farbe zeigt dir den Stand:

- grün: bereit
- gelb: älter als 1 Tag oder zu prüfen
- rot: Fehler
- grau: noch nicht geladen

Steht dort „Odoo hat nichts geliefert – der alte Stand bleibt“, hat Odoo eine leere Antwort gegeben. Deine bisherigen Daten gehen nicht verloren. Bei „in Odoo nicht gefunden (Modul fehlt)“ fehlt in Odoo ein Modul für diesen Bereich.

Hat deine Warenwirtschaft mehrere Firmen, wählst du zuerst unter „Firma in der Warenwirtschaft“ die richtige und klickst auf **Firma übernehmen**. Danach lädst du alle Daten. Geladen werden nur Konten, Steuern und Journale dieser Firma. Bis dahin sind die Knöpfe gesperrt.

Wurde ein Bereich seit mehr als 7 Tagen nicht geladen, warnt dich teleint. Die Buchungsvorschau und die Vorschläge rechnen dann mit dem alten Stand. Lade den Bereich dann von Hand mit **Neu laden**.

## Die Liste „Artikel aus Odoo“

Die Liste steht unter **Warenwirtschaft › Verbindung**. Die Suche findet Name, Referenz und EAN. Die Spalten sind Bild, Interne Referenz, Name, EAN, Preis, Bestand und Erlöskonto. Hauptartikel zeigen ihre Varianten und die Summe. Über der Liste steht, wie viele Artikel geladen sind. Die Leiste lässt sich ein- und ausklappen.

Ein Klick auf eine Zeile öffnet rechts ein Fenster. Es ist nur zum Ansehen und zeigt:

- Grunddaten, Preise, Gewicht und Volumen, Bestand, Steuer und Konten
- **Auf den Portalen:** die verknüpften Portal-Artikel mit SKU und Menge je Verkauf
- Gemeinsame Angaben für alle Varianten und die Variantenliste

Ändern kannst du die Daten nur in Odoo.

### Hauptartikel und Varianten

Ein Hauptartikel hat mehrere Varianten, zum Beispiel Größen oder Farben. Name, Kategorie, Einheit, Steuer und Konten gelten für alle Varianten. Referenz, EAN, Preis, Gewicht und Bestand hat jede Variante selbst. Die Portal-Artikel sind mit der einzelnen Variante verknüpft. Beim Hauptartikel siehst du deshalb den Hinweis, dass sie bei jeder Variante stehen.

## Lieferantenpreise und Stücklisten

Den Wareneinsatz einer Bestellung rechnet teleint in dieser Reihenfolge: Lieferantenpreis in Odoo am Bestelltag (bei Bedarf mit Stückliste), sonst Stückliste, sonst Odoo-Kosten, sonst dein eigener Einkaufspreis. Fehlt jeder Wert, zeigt das Cockpit „EK fehlt“.

Beispiel mit erfundenen Zahlen: Für eine Kerze hat dein Lieferant in Odoo einen Preis von 2,40 € am Bestelltag. Dann rechnet teleint mit 2,40 €. Hast du für diese Kerze keinen Lieferantenpreis, aber eine Stückliste, nimmt teleint die Stückliste. So geht es weiter nach der Reihenfolge oben. Siehst du „EK fehlt“, trägst du in Odoo einen Preis ein oder hinterlegst deinen Einkaufspreis. Dann lädst du neu.

## Neuer Artikel

Mit **＋ Neuer Artikel** legst du einen Artikel direkt in Odoo an. Das geht nur mit dem Odoo-Haken für Artikel, Preise und Kategorien. Fehlt er, steht dort, dass deine Verbindung das Anlegen nicht erlaubt. Dann wählst du in den Einstellungen der Verbindung „Lesen und schreiben“ und hakst „Artikel, Preise und Kategorien … ändern“ an.

Das Formular hat die Abschnitte Grunddaten, Preise und Steuern, Versand, Texte und Varianten. Felder mit * müssen ausgefüllt sein. Du gibst zum Beispiel Name, Artikelnummer, EAN, Kategorie, Verkaufs- und Einkaufspreis und Gewicht ein. Der Typ ist „Ware“ oder „Dienstleistung“. „Bestand führen“ schaltest du bei Artikeln ohne Lager aus, zum Beispiel bei Gutscheinen. Bei den Texten steht die Verkaufsbeschreibung auf Angebot und Rechnung, die Einkaufsbeschreibung auf der Bestellung beim Lieferanten. Die interne Notiz ist nur für dich.

### Varianten anlegen

Schalte „Artikel hat Varianten“ ein, wenn es den Artikel in mehreren Größen, Farben oder Gewichten gibt. Pro Artikel sind bis zu 3 Merkmale und 100 Varianten möglich. Mit Varianten stehen Artikelnummer und EAN nur in der Tabelle „Je Variante“, nicht bei den Grunddaten. Einen Aufpreis je Wert trägst du ein, indem du auf den Wert tippst. Ohne Aufpreis gilt der Verkaufspreis.

### Hinweise vor dem Anlegen

Fehlen EAN, Gewicht oder Verkaufspreis, weist teleint darauf hin. Auch ein Einkaufspreis über dem Verkaufspreis wird gemeldet. Anlegen geht trotzdem. Mit **In Odoo anlegen** entsteht der Artikel sofort und erscheint danach in der Liste. **Kopieren** öffnet „Neuer Artikel (Kopie)“ mit leerer Artikelnummer und EAN.

### Typische Meldungen

- „Schon vergeben“: Artikelnummer oder EAN gibt es schon. Gib eine neue ein.
- „Bitte eine Zahl eingeben, z. B. 8,50“: Preis oder Gewicht ist keine Zahl.
- „Das sind mehr als 100 Varianten“: Entferne Werte bei den Merkmalen.
- „Odoo ist gerade nicht erreichbar“: Versuche es gleich noch einmal.

## Häufige Fragen

Kann ich einen Artikel in der Liste ändern?
Nein. Das Fenster ist nur zum Ansehen. Ändern kannst du die Daten nur in Odoo.

Wie oft aktualisiert sich der Bestand?
Zweimal pro Stunde. Andere Stammdaten liest teleint täglich.

Mein neuer Artikel fehlt in der Liste.
Manchmal kann die Liste nach dem Anlegen nicht gleich neu geladen werden. Dann erscheint der Artikel beim nächsten Laden.

Was heißt „EK fehlt“ im Cockpit?
Für die Bestellung gibt es weder Lieferantenpreis noch Stückliste noch Odoo-Kosten noch deinen Einkaufspreis. Mehr zum Cockpit steht in der [Artikel-Übersicht](../artikel/uebersicht.md).

## So hilft dir die KI

Schreib in den Chat: „Lade die Daten aus Odoo neu.“ Die KI lädt die Stammdaten, je Bereich höchstens alle 5 Minuten. Frag sie auch: „Welche Einkaufspreise gelten heute?“

## Weiterlesen

- [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md)
- [Artikel-Übersicht](../artikel/uebersicht.md)
- [Automatische Läufe](../marktplaetze/automatische-laeufe.md)

---

‹ [Odoo verbinden](odoo-verbinden.md) · [Ohne Odoo](ohne-odoo.md) ›
