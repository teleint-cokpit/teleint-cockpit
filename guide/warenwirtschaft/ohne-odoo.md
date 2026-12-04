[Guide](../README.md) › [Warenwirtschaft](README.md) › Ohne Odoo

# Ohne Odoo

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/warenwirtschaft/ohne-odoo-dunkel.png"><img src="../bilder/warenwirtschaft/ohne-odoo.png" alt="Menü „Warenwirtschaft“, Seite „Artikel laden“ mit dem Knopf „Artikel hochladen“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Warenwirtschaft“, Seite „Artikel laden“ mit dem Knopf „Artikel hochladen“ (erfundene Daten einer Beispielfirma)*

Du brauchst Odoo nicht. Auf der Seite **System** unter **Warenwirtschaft** hast du drei weitere Kacheln:

- **Per Datei:** Du lädst deine Artikelliste als Datei hoch.
- **Anderes System (anfragen):** Dein System fehlt in der Liste. Du schreibst ins Feld „Welches System nutzt du?“, welches du nutzt.
- **Ohne Warenwirtschaft:** Die Artikel kommen aus deinen Marktplätzen. Du wählst den „Führenden Marktplatz“.

Mit **Artikel aus Marktplatz übernehmen** holst du die Artikel von dort. Das liest nur und ersetzt den letzten Stand.

## Artikel hochladen

Auf der Seite **Artikel laden** gibt es drei Knöpfe:

1. **Vorlage herunterladen (Excel)** gibt dir die Vorlage.
2. **Artikel hochladen** nimmt eine Excel-Datei (.xlsx) oder CSV mit der Kopfzeile der Vorlage oder des Odoo-Exports.
3. **Weiter zur Zuordnung (EAN) →** führt dich weiter.

Danach steht dort „n Artikel übernommen · m ohne EAN“. Bei einem Fehler in einer Zeile übernimmt teleint nichts und nennt dir die Zeile. Das können eine fehlende Spalte, eine doppelte Artikelnummer, ein leerer Name oder ein Wert ohne Zahl sein. Der Bestand ist nur so aktuell wie die letzte Datei. Du siehst „Zuletzt hochgeladen: <Zeit> · <Datei>“.

## Grunddaten je Stück

Ohne Warenwirtschaft pflegst du auf der Seite **Artikel** den Abschnitt „Grunddaten je Stück“: EK, Gewicht und Sonstige Kosten. Versand & Lager, die Kosten je Bestellung und das Cockpit brauchen sie.

## Dateien exportieren

Statt in Odoo zu buchen, erzeugst du Dateien. Möglich sind:

- DATEV (Buchungsstapel EXTF)
- CSV
- Excel (XLSX)

Unter **Abrechnungen › Exporte** wählst du Ziel, Zeitraum und Format. Für sevdesk und Lexware nutzt du eine Datei mit Spaltenvorlage. Dazu gibt es Vorlagen wie „Steuerberater“ und „Warenwirtschaft“. Mehr dazu in den [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md). Jeder Download steht im Protokoll. Aus einem gesperrten Monat entsteht nur eine Kopie.

## So hilft dir die KI

Schreib in den Chat: „Welche Artikel haben keine EAN?“ Die KI nennt dir die Artikel mit dem Hinweis, was fehlt.

## Weiterlesen

- [Spaltenvorlagen](../einstellungen/spaltenvorlagen.md)
- [Zuordnung](../artikel/zuordnung.md)
- [Exporte und Exportformate](../buchhaltung/exporte.md)

---

‹ [Artikel laden](artikel-laden.md)
