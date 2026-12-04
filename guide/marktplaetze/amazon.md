[Guide](../README.md) › [Marktplätze](README.md) › Amazon

# Amazon

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/marktplaetze/amazon-dunkel.png"><img src="../bilder/marktplaetze/amazon.png" alt="Kanal-Einstellungen Amazon mit den Kacheln „Daten aus Amazon“ (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Kanal-Einstellungen Amazon mit den Kacheln „Daten aus Amazon“ (erfundene Daten einer Beispielfirma)*

Öffne **Marktplätze** und klicke bei Amazon auf **Einstellungen ›**. Die Seite heißt „Shop- & Odoo-Automatisierung“. Mit **Jetzt einmal abrufen** holst du die Bestellungen sofort. Unten steht eine Leiste mit **Änderungen speichern**.

## Daten aus Amazon

Vier Kacheln zeigen, was teleint holt:

- **Artikel (Angebote):** SKU, ASIN, EAN, Titel und Preis je Land.
- **Bestand:** Stückzahl je Angebot.
- **Bestellungen:** nur Anzeige. Geholt wird unter Bestellungen.
- **Abrechnungen**

Grün heißt bereit, Gelb heißt älter als ein Tag, Rot heißt Fehler, Grau heißt noch nicht geladen. Mit **Alle Daten laden**, **Neu laden**, **Verbindung prüfen** und **Verbindung trennen** steuerst du sie. Der Abgleich mit deiner Warenwirtschaft läuft über die EAN.

## Länder

Unter „Welche Länder nutzt du?“ hakst du die europäischen Länder an, aus denen teleint Bestellungen holt. **Länder von Amazon holen** kreuzt die bei Amazon aktiven Länder vor. Zum Übernehmen klickst du auf **Speichern**.

## Rechnung und Sendung

Bei Amazon legt teleint keine Aufträge in Odoo an. Odoo holt die Bestellungen selbst. Als Rechnungsweg gilt der Monatsstapel. Du wählst auch, wer die Sendungsnummer an Amazon meldet: deine Warenwirtschaft oder teleint direkt.

## Bestand

Amazon ist selbst die Quelle für den FBA-Bestand. Dein Bestand wird alle 30 Minuten gelesen und steht unter **Artikel › Artikel & Bestand**.

## Versandvorlagen

Unter **Versand & Lager › Marktplatz-Versandprofile › Amazon Versandvorlagen** siehst du je Land, welche Vorlage deine selbst versendeten Angebote nutzen, mit Artikelzahl und „Deine Kosten je Bestellung“. **Von Amazon holen** liest alle Länder, täglich auch automatisch. Preise und Regionen der Vorlage änderst du in Seller Central über den Link **In Seller Central ändern**.

## Lagergebühren

Unter **Versand & Lager › Lager** steht die Kachel „Amazon FBA EU-Netzwerk · Pan-EU Lager“ mit Verkaufbar (EU), Zulauf und Lagergebühr je Monat. Amazon nennt die Gebühr nur gesamt. Die Quelle ist Amazons Lagergebühren- und Rücksendebericht, einmal täglich geholt.

## Weitere Einstellungen

- **Bewertungen:** siehe [Bewertungen](../artikel/bewertungen.md).
- **Preis beim Kopieren:** Basis-Land und Aufschlag je Zielland.
- **Verkaufsgebühr je Kategorie:** ein Prozentsatz für Artikel mit Eigenversand, solange noch keine Abrechnung da ist.
- **Lager & Steuer:** teleint liest, in welchem Land jedes Odoo-Lager liegt und welche Steuerposition dort gilt.

## So hilft dir die KI

Schreib in den Chat: „Zeig mir die Amazon-Versandvorlagen je Land.“ Die KI nennt Nutzung und Kosten je Vorlage. Auch Gebühren je Stück, SKU und Land kann sie dir auflisten.

## Weiterlesen

- [Marktplätze verbinden](../marktplaetze/verbinden.md)
- [Versand und Lager](../versand/versand-und-lager.md)
- [Bewertungen](../artikel/bewertungen.md)

---

‹ [Marktplätze verbinden](verbinden.md) · [TikTok Shop](tiktok.md) ›
