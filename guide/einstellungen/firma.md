[Guide](../README.md) › [Einstellungen](README.md) › Firma

# Firma

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/einstellungen/firma-dunkel.png"><img src="../bilder/einstellungen/firma.png" alt="Menü „Einstellungen“, Reiter „Firma“ mit den Firmendaten (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Einstellungen“, Reiter „Firma“ mit den Firmendaten (erfundene Daten einer Beispielfirma)*

Der Reiter **Firma** verweist auf die Firmenprofil-Seite. Ändern darf sie nur der Inhaber. Die Angaben brauchst du an mehreren Stellen: Die Anschrift steht auf deinen Abo-Rechnungen, und die Frist für Empfängeradressen schützt die Daten deiner Kunden.

## Die Felder

- **Name:** Pflicht, höchstens 100 Zeichen.
- **Vorname und Nachname Ansprechpartner**
- **Kontakt-E-Mail** und **Telefon**
- **Straße, PLZ, Ort:** Das ist auch die Rechnungsanschrift für dein Abo.
- **Land:** der ISO-Code aus zwei Großbuchstaben, zum Beispiel AT. Pflichtfeld.
- **UID-Nummer:** deine Umsatzsteuer-ID.
- **Adressen löschen nach Tagen:** von 1 bis 3650.

### Was du beim Ausfüllen beachtest

Beim **Land** schreibst du immer zwei Großbuchstaben, also AT oder DE und nicht „Österreich“. Andere Schreibweisen nimmt das Feld nicht an. Das Land bestimmt mit, welche Steuer auf deinem Abo gilt. Mehr dazu steht im Artikel [Abo](../einstellungen/abo.md). Die **UID-Nummer** brauchst du dort ebenfalls: Ist sie in der EU gültig, gilt für dein Abo Reverse Charge.

## Adressen löschen

Das Feld leert Name und Anschrift der Empfänger nach so vielen Tagen. Amazon verlangt höchstens 30. Aufträge und Rechnungen in Odoo bleiben bestehen. Bleibt das Feld leer, löscht teleint nie. Das Leeren läuft täglich.

Beispiel mit erfundenen Zahlen: Du trägst 30 ein. Eine Bestellung vom 1. März hat dann ab Ende März keine Empfängeradresse mehr in teleint. Der Auftrag und die Rechnung in Odoo bleiben unverändert. Hast du die Adresse für die Kundenbetreuung noch gebraucht, musst du sie dir vorher ansehen.

## Lager mit UID

Das Land deiner Lager und die dort geltende Steuerposition legst du nicht hier fest. teleint liest sie aus Odoo. Du siehst sie in den Kanal-Einstellungen im Abschnitt **Lager & Steuer**: Lager, Land, Steuerposition (UID), Steuern und Stand. Bei Unklarheit wählst du selbst. In Odoo wird nichts geändert. Mit **Neu aus Odoo lesen** lädst du die Tabelle neu.

In der Spalte „Stand“ steht, wie es um ein Lager steht:

- „Lager im Land der Firma – nichts zu tun“: Du musst nichts tun.
- „Erkannt“: teleint hat Land und Steuerposition aus Odoo gelesen.
- „Land fehlt“: Trag die Adresse am Lager in Odoo ein oder wähle das Land hier.
- „Mehrere Steuerpositionen für das Land“: Wähle eine aus.

Die Regel dahinter: Nur Ware aus einem Lager in einem anderen Land an Kunden in diesem Land fällt unter die Steuer des Lagerlandes. Alles andere läuft wie bisher, also als Inland oder über OSS. Mehr zu Odoo steht im Artikel [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md).

## Datenexport (DSGVO)

Mit **Datenexport (DSGVO)** erstellt teleint ein ZIP mit allen Daten deiner Firma, als JSON je Tabelle, ohne Zugangsdaten und Passwörter. Du kannst „Belege ab“ und „Belege bis“ eingrenzen. Der Download geht genau einmal und höchstens 24 Stunden lang. Ist der Export zu groß, klicke auf **Zeitraum eingrenzen**. Den Export darf nur der Inhaber machen, und nicht bei gesperrtem Abo.

Speichere die ZIP-Datei gleich nach dem Download an einem sicheren Ort. Ein zweiter Download mit demselben Link geht nicht. Brauchst du die Daten noch einmal, erstellst du einen neuen Export. Erstellen und Herunterladen stehen im Protokoll.

## Häufige Fragen

Wer darf die Firmendaten ändern?
Nur der Inhaber.

Warum nimmt das Feld „Land“ meine Eingabe nicht an?
Es erwartet genau zwei Großbuchstaben, zum Beispiel AT.

Gehen Rechnungen verloren, wenn Adressen gelöscht werden?
Nein. Aufträge und Rechnungen in Odoo bleiben bestehen. Gelöscht werden nur Name und Anschrift der Empfänger in teleint.

Wo ändere ich die Anschrift auf meinen Abo-Rechnungen?
Hier unter Straße, PLZ und Ort. Das ist die Rechnungsanschrift für dein Abo.

Der Export ist „zu groß“. Was nun?
Klicke auf **Zeitraum eingrenzen** und wähle kürzere Zeiträume bei „Belege ab“ und „Belege bis“.

## So hilft dir die KI

Schreib in den Chat: „Zeig mir die Einstellungen meiner Firma.“ Die KI zeigt Firma und Verbindungen mit den Vorgaben, ohne Passwörter und Schlüssel. Das darf nur der Inhaber. Mit **✦ KI fragen** auf der Seite gibst du ihr eine vorbereitete Frage.

## Weiterlesen

- [Abo](../einstellungen/abo.md)
- [Odoo verbinden](../warenwirtschaft/odoo-verbinden.md)
- [Amazon](../marktplaetze/amazon.md)

---

[Benachrichtigungen](benachrichtigungen.md) ›
