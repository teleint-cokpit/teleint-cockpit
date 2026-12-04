[Guide](../README.md) › [Buchhaltung](README.md) › Abrechnungen

# Abrechnungen

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/abrechnungen-dunkel.png"><img src="../bilder/buchhaltung/abrechnungen.png" alt="Fenster „Abrechnung“ mit Geldfluss und Knopf „Als Entwurf an Odoo senden“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Fenster „Abrechnung“ mit Geldfluss und Knopf „Als Entwurf an Odoo senden“ (erfundene Daten einer Beispielfirma)*

Unter **Abrechnungen** arbeitest du Monat für Monat. Die Abrechnungsseite ist für Amazon gebaut.

## Abrechnungen holen

- **Von Amazon holen:** holt die Abrechnungen der letzten 90 Tage. Bekannte werden übersprungen. teleint holt sie auch stündlich von selbst. Fehlt Amazon die Rolle „Finanzen und Buchhaltung“, erklärt dir die Seite den Weg.
- **Datei hochladen:** für Abrechnungen, die älter als 90 Tage sind. Du lädst die Amazon-Abrechnung als Flat File V2 hoch. Doppeltes wird erkannt.

Die Liste zeigt Zeitraum, Auszahlung, Währung und Stand. Stände sind zum Beispiel „geprüft (bereit)“, „als Entwurf in Odoo“, „in Odoo von Hand gebucht“ und „Fehler (Summe geht nicht auf)“.

## Das Fenster „Abrechnung“

Oben stehen Kundeneingänge, Gebühren, Erstattungen, Auszahlung und Differenz. Der Geldfluss geht von den Kundenzahlungen brutto über Verkaufsprovision, FBA-Versand, Lagergebühr, Händler-Abo, Werbung, Erstattungen und Warenverlust bis zur Auszahlung. Stimmt alles, steht dort „✓ Summe = Auszahlung“.

Die Knöpfe:

- **Als Entwurf an Odoo senden:** eine Buchung je Abrechnung, ungebucht. **Direkt buchen** gibt es nur, wenn der Inhaber es freigeschaltet hat. Bei einer Sperre, Hinweisen oder Differenz ist der Knopf gesperrt.
- **Datei** und **PDF-Bericht**
- **In Odoo öffnen**
- **Entwurf löschen:** nur der von teleint angelegte, nie gebuchte Entwurf. Danach kannst du neu senden.

## Die Punkte je Bestellung

Unter „Was fehlt in dieser Abrechnung“ zeigt teleint je Bestellung Punkte, zum Beispiel „Steuer stimmt nicht“, „Rechnung fehlt“, „Gutschrift fehlt“, „Abweichung“, „Auftrag fehlt“ oder „nicht in Steuerdatei“. Zu jedem Punkt gibt es passende Aktionen, etwa **Rechnung als Entwurf in Odoo anlegen** oder **Gutschrift als Entwurf**. Eine Gutschrift lässt sich erst anlegen, wenn die Rechnung dazu in Odoo gebucht ist. Die Rechnung wird vorher gegen den Steuerbericht geprüft, nie doppelt angelegt und nie in eine gesperrte Periode gebucht.

## Monat abschließen

In der Ansicht **Monat** siehst du die Schrittkette: prüfen, Entwurf an Odoo senden, in Odoo buchen, fertig. **Monat abschließen** prüft, ob alle Gebühren ein Konto haben, Soll gleich Haben ist, alle Berichte übergeben sind und alle Auszahlungen auf der Bank sind. **Monat sperren** sperrt den Monat in teleint.

## So hilft dir die KI

Schreib in den Chat: „Was fehlt in den Abrechnungen für Oktober?“ Die KI antwortet mit den Punkten. Für einen Schritt legt sie mit **abrechnung_vorbereiten** nur eine Vorschau an. Gebucht wird nur mit der passenden Stufe, nach deinem „ja“, oder per Klick.

## Weiterlesen

- [Gebühren und Zuordnung](../buchhaltung/gebuehren-und-zuordnung.md)
- [Steuerdatei](../buchhaltung/steuerdatei.md)
- [Monatssperren](../buchhaltung/monatssperren.md)

---

‹ [Amazon FBA in Odoo einrichten](amazon-fba-odoo-einrichten.md) · [Eingang](eingang.md) ›
