[Guide](../README.md) › [Artikel](README.md) › Preise und Texte

# Preise und Texte

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/preise-und-texte-dunkel.png"><img src="../bilder/artikel/preise-und-texte.png" alt="Fenster „Details & Übertragen“ mit Texten, Preis und 1-Klick Kanal-Übertragung (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Fenster „Details & Übertragen“ mit Texten, Preis und 1-Klick Kanal-Übertragung (erfundene Daten einer Beispielfirma)*

Preise und Texte hängen an jedem Angebot, also an der Kombination aus Kanal, Land und Variante. Auf der Seite **Artikel** öffnest du dazu in einer Zeile **Details & Übertragen**. Dasselbe Produkt kann also in Deutschland einen anderen Titel und Preis haben als in Italien.

## Texte, Preis und Status

Im Abschnitt „Texte, Preis & Status“ stehen:

- **Marktplatz-Titel** mit Zeichenzähler (x/200)
- **Bulletpoints/Highlights** (x von 5)
- **Produktbeschreibung**
- **VK-Preis (Land)**
- **Zuordnungs-Status** und Odoo-Bestand

Im Fenster siehst du die Sprache des Angebots und den Stammartikel. Ein Feld ohne Inhalt trägt den Hinweis „noch leer“. Im Fenster stehen auch die Artikelbilder dieses Kanals. Sie kommen aus dem Amazon-Katalog des Landes. Fehlen sie, steht dort, dass noch keine Bilder hinterlegt sind. Mit **+ Bilder aus Odoo laden** holst du die Bilder aus deiner Warenwirtschaft.

Mit **Änderungen speichern** sicherst du alles in teleint. Die Meldung sagt dir „n Änderungen gespeichert (nur in Teleint)“. An den Marktplatz geht dabei nichts. Dort steht auch der Hinweis, dass Senden an Amazon erst nach deiner Freigabe geht. Bis dahin wird nur in teleint gespeichert.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/preise-und-texte-2-dunkel.png"><img src="../bilder/artikel/preise-und-texte-2.png" alt="Produktbeschreibung und Aufzählungspunkte je Sprache, Quelle links, Ziel rechts (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Produktbeschreibung und Aufzählungspunkte je Sprache, Quelle links, Ziel rechts (erfundene Daten einer Beispielfirma)*

## Von einem Land ins andere

Der Bereich **1-Klick Kanal-Übertragung** holt Inhalte aus einem anderen Land.

1. Wähle bei „Quelle auswählen“ ein Land mit Angebot.
2. Hake an, was du übernehmen willst: Artikelbilder, Titel, Bulletpoints, Beschreibung, Preis.
3. Schau dir die Vorschau Aktuell gegen Neu an.
4. Klicke auf **⇄ Texte jetzt übertragen**.

Gibt es kein anderes Land mit Angebot, steht dort „Kein anderes Land mit Angebot, nichts zum Übertragen“. Nach dem Klick meldet teleint, wie viele Felder von welchem Land in welches übertragen wurden. Auch das gilt nur in teleint.

Mit „Auch für <Varianten>“ passt teleint das Gewicht im Titel an. Die Varianten heißen nach dem Gewicht. Bilder lädst du bei Bedarf mit **+ Bilder aus Odoo laden**.

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/preise-und-texte-3-dunkel.png"><img src="../bilder/artikel/preise-und-texte-3.png" alt="Angebot, Versand und teleint-Infos zum Artikel (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Angebot, Versand und teleint-Infos zum Artikel (erfundene Daten einer Beispielfirma)*

## Preise beim Kopieren

In den Einstellungen des Amazon-Kanals legst du unter „Preis beim Kopieren“ ein Basis-Land fest. Dazu kommt je Zielland ein Aufschlag in Prozent, von −50 bis 200. Bleibt das Feld leer, gilt der Preis der Quelle zum EZB-Kurs, aufgerundet auf ,90.

Das Basis-Land muss ein anderes Amazon-Land sein als das Zielland. Sonst zeigt teleint eine Fehlermeldung. Ein Beispiel aus der Hilfe: „IT = DE + 10 %“. Der Preis in Italien ist dann der deutsche Preis plus zehn Prozent.

## Texte in Odoo

Die Artikeltexte in Odoo gibt es je Sprache: Name, Verkaufs- und Einkaufsbeschreibung, Meta-Titel, Meta-Beschreibung und Stichwörter. Diese Texte änderst du über die KI.

## Ein Beispiel aus dem Alltag

Das ist ein erfundenes Beispiel. Eine Beispielfirma bietet ein Olivenöl in drei Größen an. In Deutschland sind Titel, Stichpunkte und Beschreibung gepflegt. In Italien steht das Angebot erst mit einem kurzen Titel da.

Sie öffnet in der Zeile für Italien **Details & Übertragen**, wählt Deutschland als Quelle und hakt Titel, Bulletpoints und Beschreibung an. Den Preis lässt sie ungehakt, weil er in Italien anders ist. In der Vorschau sieht sie „Aktuell“ gegen „Neu“. Dann klickt sie auf **⇄ Texte jetzt übertragen** und schaut zum Schluss, ob der Titel zur Größe der Variante passt. Danach klickt sie auf **Änderungen speichern**.

## Das kann schiefgehen

- Du siehst „kein Titel“ in der Vorschau. Dann hat Aktuell oder Neu keinen Titel. Hat die Quelle keinen, wähle ein anderes Land als Quelle.
- Es erscheint kein Land zur Auswahl. Dann hat der Artikel in keinem anderen Land ein Angebot.
- Der Preis bleibt alt. Hast du den Haken bei Preis nicht gesetzt, überträgt teleint ihn nicht.
- Du willst Odoo-Texte direkt hier ändern. Das geht nur über die KI, siehe unten.

## Häufige Fragen

**Landen meine Änderungen sofort bei Amazon?**
Nein. „Änderungen speichern“ sichert nur in teleint. Zu Amazon geht es erst mit deiner Freigabe.

**Wie viele Stichpunkte sind möglich?**
Fünf. Der Zähler steht an den Bulletpoints.

**Wie lang darf der Titel sein?**
Der Zähler zeigt „x / 200“.

**Was bedeutet „Aktuell“ gegen „Neu“?**
„Aktuell“ zeigt, was im Zielland jetzt im Angebot steht. „Neu“ zeigt den Text aus der Quelle, der nach dem Übertragen dort stehen würde.

## So hilft dir die KI

Schreib in den Chat: „Übersetze die Verkaufsbeschreibung meiner Artikel ins Italienische.“ Die KI legt mit dem Werkzeug für Texte eine Vorschau mit Nummer an. Nach deinem „ja“ schreibt sie die Texte in Odoo. Für Preise gilt dasselbe. Einen rückwirkenden Einkaufspreis und neue Listenpreise bestätigst du immer per Klick.

## Weiterlesen

- [Amazon-Angebote](../artikel/amazon-angebote.md)
- [Artikel-Übersicht](../artikel/uebersicht.md)
- [Änderungen: Vorschau und Ja](../ki/aenderungen.md)

---

‹ [Amazon-Angebote](amazon-angebote.md) · [Bewertungen](bewertungen.md) ›
