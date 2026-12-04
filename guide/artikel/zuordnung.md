[Guide](../README.md) › [Artikel](README.md) › Zuordnung

# Zuordnung

<picture><source media="(prefers-color-scheme: dark)" srcset="../bilder/artikel/zuordnung-dunkel.png"><img src="../bilder/artikel/zuordnung.png" alt="Menü „Artikel“, Seite „Artikel-Zuordnung“ mit Statusfilter (erfundene Daten einer Beispielfirma)" width="100%"></picture>

*Menü „Artikel“, Seite „Artikel-Zuordnung“ mit Statusfilter (erfundene Daten einer Beispielfirma)*

Die Seite **Zuordnung** (Titel „Artikel-Zuordnung“) beantwortet eine Frage: Welcher Artikel auf dem Marktplatz ist welcher Artikel deiner Warenwirtschaft? teleint sucht zuerst über die EAN, sonst über die SKU. Die SKU auf dem Marktplatz muss dazu dem Code in der Warenwirtschaft gleichen. Was so nicht passt, ordnest du hier zu. In der Warenwirtschaft ändert sich dabei nichts.

## Die Tabelle

Du wählst den Amazon-Kanal oder den Etsy-Kanal. Der Zähler zeigt „x von y passen“, dazu offene, mehrdeutige und Eltern-Artikel. Darunter steht, wann Amazon und die Warenwirtschaft zuletzt geladen wurden.

- **Reiter:** Alle, und „Geändert, nicht gesendet“ für gespeicherte Änderungen, die noch nicht bei Amazon sind.
- **Filter Status:** Alle, passt, offen, mehrdeutig, nicht passend, Vaterartikel.
- **Suche:** Name, SKU oder EAN.
- **Spalten:** Bild, Artikel auf dem Marktplatz, Artikel der Warenwirtschaft, Status und Bestand.

Der Status zeigt, wie der Treffer entstand: „über EAN“, „über SKU = Code“ oder „von Hand“. Bei Etsy siehst du die Etsy-Menge neben dem Odoo-Lagerbestand.

## Von Hand zuordnen

1. Klicke in der Zeile auf **Zuordnen** oder **Ändern**.
2. Suche den Artikel mit „Artikel suchen (Name oder Code)“.
3. Trage bei „Menge je Verkauf“ ein, wie viele Stück in einer Packung stecken, zum Beispiel 2 beim Doppelpack.
4. Klicke auf **Speichern**.

Hat teleint einen Vorschlag, reicht ein Klick auf **Zuordnen**. Bei mehrdeutiger EAN oder mehrdeutigem Code stehen nur die passenden Kandidaten zur Wahl. Auch eine automatisch gefundene Zuordnung kannst du korrigieren.

## SKUs ohne Artikel

Der Block „n SKUs ohne zugeordneten Artikel“ sammelt alle SKUs aus Abrechnungen und Bestellungen ohne Treffer. Jede Zeile hat einen Vorschlag. Du nimmst ihn mit **Übernehmen**, wählst **Von Hand** oder klickst **Alle sicheren Vorschläge übernehmen (n)**. Aus Abrechnungen und Bestellungen führt der Link **Zur Zuordnung ›** direkt hierher.

Bei Etsy holst du die Artikel vorher mit **Artikel von Etsy holen**. Das liest nur. **⟳ Aktualisieren** rechnet die Tabelle neu.

## So hilft dir die KI

Schreib in den Chat: „Welche SKUs haben noch keinen Artikel?“ Die KI zeigt dir SKUs von Amazon und Etsy mit Artikel, Menge und Vorschlägen. Änderungen legt sie als Vorschau ab.

## Weiterlesen

- [Artikel-Übersicht](../artikel/uebersicht.md)
- [Liste und Filter](../bestellungen/liste-und-filter.md)
- [Werkzeuge der KI](../ki/werkzeuge.md)

---

‹ [Artikel-Übersicht](uebersicht.md) · [Amazon-Angebote](amazon-angebote.md) ›
