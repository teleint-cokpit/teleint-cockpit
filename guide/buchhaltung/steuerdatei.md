[Guide](../README.md) › [Buchhaltung](README.md) › Steuerdatei

# Steuerdatei

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/steuerdatei-dunkel.png"><img src="../bilder/buchhaltung/steuerdatei.png" alt="Steuerdatei mit Kacheln und vier Schritten (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Steuerdatei mit Kacheln und vier Schritten (erfundene Daten einer Beispielfirma)*

Die **Steuerdatei** ist der Umsatzsteuerbericht von Amazon (VAT Transactions). Aus ihm liest teleint Länder, Steuersätze und Amazon-Gebührenbelege.

## Hochladen

Wähle einen Monat. teleint liest den Stand in Odoo gleich mit. Mit **Steuerdatei hochladen** lädst du die Datei hoch, höchstens 20 MB. Fehlt sie für einen Monat, zeigt ein Warnband **Bei Amazon herunterladen ↗** und **Zur Steuerdatei ›**.

## Die Kacheln

- Verkäufe (Rechnung an Kunden)
- Erstattungen (Gutschrift)
- Amazon-Gebühren (LU-AEU, Reverse Charge)
- Amazon-Gutschriften (LU-CN)

Warenbewegungen lässt teleint weg. Die Tabelle „Belege aus Steuerdatei“ zeigt je Beleg „So wird gebucht (Konto + Steuer)“, wer die Rechnung ausstellt und den Betrag.

## Die vier Schritte

1. **Ansehen:** Konto und Steuer je Position. Der Betrag ist fest. Korrigieren kannst du nur Konto und Steuer.
2. **Test:** teleint liest Odoo und zeigt je Beleg, ob er gebucht ist, als Entwurf vorliegt, fehlt, im Betrag abweicht oder im gesperrten Monat liegt.
3. **Entwurf nach Odoo:** legt die Amazon-Gebührenbelege an, LU-AEU als Lieferantenrechnung, LU-CN als Lieferanten-Gutschrift. Das geht nur im Modus Entwurf mit Schreibrecht. Doppeltes wird erkannt.
4. **In Odoo buchen:** bucht nur Entwürfe, die teleint angelegt hat, und nur mit freigeschaltetem Direkt buchen. Jeder Beleg wird einzeln frisch aus Odoo geprüft und danach zurückgelesen. Der Lauf stoppt beim ersten Fehler. Zahlung, Abgleich und Mail gibt es dabei nie.

Mit **Entwürfe löschen** entfernst du nur Gebührenbeleg-Entwürfe, die teleint angelegt hat und die nie gebucht wurden.

Die Reihenfolge ist: erst die Belege der Steuerdatei, dann die Abrechnungen.

## So hilft dir die KI

Schreib in den Chat: „Was fehlt im September laut Steuerbericht?“ Die KI nutzt **abrechnungspunkte_ansehen** und zeigt je Bestellung, wo Steuerbericht und Odoo nicht zusammenpassen. Bei Buchungen steht zuerst eine Vorschau. Gebucht wird nur mit der passenden Stufe, nach deinem „ja“, oder per Klick.

## Weiterlesen

- [Abrechnungen](../buchhaltung/abrechnungen.md)
- [Meldungen](../buchhaltung/meldungen.md)
- [Gebühren und Zuordnung](../buchhaltung/gebuehren-und-zuordnung.md)

---

‹ [Ausgang](ausgang.md) · [Gebühren und Zuordnung](gebuehren-und-zuordnung.md) ›
