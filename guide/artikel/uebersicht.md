[Guide](../README.md) › [Artikel](README.md) › Artikel-Übersicht

# Artikel-Übersicht

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/uebersicht-dunkel.png"><img src="../bilder/artikel/uebersicht.png" alt="Menü „Artikel“ mit vier Kacheln und aufgeklappter Artikelkarte (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Artikel“ mit vier Kacheln und aufgeklappter Artikelkarte (erfundene Daten einer Beispielfirma)*

Die Seite **Artikel** sagt es im Kopf: „Odoo ist dein Artikel-Stamm mit allen Varianten. Hier siehst du je Artikel, wo er auf Amazon, TikTok und Etsy angeboten wird, Land für Land.“ Ohne Warenwirtschaft heißt der Stamm „Grunddaten“.

Du siehst auf einen Blick, wo ein Artikel schon angeboten wird, wo noch etwas fehlt und welche Zuordnungen auf deine Prüfung warten.

## Die vier Kacheln

- **Odoo Stammartikel:** Artikel und Varianten, dazu die Zahl der hinterlegten Produktbilder.
- **Aktive Marktplatz-Listings:** Listings in n Ländern.
- **Zuordnungs-Vorschläge:** EAN- und SKU-Treffer, die auf deine Freigabe warten. Mit **Prüfen** gehst du hin.
- **Handlungsbedarf:** offene Punkte, zum Beispiel fehlende Listings oder fehlende EAN. Ist alles erledigt, steht dort „nichts offen“.

## Suche und Filter

Die Suche findet SKU, EAN, ASIN und Titel. Die Reiter heißen Alle Marktplätze, Odoo, Amazon, TikTok und Etsy (nur verbundene), dazu Ausgeblendet und Entwürfe. Mit den Filtern **Land** und **Stand** (bestätigt, Vorschlag, offen) grenzt du ein. **Alle Filter zurücksetzen** leert sie.

An den Reitern siehst du einen Punkt. Gelb heißt: Ein Vorschlag wartet. Rot heißt: Ein Land ist noch offen oder eine EAN fehlt. Findet die Seite zu deiner Auswahl nichts, steht dort „Keine passenden Artikel, Varianten oder Länder-Listings gefunden“. Dann hilft **Alle Filter zurücksetzen**.

Im Kopf stehen drei Knöpfe:

- **Vorschläge prüfen:** rechnet EAN gegen Odoo neu.
- **Odoo-Sync starten:** lädt Artikel aus Odoo.
- **Alle Vorschläge übernehmen (n):** legt die Zuordnung nur in teleint an. An Amazon oder Odoo geht nichts.

## Die Artikelkarte

Die Karte zeigt Bild, Name, Varianten, Gesamtbestand und EAN. Je Marktplatz gibt es einen Reiter. Mit **Aufklappen** und **Zuklappen** öffnest oder schließt du alle Karten auf einmal. Varianten heißen nach dem Gewicht. Wo eine EAN fehlt, steht „keine EAN“.

Im Reiter **Odoo** siehst du die Varianten mit Odoo-SKU, EAN, Preis, Kosten je Stück und Bestand. Dort trägst du auch eigene Angaben ein:

- **Sonstige Kosten je Stück**, etwa Etikett und Sendung zu Amazon. Sie gelten für alle Varianten, außer eine Variante hat einen eigenen Betrag. Sie fließen ins Cockpit.
- **EK je Stück.** Ein Wert aus der Warenwirtschaft geht vor.
- **Gewicht.** Auch hier geht Odoo vor.

Hast du keine Warenwirtschaft verbunden, erscheint der Block „Grunddaten je Stück“. Dort trägst du ein, was ein Stück im Einkauf kostet und wie schwer es ist. Das brauchen Versand & Lager, die Kosten je Bestellung und das Cockpit.

Im Marktplatz-Reiter steht je Land eine Zeile mit Titel, Preis, Zuordnung und Status (Bestätigt, Vorschlag, Offen), FBA-Bestand und Bildzahl. Hat eine Zeile nur ein Bild oder keins, steht dort „Nur 1 Bild“ oder „Kein Bild“. Gibt es in einem Land noch kein Angebot, steht dort „Noch nicht gelistet“, mit dem Hinweis, dass Titel, Beschreibung und Bilder für das Land fehlen. In der Spalte **Versand aus** wählst du FBA, Dropshipping oder Eigenes Lager. Das gilt nur in teleint.

**Ausblenden** versteckt einen Artikel ebenfalls nur in teleint. Odoo bleibt unverändert. Ausgeblendete Artikel findest du im Reiter **Ausgeblendet** und holst sie mit **Einblenden** zurück.

## Ein Beispiel aus dem Alltag

Das ist ein erfundenes Beispiel. Eine Beispielfirma verkauft Kaffeebohnen in drei Gewichten. In Odoo gibt es einen Artikel mit drei Varianten. Auf Amazon läuft er in Deutschland und Italien, auf Etsy in einem Angebot für alle Länder.

Sie öffnet die Seite und sieht bei „Handlungsbedarf“ zwei offene Punkte: ein fehlendes Listing in Frankreich und eine Variante ohne EAN. Der rote Punkt am Amazon-Reiter bestätigt das. Sie öffnet die Karte und trägt im Reiter **Odoo** bei „Sonstige Kosten je Stück“ 0,25 € für das Etikett ein. Die Zahl taucht danach im Cockpit in den Kosten auf. Für das Listing in Frankreich nutzt sie später das Kopieren, das in [Amazon-Angebote](../artikel/amazon-angebote.md) beschrieben ist.

## Bestand

Der Unterpunkt **Artikel & Bestand** mit dem Reiter **Bestände** zeigt die FBA-Bestände aus dem Abruf: SKU, EAN, Odoo-Produkt, ASIN, FNSKU, Verfügbar, Reserviert, Unterwegs und Meldbar. Die Seite ist nur zum Lesen.

In der Artikelkarte steht beim FBA-Bestand auch, wie viel unterwegs ist, zum Beispiel „(+5 unterwegs)“. Der Bestand bei Amazon kommt von Amazon. Der Bestand in Odoo kommt aus deiner Warenwirtschaft.

## Häufige Fragen

**Ändert „Ausblenden“ etwas in Odoo?**
Nein. Der Artikel verschwindet nur in teleint aus der Liste.

**Warum steht bei einem Artikel keine Warenwirtschafts-Zuordnung?**
Dann hat teleint weder über die EAN noch über die SKU einen Treffer gefunden. Unter [Zuordnung](../artikel/zuordnung.md) ordnest du ihn von Hand zu.

**Wo trage ich den Einkaufspreis ein, wenn ich kein Odoo nutze?**
Im Block „Grunddaten je Stück“ auf der Artikelkarte.

**Was passiert, wenn ich „Alle Vorschläge übernehmen“ klicke?**
teleint legt die Zuordnungen nur bei sich an. Bei Amazon und in Odoo ändert sich nichts.

**Kann ich hier den Bestand ändern?**
Nein. Die Bestandsseite ist nur zum Lesen.

## So hilft dir die KI

Schreib in den Chat: „Zeig mir den Bestand je SKU.“ Die KI nennt dir den Bestand je SKU und Marktplatz.

## Weiterlesen

- [Zuordnung](../artikel/zuordnung.md)
- [Preise und Texte](../artikel/preise-und-texte.md)
- [Versand und Lager](../versand/versand-und-lager.md)

---

[Zuordnung](zuordnung.md) ›
