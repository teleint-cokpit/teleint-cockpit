[Guide](../README.md) › [Buchhaltung](README.md) › Eingang

# Eingang

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/buchhaltung/eingang-dunkel.png"><img src="../bilder/buchhaltung/eingang.png" alt="Eingang mit Liste und Belegansicht „So wird gebucht“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Eingang mit Liste und Belegansicht „So wird gebucht“ (erfundene Daten einer Beispielfirma)*

Unter **Buchhaltung › Ein- und Ausgang** schaltest du auf **Eingang** um. Dort liegen deine Eingangsrechnungen.

## Beleg hochladen

Mit **Beleg hochladen** wählst du eine oder mehrere Dateien. Erlaubt sind PDF, Foto oder E-Rechnung, je höchstens 10 MB. Die Datei geht direkt an Odoo an einen leeren Rechnungsentwurf. teleint speichert sie nicht. Voraussetzung ist der Modus Entwurf und Schreibrecht an der Odoo-Verbindung.

Danach sagst du deiner KI: „Lies den neuen Beleg.“ Ihr Vorschlag mit Lieferant, Zeilen, Konten und Steuer erscheint in der Liste.

## Die Liste

Filter sind **Offen**, **Fehler**, **In Odoo**, **Abgelehnt** und **Alle**. Die Spalten zeigen Lieferant, Datum, Nummer, Netto, Steuer, Brutto und Stand. Hinweise warnen zum Beispiel bei „Summe passt nicht“, „Lieferant fehlt“, „Nummer schon da“ oder „möglicherweise doppelt“.

## Die Belegansicht

Der Kasten „So wird gebucht“ zeigt Kosten, Vorsteuer, Verbindlichkeit, Journal, Firma und Fälligkeit. Geprüft wird, ob die Zeilen das Netto ergeben, ob Netto plus Steuer das Brutto ergibt, ob Konten und Steuern zur Firma passen und ob die Nummer noch frei ist.

Du kannst bearbeiten: Konto, Steuer, Menge, Netto, Lieferant, Zeilen hinzufügen oder löschen.

- **Entwurf in Odoo:** füllt den Entwurf mit den Zeilen. teleint bucht nie.
- **Ablehnen:** gilt nur in teleint. Den leeren Entwurf in Odoo löschst du selbst.
- **Datei zu diesem Beleg hochladen**

## So hilft dir die KI

Schreib in den Chat: „Lies den neuen Beleg und schlag Konten vor.“ Die KI nutzt **beleg_ansehen** und **beleg_vorschlagen**. Mit **beleg_entwurf_vorbereiten** legt sie eine Vorschau für den Entwurf in Odoo an. Gebucht wird nur mit der passenden Stufe, nach deinem „ja“ und wenn Direkt buchen freigeschaltet ist, oder per Klick.

## Weiterlesen

- [Gebühren und Zuordnung](../buchhaltung/gebuehren-und-zuordnung.md)
- [Ausgang](../buchhaltung/ausgang.md)
- [KI-Rechte](../ki/rechte.md)

---

‹ [Abrechnungen](abrechnungen.md) · [Ausgang](ausgang.md) ›
