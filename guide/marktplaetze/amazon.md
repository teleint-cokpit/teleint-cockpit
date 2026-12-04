[Guide](../README.md) › [Marktplätze](README.md) › Amazon

# Amazon

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/marktplaetze/amazon-dunkel.png"><img src="../bilder/marktplaetze/amazon.png" alt="Kanal-Einstellungen Amazon mit den Kacheln „Daten aus Amazon“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Kanal-Einstellungen Amazon mit den Kacheln „Daten aus Amazon“ (erfundene Daten einer Beispielfirma)*

Öffne **Marktplätze** und klicke bei Amazon auf **Einstellungen ›**. Die Seite heißt „Shop- & Odoo-Automatisierung“. Mit **Jetzt einmal abrufen** holst du die Bestellungen sofort. Unten steht eine Leiste mit **Änderungen speichern**.

Oben im Bereich „Verbindung zu Amazon“ siehst du, wann teleint zuletzt abgerufen hat („Zuletzt abgerufen: …“). Mit **Verbindung prüfen** testest du, ob der Zugang noch gilt.

## Daten aus Amazon

Vier Kacheln zeigen, was teleint holt:

- **Artikel (Angebote):** SKU, ASIN, EAN, Titel und Preis je Land.
- **Bestand:** Stückzahl je Angebot.
- **Bestellungen:** nur Anzeige. Geholt wird unter Bestellungen.
- **Abrechnungen**

Grün heißt bereit, Gelb heißt älter als ein Tag, Rot heißt Fehler, Grau heißt noch nicht geladen. Mit **Alle Daten laden**, **Neu laden**, **Verbindung prüfen** und **Verbindung trennen** steuerst du sie. Der Abgleich mit deiner Warenwirtschaft läuft über die EAN.

Das Laden liest nur. Bei Amazon ändert sich nichts. Der alte Stand bleibt stehen, bis der neue da ist. Die Angebotsliste erstellt Amazon selbst. Das dauert meist einige Minuten, und das Fenster aktualisiert sich von allein.

## Länder

Unter „Welche Länder nutzt du?“ hakst du die europäischen Länder an, aus denen teleint Bestellungen holt. **Länder von Amazon holen** kreuzt die bei Amazon aktiven Länder vor. Zum Übernehmen klickst du auf **Speichern**.

Eine Verbindung gilt für alle europäischen Amazon-Marktplätze deines Kontos. Du kannst vorangekreuzte Häkchen wieder entfernen. Ohne Länder kann teleint nichts abrufen.

## Rechnung und Sendung

Bei Amazon legt teleint keine Aufträge in Odoo an. Odoo holt die Bestellungen selbst. Als Rechnungsweg gilt der Monatsstapel. Du wählst auch, wer die Sendungsnummer an Amazon meldet: deine Warenwirtschaft oder teleint direkt.

Es ist immer nur einer. Holt deine Warenwirtschaft die Amazon-Bestellungen selbst, wähle „Über“ deine Warenwirtschaft. Mit „Direkt von Teleint“ käme die Nummer sonst zweimal bei Amazon an. Hat deine Warenwirtschaft keine Verbindung zu Amazon, wähle „Direkt von Teleint“. Bei FBA versendet Amazon aus seinem Lager. Die Nummer kommt dort von selbst, du musst nichts eintragen.

## Bestand

Amazon ist selbst die Quelle für den FBA-Bestand. Dein Bestand wird alle 30 Minuten gelesen und steht unter **Artikel › Artikel & Bestand**.

## Versandvorlagen

Unter **Versand & Lager › Marktplatz-Versandprofile › Amazon Versandvorlagen** siehst du je Land, welche Vorlage deine selbst versendeten Angebote nutzen, mit Artikelzahl und „Deine Kosten je Bestellung“. **Von Amazon holen** liest alle Länder, täglich auch automatisch. Preise und Regionen der Vorlage änderst du in Seller Central über den Link **In Seller Central ändern**. In teleint ist dieser Bereich nur zum Ansehen.

## Lagergebühren

Unter **Versand & Lager › Lager** steht die Kachel „Amazon FBA EU-Netzwerk · Pan-EU Lager“ mit Verkaufbar (EU), Zulauf und Lagergebühr je Monat. Amazon nennt die Gebühr nur gesamt. Die Quelle ist Amazons Lagergebühren- und Rücksendebericht, einmal täglich geholt.

## Weitere Einstellungen

- **Bewertungen:** siehe [Bewertungen](../artikel/bewertungen.md).
- **Preis beim Kopieren:** Basis-Land und Aufschlag je Zielland.
- **Verkaufsgebühr je Kategorie:** ein Prozentsatz für Artikel mit Eigenversand, solange noch keine Abrechnung da ist.
- **Lager & Steuer:** teleint liest, in welchem Land jedes Odoo-Lager liegt und welche Steuerposition dort gilt.

## Ein Beispiel aus dem Alltag

Eine Beispielfirma verkauft in Deutschland und Frankreich. Die Inhaberin öffnet die Amazon-Einstellungen und klickt auf **Länder von Amazon holen**. teleint kreuzt die zwei aktiven Länder vor. Sie klickt auf **Speichern** und dann auf **Alle Daten laden**. Nach einigen Minuten stehen die Kacheln „Artikel (Angebote)“ und „Bestand“ auf Grün. In der [Zuordnung](../artikel/zuordnung.md) prüft sie, ob jedes Angebot zu einem Artikel in der Warenwirtschaft passt. Die Länder sind erfunden.

## Typische Fehler

- Eine Kachel bleibt grau. Dann ist sie noch nicht geladen. Klicke auf **Alle Daten laden**.
- Die Meldung sagt, für diese Verbindung laufe schon ein Abruf. Warte kurz und klicke noch einmal.
- Der Abgleich findet nichts. Aus deiner Warenwirtschaft müssen erst Artikel geladen sein, siehe [Artikel laden](../warenwirtschaft/artikel-laden.md).
- Für ein Land konnte teleint die EAN nicht holen. Drücke später noch einmal **Alle Daten laden**.
- Es kommen keine Bestellungen. Prüfe, ob Länder angekreuzt sind und ob die Kachel auf Störung steht.

## Häufige Fragen

**Ändert teleint etwas bei Amazon?** Das Laden der Daten liest nur. Sendungsnummern meldet teleint nur auf dem Weg „Direkt von Teleint“ und nur mit deiner Freigabe (Haken „Sendungsnummern an Amazon melden (schreibend)“).

**Brauche ich je Land eine eigene Verbindung?** Nein. Eine Verbindung gilt für ganz Europa.

**Wo sehe ich den Bestand?** Unter **Artikel › Artikel & Bestand**. Mehr dazu in der [Artikelübersicht](../artikel/uebersicht.md).

**Wo ändere ich Versandvorlagen?** In Seller Central. In teleint siehst du sie nur.

## So hilft dir die KI

Schreib in den Chat: „Zeig mir die Amazon-Versandvorlagen je Land.“ Die KI nennt Nutzung und Kosten je Vorlage. Auch Gebühren je Stück, SKU und Land kann sie dir auflisten.

## Weiterlesen

- [Marktplätze verbinden](../marktplaetze/verbinden.md)
- [Versand und Lager](../versand/versand-und-lager.md)
- [Bewertungen](../artikel/bewertungen.md)
- [Artikel-Zuordnung](../artikel/zuordnung.md)

---

‹ [Marktplätze verbinden](verbinden.md) · [TikTok Shop](tiktok.md) ›
