[Guide](../README.md) › [Buchhaltung](README.md) › Monatssperren

# Monatssperren

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/monatssperren-dunkel.png"><img src="../bilder/buchhaltung/monatssperren.png" alt="Liste „Monatssperren“ mit Monat, Benutzer und „Gesperrt am“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Liste „Monatssperren“ mit Monat, Benutzer und „Gesperrt am“ (erfundene Daten einer Beispielfirma)*

Mit einer Monatssperre schließt du einen Monat in teleint ab. Du findest sie als **Monatssperren** (Schloss) unter **Abrechnungen**.

## Sperren und entsperren

Die Liste zeigt Monat, Benutzer und „Gesperrt am“. Mit **Monat sperren** gibst du den Monat im Format JJJJ-MM ein. Vorgabe ist der Vormonat. Dabei entsteht ein Übergabeprotokoll als PDF und CSV. Mit **Entsperren** hebst du die Sperre auf. Das fragt zur Sicherheit nach und steht im Protokoll.

Sperren und entsperren dürfen Inhaber. Lesen darf jede Rolle.

## Was die Sperre bewirkt

- Ein gesperrter Monat lässt sich nicht mehr ändern oder senden.
- Ein Export aus einem gesperrten Monat ist nur eine Kopie. teleint meldet: „Monat gesperrt, Datei ist nur eine Kopie des Stands.“

## Die Sperre in Odoo

Das ist die Sperre von teleint. Die Sperrdaten von Odoo liest teleint nur und hält sie ein. Ändern tut es sie nie. Liegt das Rechnungsdatum im in Odoo gesperrten Zeitraum, gibt der Inhaber den Beleg mit **Am <Tag> buchen (Rechnungsdatum bleibt)** frei. In Odoo geschieht dabei noch nichts. Die Rechnung entsteht danach mit dem alten Rechnungsdatum und dem ersten offenen Tag als Buchungsdatum. Umsatz und Steuer erscheinen dadurch in der Meldung des späteren Zeitraums. Die Freigabe lässt sich nicht zurücknehmen und wird mit Name und Zeit vermerkt.

## So hilft dir die KI

Schreib in den Chat: „Ist der Oktober bereit zum Sperren?“ Die KI schaut mit **abrechnungspunkte_ansehen** nach offenen Punkten. Sperren selbst machst du in teleint. Bei Buchungen legt die KI zuerst eine Vorschau an. Gebucht wird nur mit der passenden Stufe, nach deinem „ja“, oder per Klick, und nie in einen gesperrten Zeitraum.

## Weiterlesen

- [Übergabe-Prüfung](../buchhaltung/uebergabe-pruefung.md)
- [Abrechnungen](../buchhaltung/abrechnungen.md)
- [Exporte](../buchhaltung/exporte.md)

---

‹ [Regeln](regeln.md) · [Übergabe-Prüfung](uebergabe-pruefung.md) ›
