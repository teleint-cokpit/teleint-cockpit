<p align="center"><a href="https://www.teleint.com"><img src="bilder/teleint-cockpit-de.png" alt="Teleint Cockpit – alle Kanäle, klare Margen, volle Steuerbarkeit"></a></p>

# teleint Cockpit – Anbindung für Claude und andere KI-Assistenten

Verbinde deine eigene KI (Claude, ChatGPT oder einen eigenen Agenten) mit **teleint**, der Zentrale für Onlinehändler auf Amazon, TikTok Shop, Etsy und eBay mit Odoo als Warenwirtschaft.
Deine KI liest Bestellungen, Bestand, Abrechnungen, Gebühren und den Gewinn je Bestellung und Land, und sie liest Odoo.
Änderungen (Versand, Amazon-Angebote, Odoo-Entwürfe, Eingangsrechnungen) bereitet sie als Vorschau mit Nummer vor. Geändert wird nichts ohne dein ausdrückliches „ja“.

- Server: `https://app.teleint.com/mcp` (Remote-MCP, Streamable HTTP)
- Anmeldung: OAuth 2.1 mit PKCE (S256) und dynamischer Client-Registrierung
- Daten: nur die Firma, für die du dich anmeldest, nur die Bereiche, die du einschaltest
- Sprache: Deutsch und Englisch
- Anleitung: https://www.teleint.com/ratgeber/ki/verbinden · KI-Buch: https://www.teleint.com/ki-buch

English: see [README.md](README.md).

**Der ganze Guide mit Bildern: [guide/README.md](guide/README.md)** – Bestellungen, Artikel, Marktplätze, Odoo, Versand, Buchhaltung und KI.

Dieses Repository enthält die Beschreibung der Anbindung. Den Server betreibt teleint, installieren musst du nichts.

![Übersicht & Finanz-Cockpit mit Ausgaben- und Profit-Wasserfall (Demo-Daten von www.teleint.com)](bilder/cockpit-wasserfall-de.png)

## Voraussetzungen

- Ein teleint-Konto (https://app.teleint.com/registrieren)
- Ein KI-Abo, das Remote-MCP-Konnektoren kann (bei Claude: ein bezahltes Abo)

## Einrichten in Claude

1. Claude › Einstellungen › Konnektoren › **Benutzerdefinierten Konnektor hinzufügen**
2. Name `teleint`, Adresse `https://app.teleint.com/mcp`
3. **Verbinden** – bei teleint anmelden, Firma wählen, Rechte bestätigen
4. In einem neuen Chat fragen: „Was kann teleint für mich tun?“

![Verbinden unter teleint › KI › Einstellungen und Rechte (Beispieldaten)](bilder/verbinden.png)

Claude Code:

```
claude mcp add --transport http teleint https://app.teleint.com/mcp
```

Andere MCP-Programme: siehe [example-config.json](example-config.json).

![So arbeitet deine KI mit teleint: Rechte je Bereich, getestete Werkzeuge, Vorschau, Protokoll](bilder/so-arbeitet-die-ki.png)

## Rechte und Sicherheit

Was die KI darf, entscheidet der Inhaber der Firma, je Bereich, in teleint unter *KI › Einstellungen und Rechte*. Vier Stufen:
**Aus · Lesen · Entwurf · Ändern** (bei Belegen, Aufträgen und Abrechnungen heißt die oberste Stufe *Buchen/Bestätigen*). Die KI bekommt nie mehr Rechte als der Benutzer, mit dem sie angemeldet ist. *Trennen* sperrt sofort alle Werkzeuge.

![Rechte je Bereich in teleint (Beispieldaten)](bilder/rechte.png)

![Eine Vorschau: alt → neu, ausgeführt erst nach „ja“ (Beispieldaten)](bilder/vorschau.png)

- Jedes Werkzeug ist als `readOnlyHint` (liest) oder `destructiveHint` (ändert Daten) gekennzeichnet, siehe [WERKZEUGE.md](WERKZEUGE.md).
- Änderungen an Marktplätzen und in Odoo laufen über eine Vorschau mit Nummer, alt und neu. Die KI führt sie mit `aenderung_ausfuehren` erst nach deinem ausdrücklichen „ja“ aus und nur, wenn die Stufe reicht; heikle Schritte (z. B. Senden an Amazon, neue Artikel, Listenpreise) brauchen immer einen Klick in teleint.
- Odoo: Entwürfe entstehen ungebucht. Gebucht wird nur, wenn der Inhaber *Direkt buchen* eingeschaltet hat und du „buchen“ sagst. teleint bucht nie in einen gesperrten Zeitraum, löscht nie Gebuchtes, macht nie Zahlungen, Bankabgleich oder Mails aus Odoo.
- Kontaktdaten von Kunden sind zu Beginn aus.
- Jeder Aufruf steht im Protokoll (*KI › Protokoll*); es gibt eine Grenze je Minute und je Tag.

## Beispiel-Sätze

- „Welche Bestellungen von gestern sind noch nicht versendet?“
- „Was habe ich im Oktober je Land nach Gebühren und Einkauf verdient?“
- „Prüf die Amazon-Gebühren vom letzten Monat gegen die Abrechnung – was stimmt nicht?“
- „Bereite die Versandbestätigung für Bestellung 302-… vor, zeig mir die Vorschau.“

## Datenschutz und Hilfe

- Datenschutz: https://app.teleint.com/datenschutz
- AGB: https://app.teleint.com/agb · Impressum: https://app.teleint.com/impressum
- Hilfe: support@teleint.com (Hasanbaba KG, Hittisau, Österreich)

## Lizenz

MIT, siehe [LICENSE](LICENSE).
