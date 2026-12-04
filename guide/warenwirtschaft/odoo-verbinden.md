[Guide](../README.md) › [Warenwirtschaft](README.md) › Odoo verbinden

# Odoo verbinden

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/warenwirtschaft/odoo-verbinden-dunkel.png"><img src="../bilder/warenwirtschaft/odoo-verbinden.png" alt="Menü „Warenwirtschaft“, Reiter „Verbindung“ mit den drei Kästen (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Warenwirtschaft“, Reiter „Verbindung“ mit den drei Kästen (erfundene Daten einer Beispielfirma)*

Auf der Seite **System** unter **Warenwirtschaft** steht die Frage „Wo führst du deine Artikel?“ Wähle die Kachel **Odoo** und klicke auf **Auswählen**. Danach ersetzt der Reiter **Verbindung** die Seite im Menü. Bei jedem Wechsel eines schon gewählten Systems fragt teleint nach. Zuordnungen und geladene Artikel bleiben erhalten, und der Wechsel steht im Protokoll.

## Kasten „Zugang zu Odoo“

Trage ein:

- **Odoo-Adresse**, zum Beispiel https://…odoo.com. Sie beginnt mit https:// und ist dieselbe, mit der du Odoo im Browser öffnest.
- **Datenbank.** Bei einer odoo.com-Adresse ist sie vorbelegt.
- **API-Schlüssel.** Er wird gespeichert und lässt sich mit **Ändern** ersetzen. Einen neuen Schlüssel legst du in Odoo selbst an.

Dann klickst du auf **Verbindung prüfen**. Bei Erfolg steht dort „Verbindung zu Odoo in Ordnung“ mit Firma, Odoo-Version und Prüfzeit.

### Wenn die Prüfung nicht klappt

- „Adresse oder Datenbank stimmt nicht“: Prüfe die Adresse und den Namen der Datenbank.
- „Odoo lehnt den Zugang ab“: Datenbank oder API-Schlüssel stimmen nicht. Meist hast du das Passwort statt des API-Schlüssels eingetragen. Lege in Odoo einen neuen API-Schlüssel an und füge ihn hier ein.

## Kasten „Zugriff“

- **Nur lesen:** teleint holt Artikel, Bestand und Preise. In Odoo wird nichts angelegt oder geändert.
- **Lesen und schreiben:** teleint darf anlegen, was bei „Schreiben darf Teleint“ erlaubt ist. Anfangs ist alles aus.

Wenn du unsicher bist, bleib bei **Nur lesen**. Gelesen werden dann Firmen, Konten, Steuern, Journale, Partner, Artikel, Lieferanten, Bestände und Versanddienste.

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

teleint bucht und löscht nie. Bestätigt wird nur, was du anhakst und was teleint freigegeben hat. Die Hinweise unter den Haken sagen es dir: „Wirkt erst nach Freigabe durch teleint.“

### Die drei Automatik-Schalter

Darunter stehen drei Schalter. Sie bleiben grau, bis die nötigen Haken gesetzt sind.

- **Einkauf automatisch bestätigen:** teleint bestätigt die Lieferantenbestellung zu einer Marktplatz-Bestellung von selbst. Erst dann legt Odoo die Lieferung an. Das geschieht nach jedem Abgleich, spätestens nach 30 Minuten. Er ist erst wählbar, wenn „Lieferantenbestellung bestätigen“ angehakt ist.
- **Nummer von Amazon automatisch weitergeben:** Trägst du die Sendungsnummer bei Amazon ein, holt teleint sie, bestätigt den Einkauf, trägt die Nummer in die Odoo-Lieferung ein und bestätigt die Lieferung. Dafür brauchst du die Haken „Lieferantenbestellung bestätigen“, „Sendungsnummer an die Lieferung übergeben“ und „Lieferung bestätigen“.
- **Steuerposition automatisch richtigstellen:** Liegt die Ware im Land des Kunden, stellt teleint Steuerposition und Steuern am Auftrag von selbst richtig. Das geschieht nach jedem Abgleich, solange noch keine Rechnung dranhängt. Dafür brauchst du den Haken „Steuerposition am Auftrag richtigstellen“.

Steht ein Schalter auf aus, machst du den Schritt selbst mit den Knöpfen in der Bestellung. Bei der Steuerposition zeigt teleint dann nur den Hinweis mit Knopf.

Im Feld „Versandprodukt (interne Referenz)“ bleibt es leer, wenn das Produkt der Odoo-Versandart für das Lieferland gelten soll.

## Freigaben und Lager & Steuer

Auf derselben Seite stehen **Freigaben**, die du selbst schaltest, und **Lager & Steuer**. Bei den Freigaben erlaubst du, was teleint an den Marktplatz oder an Odoo senden darf. Jeder Haken gilt sofort und steht im Protokoll. Hat teleint die Freigaben eines Kanals gesperrt, kannst du nur ausschalten. Frag dann beim Support nach dem Grund.

Bei **Lager & Steuer** liest teleint, in welchem Land jedes Lager liegt und welche Steuerposition gilt. Bei Unklarheit wählst du selbst. Die Wahl gilt vor der Automatik. **Neu aus Odoo lesen** lädt die Tabelle neu. Wo du Firma und Lager mit UID pflegst, steht unter [Firma](../einstellungen/firma.md).

## Ein Beispiel aus dem Alltag

Beispiel mit erfundenen Zahlen: Du verkaufst Gartenmöbel und bekommst am Tag etwa 40 Bestellungen. Du startest mit **Nur lesen** und prüfst eine Woche lang, ob Artikel und Bestand stimmen. Dann stellst du auf **Lesen und schreiben** und hakst nur „Bestellungen als Auftrag anlegen (unbestätigt)“ an. Die Aufträge landen unbestätigt in Odoo, und du siehst sie dir an. Erst danach schaltest du weitere Haken ein. So wächst die Freigabe in kleinen Schritten, und jeder Schritt steht im Protokoll.

## Häufige Fragen

Kann teleint in Odoo etwas buchen oder löschen?
Nein. Die Seite sagt es selbst: teleint bucht und löscht nie.

Warum ist der Kasten „Schreiben darf Teleint“ grau?
Weil der Zugriff auf „Nur lesen“ steht. Wähle „Lesen und schreiben“, dann sind die Haken wählbar.

Warum lässt sich ein Automatik-Schalter nicht einschalten?
Dir fehlen die nötigen Haken darüber. Die Hilfetexte nennen, welche.

Was ist, wenn ich nur den Haken für eine KI-Änderung setze?
Dann ändert die KI Artikel, Preise und Kategorien nur nach Vorschau und „ja“. Mehr dazu in [KI-Änderungen](../ki/aenderungen.md).

## So hilft dir die KI

Schreib in den Chat: „Ist Odoo erreichbar?“ Die KI prüft die Verbindung und nennt Firma, Version und Leserechte.

## Weiterlesen

- [Artikel laden](../warenwirtschaft/artikel-laden.md)
- [Auftrag nach Odoo](../bestellungen/auftrag-nach-odoo.md)
- [Firma](../einstellungen/firma.md)

---

[Artikel laden](artikel-laden.md) ›
