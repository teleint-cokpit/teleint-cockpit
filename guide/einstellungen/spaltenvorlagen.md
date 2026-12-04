[Guide](../README.md) › [Einstellungen](README.md) › Spaltenvorlagen

# Spaltenvorlagen

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/einstellungen/spaltenvorlagen-dunkel.png"><img src="../bilder/einstellungen/spaltenvorlagen.png" alt="Menü „Spaltenvorlagen“ mit Spaltenliste und Vorschau (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Spaltenvorlagen“ mit Spaltenliste und Vorschau (erfundene Daten einer Beispielfirma)*

Eine Spaltenvorlage legt den Aufbau von Datei-Exporten fest. Du brauchst sie für Exporte als CSV oder XLSX, etwa an deinen Steuerberater. Du bestimmst, welche Spalten in der Datei stehen, in welcher Reihenfolge, wie sie heißen und wie Datum und Zahlen aussehen.

## Die mitgelieferten Vorlagen

teleint bringt vier Vorlagen mit: **Standard CSV**, **Standard XLSX**, **Steuerberater** und **Warenwirtschaft**. Sie sind nur lesbar. Zum Ändern klickst du auf **Kopie anlegen** und gibst der Kopie einen Namen. Eigene Vorlagen ändern und löschen kann nur der Inhaber.

- **Standard CSV und Standard XLSX** haben alle Spalten an. Sie unterscheiden sich im Dateityp.
- **Steuerberater** ist eine CSV-Datei mit Spalten wie Datum, Art, Bestellung, Artikel, Lieferland, Käufertyp, UID, Netto, Steuer, Brutto, Konto, Währung, Kurs und Hinweis.
- **Warenwirtschaft** ist eine CSV-Datei mit den Bestell- und Artikelfeldern: Datum, Bestellung, Artikelnummer, Artikelname, Lieferland, Brutto und Währung.

## Die Felder

- **Name:** höchstens 60 Zeichen, eindeutig. Gibt es den Namen schon, meldet teleint „Diesen Namen gibt es schon.“
- **Dateityp:** CSV oder XLSX.
- **Kopfzeile:** an oder aus.
- **Datumsformat:** zur Wahl stehen d.m.Y (zum Beispiel 31.03.2026), Y-m-d (2026-03-31), dmY (31032026) und d/m/Y (31/03/2026).
- **Dezimaltrenner:** Komma oder Punkt.
- **Trennzeichen:** Semikolon, Komma oder Tabulator.
- **Zeichensatz:** UTF-8 mit BOM, UTF-8 ohne BOM oder Windows-1252.
- **Spalten:** Du ziehst die Reihenfolge. Je Zeile stehen Feld, ein/aus und Überschrift. Bleibt die Überschrift leer, gilt der Feldname. Mindestens eine Spalte muss an sein.

### Welche Einstellung passt wozu

Öffnest du die CSV-Datei in einem deutschen Excel, passen meist Semikolon als Trennzeichen und Komma als Dezimaltrenner. Das sind auch die Werte der mitgelieferten Vorlagen. Erscheinen Umlaute falsch, probierst du einen anderen Zeichensatz. Die mitgelieferten CSV-Vorlagen nutzen UTF-8 mit BOM. Welches Format dein Steuerberater braucht, fragst du am besten bei ihm nach.

## Knöpfe

- **Speichern**
- **Kopie anlegen**
- **Löschen:** mit Rückfrage. Es geht nicht, solange ein Export-Ziel die Vorlage nutzt.

Änderungen und Löschungen kommen ins Protokoll.

## Die Vorschau

Die Vorschau zeigt die ersten 20 Sätze. Dabei wird nichts gespeichert. Du wählst bei „Vorgang oder Import“ einen Beispielbeleg. Die Vorschau folgt dem ungespeicherten Stand des Formulars. So siehst du jede Änderung sofort. Solange du keinen Beleg gewählt hast, steht dort „Beleg wählen, um die Vorschau zu sehen.“

## Ein Beispiel aus dem Alltag

Beispiel mit erfundenen Zahlen: Dein Steuerberater möchte eine Liste mit Datum, Bestellnummer, Lieferland, Netto, Steuer und Brutto, aber ohne Artikelnamen. Du öffnest die Vorlage **Steuerberater** und klickst auf **Kopie anlegen**. Die Kopie nennst du „Kanzlei ohne Artikel“. Dort schaltest du die Spalten für Artikelnummer und Artikelname aus und änderst die Überschrift „brutto“ in „Gesamtbetrag“. Mit der Vorschau prüfst du die ersten 20 Zeilen an einem Beispielbeleg. Dann klickst du auf **Speichern**. Beim nächsten Export wählst du die neue Vorlage.

## Vorlage im Export nutzen

Beim Exportieren markierter Bestellungen wählst du die Vorlage oder ein festes Format. Bei festen Formaten sind die Spalten nicht bearbeitbar. Änderst du die Spalten im Export, speicherst du sie mit „Als Vorlage speichern unter“. Lässt du den Namen leer, heißt die Vorlage „Teleint-Export n“. Im Fenster „Markierte Bestellungen exportieren“ wählst du außerdem, ob der Export für die Buchhaltung oder für die Warenwirtschaft ist.

## Häufige Fragen

Warum kann ich eine mitgelieferte Vorlage nicht ändern?
Sie ist nur lesbar. Lege mit **Kopie anlegen** eine eigene an.

Warum lässt sich eine Vorlage nicht löschen?
Ein Export-Ziel nutzt sie noch. Stelle das Ziel auf eine andere Vorlage um und lösche dann.

Kann ich alle Spalten ausschalten?
Nein. Mindestens eine Spalte muss an sein.

Werden beim Vorschauen Daten gespeichert?
Nein. Die Vorschau speichert nichts.

Wer darf Vorlagen ändern?
Eigene Vorlagen ändern und löschen kann nur der Inhaber.

## So hilft dir die KI

Schreib in den Chat: „Welche Spalten braucht mein Steuerberater im Export?“ Die KI hilft dir mit der Auswahl. Die Vorlage selbst baust du auf dieser Seite.

## Weiterlesen

- [Liste und Filter](../bestellungen/liste-und-filter.md)
- [Ohne Odoo](../warenwirtschaft/ohne-odoo.md)
- [Exporte und Exportformate](../buchhaltung/exporte.md)

---

‹ [Benachrichtigungen](benachrichtigungen.md) · [Abo](abo.md) ›
