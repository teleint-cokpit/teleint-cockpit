[Guide](../README.md) › [Warenwirtschaft](README.md) › Odoo verbinden

# Odoo verbinden

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/warenwirtschaft/odoo-verbinden-dunkel.png"><img src="../bilder/warenwirtschaft/odoo-verbinden.png" alt="Menü „Warenwirtschaft“, Reiter „Verbindung“ mit den drei Kästen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Warenwirtschaft“, Reiter „Verbindung“ mit den drei Kästen (erfundene Daten einer Beispielfirma)*

Auf der Seite **System** unter **Warenwirtschaft** steht die Frage „Wo führst du deine Artikel?“ Wähle die Kachel **Odoo** und klicke auf **Auswählen**. Danach ersetzt der Reiter **Verbindung** die Seite im Menü. Bei jedem Wechsel eines schon gewählten Systems fragt teleint nach. Zuordnungen und geladene Artikel bleiben erhalten, und der Wechsel steht im Protokoll.

## Kasten „Zugang zu Odoo“

Trage ein:

- **Odoo-Adresse**, zum Beispiel https://…odoo.com
- **Datenbank.** Bei einer odoo.com-Adresse ist sie vorbelegt.
- **API-Schlüssel.** Er wird gespeichert und lässt sich mit **Ändern** ersetzen.

Dann klickst du auf **Verbindung prüfen**. Bei Erfolg steht dort „Verbindung zu Odoo in Ordnung“ mit Firma, Odoo-Version und Prüfzeit. Bei „Adresse oder Datenbank stimmt nicht“ prüfe die Adresse. Bei „Odoo lehnt den Zugang ab“ hast du meist das Passwort statt des API-Schlüssels eingetragen.

## Kasten „Zugriff“

- **Nur lesen:** teleint holt Artikel, Bestand und Preise. In Odoo wird nichts geändert.
- **Lesen und schreiben:** teleint darf anlegen, was bei „Schreiben darf Teleint“ erlaubt ist. Anfangs ist alles aus.

## Kasten „Schreiben darf Teleint“

Bei „Nur lesen“ ist der Kasten grau. Jeder Haken erlaubt einen Schritt:

- Bestellungen als Auftrag anlegen (unbestätigt)
- Abrechnungen als Buchungs-Entwurf anlegen
- Lieferantenbestellung bestätigen
- Sendungsnummer an die Lieferung übergeben
- Lieferung bestätigen
- Auftrag bestätigen
- Steuerposition am Auftrag richtigstellen (Lager im Land des Kunden)
- Steuerposition an gebuchten Rechnungen richtigstellen (nur offene Steuerperiode)
- UID am Kunden nachtragen
- Artikel, Preise und Kategorien durch die KI ändern (nur nach Vorschau und „ja“)

teleint bucht und löscht nie. Darunter stehen drei Automatik-Schalter, die grau bleiben, bis die nötigen Haken gesetzt sind: Einkauf automatisch bestätigen, Nummer von Amazon automatisch weitergeben und Steuerposition automatisch richtigstellen. Im Feld „Versandprodukt (interne Referenz)“ bleibt es leer, wenn das Produkt der Odoo-Versandart für das Lieferland gelten soll.

## Freigaben und Lager & Steuer

Auf derselben Seite stehen **Freigaben**, die du selbst schaltest, und **Lager & Steuer**. Dort liest teleint, in welchem Land jedes Lager liegt und welche Steuerposition gilt. Bei Unklarheit wählst du selbst. Die Wahl gilt vor der Automatik. **Neu aus Odoo lesen** lädt die Tabelle neu. Wo du Firma und Lager mit UID pflegst, steht unter [Firma](../einstellungen/firma.md).

## So hilft dir die KI

Schreib in den Chat: „Ist Odoo erreichbar?“ Die KI prüft die Verbindung und nennt Firma, Version und Leserechte.

## Weiterlesen

- [Artikel laden](../warenwirtschaft/artikel-laden.md)
- [Auftrag nach Odoo](../bestellungen/auftrag-nach-odoo.md)
- [Firma](../einstellungen/firma.md)

---

[Artikel laden](artikel-laden.md) ›
