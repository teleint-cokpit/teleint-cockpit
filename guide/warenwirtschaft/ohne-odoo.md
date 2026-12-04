[Guide](../README.md) › [Warenwirtschaft](README.md) › Ohne Odoo

# Ohne Odoo

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/warenwirtschaft/ohne-odoo-dunkel.png"><img src="../bilder/warenwirtschaft/ohne-odoo.png" alt="Menü „Warenwirtschaft“, Seite „Artikel laden“ mit dem Knopf „Artikel hochladen“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Warenwirtschaft“, Seite „Artikel laden“ mit dem Knopf „Artikel hochladen“ (erfundene Daten einer Beispielfirma)*

Du brauchst Odoo nicht. Auf der Seite **System** unter **Warenwirtschaft** hast du drei weitere Kacheln:

- **Per Datei:** Du lädst deine Artikelliste als Datei hoch.
- **Anderes System (anfragen):** Dein System fehlt in der Liste. Du schreibst ins Feld „Welches System nutzt du?“, welches du nutzt.
- **Ohne Warenwirtschaft:** Die Artikel kommen aus deinen Marktplätzen. Du wählst den „Führenden Marktplatz“.

Mit **Artikel aus Marktplatz übernehmen** holst du die Artikel von dort. Das liest nur und ersetzt den letzten Stand.

## Welche Kachel passt zu dir?

Hast du eine Excel-Liste mit Artikeln, nimm **Per Datei**. Verkaufst du nur über Marktplätze und führst keine eigene Liste, nimm **Ohne Warenwirtschaft**. Beim führenden Marktplatz kommen SKU, EAN und Name der Artikel von dort. Andere Marktplätze verbindest du über die Zuordnung. Wie das geht, steht im Artikel [Zuordnung](../artikel/zuordnung.md). Nutzt du ein System, das nicht in der Liste steht, wähle **Anderes System (anfragen)**.

## Artikel hochladen

Auf der Seite **Artikel laden** gibt es drei Knöpfe:

1. **Vorlage herunterladen (Excel)** gibt dir die Vorlage.
2. **Artikel hochladen** nimmt eine Excel-Datei (.xlsx) oder CSV mit der Kopfzeile der Vorlage oder des Odoo-Exports.
3. **Weiter zur Zuordnung (EAN) →** führt dich weiter.

Danach steht dort „n Artikel übernommen · m ohne EAN“. Bei einem Fehler in einer Zeile übernimmt teleint nichts und nennt dir die Zeile. Das können eine fehlende Spalte, eine doppelte Artikelnummer, ein leerer Name oder ein Wert ohne Zahl sein. Der Bestand ist nur so aktuell wie die letzte Datei. Du siehst „Zuletzt hochgeladen: <Zeit> · <Datei>“.

### Die Spalten der Datei

Die Kopfzeile erkennt teleint unter mehreren Namen. Der erste Name ist der aus der Teleint-Vorlage:

- Artikelnummer, auch „Interne Referenz“
- EAN, auch „Barcode“
- Name, auch „Produktname“ oder „Bezeichnung“
- Verkaufspreis, auch „Preis“
- Erlöskonto
- Steuer, auch „Steuern“, „Umsatzsteuern“ oder „Verkaufssteuern“
- Bestand, auch „Vorhandene Menge“

Pflicht sind der Name und eine der beiden Spalten „Interne Referenz“ oder „Barcode“.

### Wenn der Upload nicht klappt

- Die Spalte „Interne Referenz“ oder „Barcode“ fehlt: Nimm die Vorlage „Teleint“.
- Die Spalte „Name“ fehlt: Ergänze die Spalte.
- „Zeile 7: Artikelnummer K-100 kommt doppelt vor“ (Beispiel): Jede Artikelnummer darf nur einmal in der Datei stehen.
- „Zeile 12: Artikelnummer und EAN fehlen“: Trag mindestens eine der beiden ein.
- „Zeile 5: Name fehlt“: Trag den Namen ein.
- „Zeile 9: Verkaufspreis ist keine Zahl“: Prüfe den Wert in der Zelle.

Weil bei einem Fehler nichts übernommen wird, kannst du die Datei in Ruhe korrigieren und erneut hochladen.

## Beispiel aus dem Alltag

Beispiel mit erfundenen Zahlen: Du verkaufst Handyhüllen und führst deine 80 Artikel in einer Excel-Tabelle. Du lädst die Vorlage herunter, kopierst deine Artikel hinein und lädst die Datei hoch. teleint meldet „80 Artikel übernommen · 6 ohne EAN“. Die 6 Artikel ohne EAN ergänzt du in deiner Tabelle und lädst sie noch einmal hoch. Nach dem nächsten Preis- oder Bestandswechsel machst du es genauso, denn der Bestand stimmt nur so aktuell wie die Datei.

## Grunddaten je Stück

Ohne Warenwirtschaft pflegst du auf der Seite **Artikel** den Abschnitt „Grunddaten je Stück“: EK, Gewicht und Sonstige Kosten. Dort steht: Trag ein, was ein Stück im Einkauf kostet und wie schwer es ist. Versand & Lager, die Kosten je Bestellung und das Cockpit brauchen diese Angaben. Bei den sonstigen Kosten denkst du an Dinge wie Etikett oder Sendung zu Amazon. Sie gelten für alle Varianten, außer eine Variante hat einen eigenen Betrag, und fließen ins Cockpit. Mehr dazu in [Versand und Lager](../versand/versand-und-lager.md).

## Dateien exportieren

Statt in Odoo zu buchen, erzeugst du Dateien. Möglich sind:

- DATEV (Buchungsstapel EXTF)
- CSV
- Excel (XLSX)

Unter **Abrechnungen › Exporte** wählst du Ziel, Zeitraum und Format. Für sevdesk und Lexware nutzt du eine Datei mit Spaltenvorlage. Dazu gibt es Vorlagen wie „Steuerberater“ und „Warenwirtschaft“. Mehr dazu in den [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md). Jeder Download steht im Protokoll. Aus einem gesperrten Monat entsteht nur eine Kopie. Im Zeitraum ohne Daten meldet teleint, dass es nichts zu exportieren gibt.

## Häufige Fragen

Kann ich später zu Odoo wechseln?
Ja. Wähle auf der Seite System die Kachel Odoo. Zuordnungen und geladene Artikel bleiben beim Wechsel erhalten. Mehr dazu in [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md).

Ändert „Artikel aus Marktplatz übernehmen“ etwas beim Marktplatz?
Nein. Das liest nur und ersetzt den letzten Stand in teleint.

Wie halte ich den Bestand aktuell?
Lade die Datei neu hoch, wenn sich viel geändert hat. Der Bestand ist nur so aktuell wie die letzte Datei.

Wo sehe ich, welche Datei zuletzt hochgeladen wurde?
Auf der Seite Artikel laden steht „Zuletzt hochgeladen“ mit Zeit und Dateiname.

## So hilft dir die KI

Schreib in den Chat: „Welche Artikel haben keine EAN?“ Die KI nennt dir die Artikel mit dem Hinweis, was fehlt.

## Weiterlesen

- [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md)
- [Zuordnung](../artikel/zuordnung.md)
- [Exporte und Exportformate](../buchhaltung/exporte.md)

---

‹ [Artikel laden](artikel-laden.md)
